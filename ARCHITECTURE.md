# Architecture Overview

## Customer Loyalty Rewards System

### High-Level Topology
```
[ Customer / Admin Browser ]
           │
           │ HTTP / REST (Credentials & Session Cookies)
           ▼
[ Express.js API Server (Port 5000) ]
           │               │
  OAuth 2.0│               │ Prisma ORM (v6.19.3)
           ▼               ▼
[ Google Identity ]   [ SQLite Database ]
```

---

## 1. Authentication & Authorization Architecture (Phase 3)

The system relies exclusively on **Google OAuth 2.0** for both customer registration and returning customer authentication. Traditional email/password forms are intentionally omitted to maximize security and minimize account takeover risks.

### Role-Based Access Control (RBAC)
- **`CUSTOMER`**: Default role granted automatically upon first-time Google sign-in. Can access customer portal routes (`/dashboard`, `/scanner`, `/wallet`, `/withdraw`, `/profile`). Cannot access product or QR management.
- **`ADMIN`**: Provisioned via `ADMIN_INITIAL_EMAIL` configuration in `server/.env` or direct database setup. Enforced by `authorize(Role.ADMIN)` middleware on backend API endpoints and `AdminRoute` on the frontend.

```mermaid
sequenceDiagram
    autonumber
    actor User as Customer Browser
    participant Client as React Client (Port 5173)
    participant Server as Express API (Port 5000)
    participant Google as Google Identity Server
    participant DB as SQLite Database

    User->>Client: Clicks "Sign in with Google"
    Client->>Server: GET /api/auth/google
    Note over Server: Generates random cryptographic state & stores in session
    Server-->>User: 302 Redirect to accounts.google.com with ClientID & State
    User->>Google: Authenticates & grants email/profile permissions
    Google-->>User: 302 Redirect to callback with code & state
    User->>Server: GET /api/auth/google/callback?code=...&state=...
    Note over Server: Verifies state matches session (CSRF protection)
    Server->>Google: Exchanges authorization code for ID token
    Google-->>Server: Returns verified ID token { sub, email, name, email_verified }
    
    alt User does not exist
        Server->>DB: INSERT into users (role: CUSTOMER) & INSERT into wallets (balancePoints: 0)
    else User exists
        Server->>DB: SELECT user & wallet
    end
    
    Note over Server: Sets req.session.userId & creates HttpOnly session cookie
    Server-->>User: 302 Redirect to http://localhost:5173/dashboard?login=success
    User->>Client: Navigates to /dashboard
    Client->>Server: GET /api/auth/me (with session cookie)
    Server-->>Client: Returns { user: { id, name, email, role, wallet } }
    Client-->>User: Displays customized dashboard & wallet points balance
```

---

## 2. Product & QR Code Management Architecture (Phase 5)

Phase 5 introduces administrative product lifecycle management, physical box QR code generation, and printable label manufacturing with strict cryptographic protections.

### Physical Box QR Generation Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin Browser
    participant Client as Admin Portal (React)
    participant Server as Express API (Port 5000)
    participant Crypto as Node.js Crypto Module
    participant DB as SQLite Database
    participant Printer as Physical Label Printer

    Admin->>Client: Selects Product & enters batch quantity (e.g. 50 boxes)
    Client->>Server: POST /api/qr/generate { productId, quantity: 50 }
    Note over Server: authenticate & authorize(Role.ADMIN) check
    
    Server->>DB: SELECT product WHERE id = productId
    Note over Server: Validates product exists and isActive === true
    
    loop For each physical box (1 to quantity)
        Server->>Crypto: crypto.randomBytes(32).toString('hex') (256-bit entropy)
        Crypto-->>Server: rawToken (64 hex characters)
        Server->>Crypto: crypto.createHash('sha256').update(rawToken).digest('hex')
        Crypto-->>Server: secureTokenHash
        Server->>Server: Generate human-readable serial (e.g. TEA-001-XXXX-0001)
    end
    
    Server->>DB: BEGIN TRANSACTION
    Server->>DB: INSERT into qr_codes (id, productId, secureTokenHash, status: 'ACTIVE')
    Server->>DB: COMMIT TRANSACTION
    Note over DB: Plaintext rawToken is NEVER stored in database
    
    Server->>Server: Render QR images using qrcode library (data URLs)
    Server-->>Client: 201 Created { items: [ { id, serialNumber, rawToken, qrDataUrl } ] }
    Client->>Admin: Displays Printable QR Modal with ready-to-print labels
    Admin->>Printer: Prints physical labels via window.print() or exports JSON
    Note over Client: Once modal closes, raw tokens are purged from memory
```

---

## 3. QR Verification & Concurrency Architecture (Phase 6)

Phase 6 implements the customer QR redemption pipeline, anti-fraud safeguards, and database-level concurrency protection against double-redemption race conditions.

### QR Code Redemption Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer (Phone/Browser)
    participant Client as React Scanner UI
    participant RateLimit as Sliding-Window Limiter
    participant Server as Express API (/api/qr/redeem)
    participant DB as SQLite Database (InnoDB)

    Customer->>Client: Scans physical box QR code or enters token manually
    Client->>Client: Sanitizes input & extracts raw token
    Client->>Client: Pre-submission confirmation screen
    Customer->>Client: Clicks "Confirm & Claim 1,000 Points"
    Client->>RateLimit: POST /api/qr/redeem { token: "raw_token" }
    Note over RateLimit: Checks rate limit (max 15/min/customer)
    RateLimit->>Server: Forward request with req.user from session
    
    Server->>Server: sha256(rawToken) -> secureTokenHash
    Server->>DB: SELECT * FROM qr_codes WHERE secureTokenHash = hash
    
    alt QR not found, disabled, already redeemed, or product inactive
        Server->>DB: INSERT into redemption_audits (result: 'FAILURE', reason: '...')
        Server-->>Client: 400/404 Error (Safe, non-leaking message)
        Client-->>Customer: Displays clear rejection reason
    else QR is ACTIVE & product is active
        Server->>DB: BEGIN TRANSACTION (isolation: default)
        Note over DB: Exclusive row lock acquired on matching active record
        Server->>DB: UPDATE qr_codes SET status = 'REDEEMED', redeemedById = userId, redeemedAt = NOW() WHERE id = qr.id AND status = 'ACTIVE'
        
        alt Another competing request already changed status to REDEEMED
            Note over Server: updateResult.count === 0
            Server->>DB: INSERT into redemption_audits (eventType: 'CONCURRENCY_CONFLICT', result: 'FAILURE')
            Server->>DB: ROLLBACK
            Server-->>Client: 400 Error ("This QR code has already been redeemed.")
        else Atomic update succeeded
            Note over Server: updateResult.count === 1
            Server->>DB: INSERT into redemption_audits (eventType: 'SUCCESS', result: 'SUCCESS')
            Server->>DB: COMMIT
            Server-->>Client: 200 OK { success: true, productName, productCode, pointsAwarded: 1000 }
            Client-->>Customer: Displays success celebration screen (+1,000 Pts / ₹10)
        end
    end
```

### Concurrency & Double-Redemption Strategy

To guarantee that **two customers scanning the exact same physical QR code at the same millisecond** never result in a double-award:
1. **Atomic Conditional Update**:
   Redemption relies on SQLite's row-level locking via an atomic conditional query:
   ```sql
   UPDATE qr_codes
   SET status = 'REDEEMED', redeemedById = ?, redeemedAt = ?
   WHERE id = ? AND status = 'ACTIVE';
   ```
2. **Count Inspection**:
   In Prisma, `updateResult = await tx.qRCode.updateMany({ where: { id, status: 'ACTIVE' }, data: ... })`.
   - If `updateResult.count === 1`: The transaction was the sole winner.
   - If `updateResult.count === 0`: A competing transaction acquired the lock first and updated the status. The losing transaction immediately throws an error and rolls back.
3. **No Reliance on Client State**:
   Frontend button disabling is only for user experience. Concurrency safety is strictly enforced at the database transaction layer.

### Fraud Prevention Architecture

| Threat / Attack Vector | Mitigation Control | Layer |
| :--- | :--- | :--- |
| **Token Brute-Forcing** | In-memory sliding-window rate limiting (15 attempts/min per IP/user) | Middleware |
| **User ID Spoofing** | User identity is strictly resolved from `req.user.id` (server session). Any client-supplied `userId` is ignored. | Controller |
| **Points Manipulation** | Points reward is hardcoded on backend to `REWARD_CONFIG.POINTS_PER_SCAN` (1,000 pts). Client-supplied points are disregarded. | Service |
| **Token Hash Leakage** | Ordinary listing and detail endpoints omit `secureTokenHash`. | Service (Prisma `select`) |
| **Plaintext Token Logging** | Audit logs (`redemption_audits`) record event types and timestamps, never plain text tokens. | Service |
| **Double Redemption** | Atomic conditional update `WHERE status = 'ACTIVE'` inside SQLite transaction. | Database (InnoDB) |

---

## 4. Points & Wallet Service Boundary (Phase 7 Preparation)

In Phase 6:
- Successful QR redemption transitions the `QRCode` record to `REDEEMED`.
- The API returns `pointsAwarded: 1000` to inform the customer.
- **Service Boundary for Phase 7**:
  Phase 7 will add atomic wallet point balance incrementation and double-entry transaction ledger generation inside the **exact same transaction block (`tx`)**:
  ```ts
  // --- Phase 7 Integration Point ---
  // await tx.wallet.update({ where: { userId }, data: { balancePoints: { increment: 1000 } } });
  // await tx.pointsTransaction.create({ data: { userId, type: 'EARNED', points: 1000, referenceId: qrCode.id, description: `Scanned ${qrCode.product.name}` } });
  ```
  This ensures that QR status transition and wallet points crediting are atomic (both commit or both roll back together).

---

## 5. Data Layer Architecture (Phase 2 & Phase 6)

#### Prisma ORM & SQLite Models
- **`User`**: Account identity, Google ID, role (`CUSTOMER`, `ADMIN`).
- **`Product`**: Physical catalog items with unique `productCode`, active toggle, timestamps.
- **`QRCode`**: Physical box vouchers with `secureTokenHash` (unique SHA-256), status (`ACTIVE`, `REDEEMED`, `DISABLED`), product relation, and redemption pointers.
- **`RedemptionAudit`** *(Phase 6)*: Security audit trail of every scan attempt (`SUCCESS`, `INVALID_TOKEN`, `ALREADY_REDEEMED`, `DISABLED_QR`, `INACTIVE_PRODUCT`, `CONCURRENCY_CONFLICT`).
- **`Wallet`**: User points balance ledger summary.
- **`PointsTransaction`**: Immutable double-entry ledger (`EARNED`, `WITHDRAWAL_RESERVED`, `WITHDRAWAL_REFUNDED`).
- **`Withdrawal`**: Cashout requests with UPI payment metadata and audit tracking (`PENDING`, `APPROVED`, `REJECTED`, `PAID`).

---

## 6. API Endpoints Reference

### Authentication (`/api/auth`)
- `GET /api/auth/google`: Initiates Google OAuth consent flow with CSRF protection.
- `GET /api/auth/google/callback`: Verifies Google ID token and issues session cookie.
- `GET /api/auth/config`: Returns authentication setup status and dev mode flags.
- `GET /api/auth/dev-login`: Development-only 1-click login as customer or admin.
- `GET /api/auth/me`: Returns current authenticated user and wallet balance.
- `POST /api/auth/logout`: Clears session and invalidates cookie.

### QR Code Management (`/api/qr`)
- `POST /api/qr/redeem`: Customer endpoint to redeem a physical box QR code (Rate-limited, concurrency-safe).
- `GET /api/qr/redemptions`: Customer endpoint returning own redemption history with pagination.
- `POST /api/qr/generate` *(Admin)*: Generates a batch (1–500) of cryptographically secure physical box QR codes.
- `GET /api/qr` *(Admin)*: Lists QR codes with pagination, product filter, and status filter (excluding hashes).
- `GET /api/qr/stats` *(Admin)*: Returns aggregate QR code counts (total, active, redeemed, disabled).
- `GET /api/qr/:id` *(Admin)*: Fetches QR code metadata without token hashes.
- `PATCH /api/qr/:id/disable` *(Admin)*: Disables an active unused code; rejects requests on redeemed codes.

### Product Management (`/api/products`) — Admin Only
- `POST /api/products`: Creates a new product with validated `name` and unique `productCode`.
- `GET /api/products`: Lists products with search, active filters, and QR code counts.
- `GET /api/products/:id`: Fetches product details and QR statistics.
- `PUT /api/products/:id`: Updates product name, code, description, or active status.
- `PATCH /api/products/:id/status`: Toggles active/inactive status.
- `DELETE /api/products/:id`: Deletes a product with 0 QR codes; rejects if QR codes exist.
