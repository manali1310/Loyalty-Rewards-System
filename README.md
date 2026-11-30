# Customer Loyalty Rewards System

A full-stack customer loyalty rewards platform featuring Google Sign-In, local SQLite database persistence via Prisma ORM, physical product box QR code management with 256-bit cryptographic token generation, printable labels, concurrency-safe QR redemption, anti-fraud audit logging, wallet balance ledgers, and UPI withdrawal processing.

---

## Business Rules & Reward Economics

- **QR Scan Reward**: Exactly **1,000 points** awarded per valid, unique QR code scan.
- **Points Value**: **1,000 points = ₹10** (100 points = ₹1).
- **Minimum Withdrawal**: **₹100** (equivalent to **10,000 points**).
- **Single Redemption**: Each physical QR code can be redeemed only once. Double redemptions are prevented via atomic conditional MySQL database updates.
- **Secure Token Storage**: Only cryptographic SHA-256 hashes of QR tokens are persisted in SQLite; raw tokens are never saved on the server.
- **Wallet Integrity**: Wallet balances are strictly derived on the backend using database transactions and double-entry ledger records.
- **Authentication**: Single verified Google OAuth 2.0 identity for both customer registration and login.
- **Role Isolation**: Only `ADMIN` accounts can manage products, view metrics, and generate QR code batches.

---

## Technology Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS v3, React Router 7, Lucide React icons, `html5-qrcode`.
- **Backend**: Node.js, Express, TypeScript, `tsx` runtime, `zod` validation, `qrcode` library.
- **Authentication**: Google OAuth 2.0 via `google-auth-library` + `express-session` (HttpOnly cookies).
- **Database**: SQLite (local file; no database server required).
- **ORM**: Prisma ORM (Client v6.19.3).
- **Testing**: Vitest & Supertest (Vitest & Supertest automated tests (run locally with `npm test`)).

---

## User Portals & Routes

### Customer Portal
| Route | Page | Description |
| :--- | :--- | :--- |
| `/` | **Landing / Home** | Overview of loyalty rules, ₹10/1k pts conversion, minimum ₹100 withdrawal, and live system diagnostics. |
| `/login` | **Sign In** | Clean Google OAuth button with instant account provisioning for new profiles and 1-click dev quick sign-in. |
| `/dashboard` | **Customer Dashboard** | Live points balance, ₹ value, withdrawal goal progress bar, quick actions, and recent activity. |
| `/scanner` | **QR Scanner (Phase 6)** | Live device camera scanning via `html5-qrcode` + manual token entry, pre-submission confirmation screen, concurrency-safe redemption, and personal redemption history. |
| `/wallet` | **Wallet & Points** | Tabbed points audit ledger and payout history. |
| `/withdraw` | **Withdraw Points** | Payout request form with ₹100 minimum validation and UPI VPA address input. |
| `/profile` | **Customer Profile** | Verified Google profile details, member registration date, role badge, and session logout. |

### Administrator Console
| Route | Page | Description |
| :--- | :--- | :--- |
| `/admin` | **Admin Dashboard** | Operations summary, total products, active QR counts, redeemed vouchers, pending payouts, and recent live activity feed. |
| `/admin/products` | **Product Management** | Product catalog table, search/filter, Create/Edit modals, status toggle, and deletion safeguards. |
| `/admin/qr` | **QR Code Management** | Paginated QR inventory with product/status filters, deactivation action, and Batch Generation modal. |
| `/admin/withdrawals` | **Payout Approvals** | Manage pending UPI redemption requests, approve with transaction reference, or reject with automatic points refund. |
| Modal | **Printable QR Sheet** | Print-ready labels (`window.print()` / A4 grid) with product details, QR images, and serial numbers. |

---

## Getting Started

### 1. Prerequisites
- **Node.js** v18+ (tested on Node v24)
- **Google Cloud Console** account (for OAuth 2.0 Client credentials)

### 2. Configure Environment Variables
Copy `server/.env.example` to `server/.env`. The default SQLite database URL is already configured:
```env
# Database (Note: special characters in passwords must be URL-encoded, e.g. @ is %40)
DATABASE_URL="file:../dev.db"

# Google OAuth 2.0 Credentials
GOOGLE_CLIENT_ID=your_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback

# Initial Admin Email
ADMIN_INITIAL_EMAIL=admin@example.com
```

### 3. Setup Database Schema & Seed Data
```bash
# Generate Prisma client and create/update the SQLite schema
npm run db:generate
npm run db:migrate

# Seed sample products and admin user
npm run db:seed
```

### 4. Run the Development Servers
```bash
# Starts Express API (port 5000) and React frontend (port 5173) concurrently
npm run dev
```

### 5. Run Automated Tests
```bash
# Run the automated test suite
npm test
```

---

## Security & Anti-Fraud Highlights (Phase 6)

1. **Atomic Concurrency Protection**: Double redemption is prevented via conditional database updates (`UPDATE ... WHERE status = 'ACTIVE'`). SQLite serializes writes; the unique transaction constraint provides a second line of defence against duplicate point credits.
2. **Rate Limiting**: Redemption requests are restricted by an in-memory sliding-window limiter (15 requests/min per IP/user) to prevent token brute-forcing.
3. **Session Identity Enforcement**: The redeeming user is identified strictly from the verified server session (`req.user.id`). User ID spoofing from request bodies is completely ignored.
4. **Hardcoded Reward Values**: The reward is fixed to 1,000 points (₹10 value) on the backend; frontend-supplied points are disregarded.
5. **No Plaintext Token Logging**: Audit logs (`redemption_audits`) record event types, results, reasons, and timestamps, never plaintext tokens.
6. **Audit Trail**: Every scan attempt (success, invalid token, already redeemed, disabled code, inactive product, concurrency conflict) is recorded in `redemption_audits`.


## Local setup with SQLite (no MySQL required)

1. Install Node.js 20 or newer.
2. From the repository root run `npm install`, `npm install --prefix server`, and `npm install --prefix client`.
3. Copy `server/.env.example` to `server/.env`. The default SQLite URL is `file:../dev.db`; no database server or manual database creation is required.
4. Run `npm run db:generate`, then `npm run db:migrate` (this runs Prisma `db push` and creates the SQLite file automatically), then `npm run db:seed`.
5. Run `npm run dev` and open `http://localhost:5173`.

Google sign-in still requires valid Google OAuth credentials in `server/.env`; the application does not provide password-based login.
