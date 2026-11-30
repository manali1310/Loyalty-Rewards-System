# AI Development Log

## Overview & Assignment Compliance
This log documents the iterative engineering process, key user prompts, and critical cases where AI mistakes were caught, analyzed, and corrected per the assignment specification.

---

## 5 to 10 Key Prompts / Interactions

### Prompt 1: Initial Architecture & Tech Stack Scaffolding (Phase 1 & 2)
> *"Inspect the entire existing project structure and configure frontend (React, TypeScript, Vite) and backend (Node.js, Express, TypeScript, Prisma, MySQL). Ensure fixed economics: 1,000 pts = ₹10, min withdrawal ₹100."*
- **Outcome**: Established modular client/server structure, Prisma database schema, and health check endpoints.

### Prompt 2: Cryptographic QR Generation & Storage (Phase 5)
> *"Implement secure batch QR generation for products. Store ONLY SHA-256 hashes in MySQL—never raw tokens. Generate high-resolution printable sticker sheets for product boxes."*
- **Outcome**: Implemented `crypto.randomBytes(32)` tokens, SHA-256 database hashing, batch pagination, and print CSS layout for physical packaging.

### Prompt 3: Concurrency-Safe QR Redemption & Double-Spend Guard (Phase 6)
> *"Implement QR scanning verification on real MySQL. Ensure code reuse is strictly prevented and test with 5 simultaneous parallel requests for the same QR code."*
- **Outcome**: Built atomic conditional status transition inside `prisma.$transaction`. Tested concurrency: exactly 1 request succeeded, 4 were rejected.

### Prompt 4: Atomic Wallet Crediting & Immutable Double-Entry Ledger (Phase 7)
> *"Wire atomic wallet crediting directly into the QR redemption transaction. Add `qrCodeId @unique` on `PointsTransaction` to guarantee no duplicate credits at the DB engine level."*
- **Outcome**: Created real-time wallet summary, transaction history ledger, and 24 MySQL integration tests.

### Prompt 5: UPI Payout Requests & Admin Approvals (Phase 8 & 9)
> *"Build the complete withdrawal lifecycle: customer requests UPI payout (enforcing ₹100 / 10,000 pts minimum), points are reserved in escrow, admin approves/rejects with atomic refunds."*
- **Outcome**: Added customer payout modal, validation rules, admin approvals/rejections, and complete analytics overview cards.

### Prompt 6: Mobile LAN Access for Physical QR Scanning
> *"When scanning printed QR codes with a phone camera on Wi-Fi, the phone says 'site can't be reached'. Fix QR URL generation so phones open the site without errors."*
- **Outcome**: Dynamic LAN IP detection (`192.168.1.7`) in QR service and Vite proxy configuration.

### Prompt 7: Direct Email & Phone Authentication with Auto-Redeem
> *"Leave Google OAuth as primary; change the system so customers can log in or sign up with Name, Email, Phone, and Password. If they scan a QR code first, preserve the token and credit points automatically after signup."*
- **Outcome**: Implemented salted scrypt password authentication, tabbed Login/Signup UI, and seamless token preservation across registration.

---

## Cases Where the AI Was Wrong & How It Was Corrected

### Case 1: AI Hardcoded `localhost:5000` Causing "Failed to Fetch" on Mobile Phones
- **What the AI Did Wrong**:
  When setting up API communication, the AI hardcoded `http://localhost:5000` in `client/.env` and `client/src/services/api.ts`.
- **How I Noticed**:
  When testing the printed QR code with a physical smartphone connected to the local Wi-Fi network, the page opened at `http://192.168.1.7:5173`, but login and signup immediately failed with `Backend Server Offline (Port 5000)` and `TypeError: Failed to fetch`. The smartphone was trying to connect to `localhost:5000` on the phone itself instead of the host machine.
- **How It Was Fixed**:
  1. Updated `client/vite.config.ts` to include a reverse proxy forwarding `/api` to `http://127.0.0.1:5000`.
  2. Changed `client/.env` to `VITE_API_BASE_URL=/api` and updated `api.ts` so mobile browsers always make relative API calls through Vite on port 5173.
  3. Verified directly from mobile devices: connection succeeded with 0 errors.

---

### Case 2: AI Marked QR Redemption "Complete" Without Crediting Points to Wallet
- **What the AI Did Wrong**:
  At the end of Phase 6, the AI implemented `redeemQRCode()` which updated the QR status from `ACTIVE` to `REDEEMED` and returned `{ pointsAwarded: 1000 }`. However, it left a comment `"Phase 7 Boundary"` and never actually credited the user's `Wallet.balancePoints` or created a `PointsTransaction` record in MySQL. Existing tests passed because they only asserted the returned JSON object, not the actual database state.
- **How I Noticed**:
  I inspected the database after redeeming a test QR code and noticed that the customer's wallet balance remained 0 points.
- **How It Was Fixed**:
  1. Added a schema migration adding a strict `qrCodeId String? @unique` relation to `PointsTransaction`.
  2. Refactored `redeemQRCode()` to run a single atomic ACID `prisma.$transaction`:
     - Step 1: Atomic `updateMany` checking `status == ACTIVE`.
     - Step 2: Atomic `wallet.upsert` incrementing `balancePoints` by 1,000.
     - Step 3: Creation of `PointsTransaction` with `type: EARNED`.
     - Step 4: Creation of `RedemptionAudit` log.
  3. Added 24 automated tests in `server/tests/wallet-points.test.ts` verifying database-level balance increments and rollback safety.

---

### Case 3: AI Initially Dropped Scanned QR Tokens During Authentication Redirects
- **What the AI Did Wrong**:
  When an unauthenticated customer scanned a QR code, the system redirected them to `/login`, but after logging in or signing up, the server redirected them to the generic `/dashboard`, losing the scanned token. The customer was forced to open their camera and scan the QR code a second time.
- **How I Noticed**:
  Simulating first-time customer onboarding showed a frustrating user experience where scanning led to login, but after login, the user had to scan again to get points.
- **How It Was Fixed**:
  1. Updated `ProtectedRoute.tsx` to intercept `?token=...` from the URL and persist it to `localStorage` as `pending_qr_token`.
  2. Updated `Login.tsx` to display a **"🎁 Scanned QR Code Detected!"** banner and forward `returnTarget` (`/scanner?token=...`).
  3. Updated `QRScanner.tsx` to check for `pendingToken` on mount, bypass camera requirements, and present the confirmation dialog immediately to claim the 1,000 points.

---

## Summary of Completed Phases (Phases 1–10)
- **Phase 1 & 2**: Full-stack scaffolding, Prisma MySQL models (`users`, `products`, `qr_codes`, `wallets`, `points_transactions`, `withdrawals`).
- **Phase 3 & 4**: Authentication, responsive layouts, Customer & Admin navigation.
- **Phase 5**: Product catalog management, cryptographic batch QR generator (SHA-256), printable box stickers.
- **Phase 6**: Anti-fraud scanning, MySQL ACID concurrency protection, single-use enforcement.
- **Phase 7**: Atomic wallet crediting, double-entry ledger, transaction history with pagination.
- **Phase 8 & 9**: UPI withdrawal workflow (₹100 threshold), points escrow reservation, admin approval/refund system, analytics dashboard.
- **Phase 10**: Direct Email/Phone/Password authentication, mobile LAN reachability, and end-to-end integration testing (80/80 tests passing).
