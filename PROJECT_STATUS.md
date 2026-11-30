# Project Status

## Project
Customer Loyalty Rewards System

## Core Business Rules
- **Database**: SQLite with Prisma ORM
- **Authentication**: Google OAuth 2.0 (Single sign-in and registration provider) + Session RBAC (`CUSTOMER` / `ADMIN`)
- **Scan Reward**: Exactly 1,000 points per valid, unique QR code scan
- **Conversion Rate**: 1,000 points = ₹10 (100 points = ₹1)
- **Minimum Withdrawal**: ₹100 (10,000 points) via UPI
- **Single Redemption**: Physical box QR codes can be redeemed only once
- **Zero Plaintext Storage**: Only SHA-256 hashes of QR tokens are persisted in SQLite
- **Double-Redemption Prevention**: Enforced at the SQLite transaction level via atomic conditional updates and DB-level unique foreign keys
- **Atomic Double-Spend Prevention**: Payout requests reserve points inside an ACID transaction; administrative rejection restores points with an audit trail

## Development Status
- [x] **Phase 1: Project scaffold & foundations** (Completed)
- [x] **Phase 2: Database design (SQLite + Prisma ORM)** (Completed)
- [x] **Phase 3: Google authentication** (Completed)
- [x] **Phase 4: Customer frontend** (Completed)
- [x] **Phase 5: Product and QR management** (Completed)
- [x] **Phase 6: QR scanning, verification and fraud prevention** (Completed)
- [x] **Phase 7: Points and wallet system** (Completed)
- [x] **Phase 8: Withdrawals & UPI payouts** (Completed)
- [x] **Phase 9: Admin dashboard & payout management** (Completed)
- [ ] **Phase 10: End-to-end integration & viva demo readiness** (Ready)
- [ ] **Phase 11: Documentation and deployment**

---

## Phase 8 & 9 Accomplishments (Withdrawals & Admin Dashboard)

### 1. Customer Payout Request System (`/api/withdrawals`)
- **`POST /api/withdrawals`**:
  - Enforces minimum threshold of ₹100 (10,000 points).
  - Validates UPI VPA handle (`user@bank` format).
  - Uses an atomic SQLite transaction (`prisma.$transaction`) to verify wallet balance, deduct `pointsRequired`, create a `WITHDRAWAL_RESERVED` ledger entry, and create a `PENDING` withdrawal record.
  - Zero double-spending risk.
- **`GET /api/withdrawals/my`**:
  - Customer can review the real-time status of their payout requests (`PENDING`, `APPROVED`, `PAID`, `REJECTED`).

### 2. Admin Payout Management & Approvals (`/admin/withdrawals`)
- **`GET /api/withdrawals`**:
  - Admin view with status filtering (`PENDING`, `PAID`, `REJECTED`, `ALL`) and pagination.
  - Displays customer name, email, points, rupee amount, and UPI address.
- **`PATCH /api/withdrawals/:id/status`**:
  - **Approve (Mark PAID)**: Admin inputs UPI Transaction Reference (UTR) and audit note.
  - **Reject & Refund**: Status changes to `REJECTED`, the reserved points are automatically refunded back to the customer's wallet balance, and a `WITHDRAWAL_REFUNDED` transaction is appended to the points ledger.
- **`GET /api/withdrawals/metrics`**:
  - Aggregates pending count, paid count, rejected count, and total rupees disbursed.

### 3. Admin Operational Overview & Analytics (`/api/admin/overview`)
- **Real-Time KPIs**:
  - Total Customers registered.
  - Total Products & Active Products.
  - Total QR Codes minted, in circulation, and redeemed.
  - Total Points and equivalent rupees issued.
  - Total Pending vs Paid out rupees.
  - Live activity feed showing recent QR redemptions and payout requests.

### 4. Frontend Integration
- **Customer Withdraw View (`Withdraw.tsx`)**:
  - Live points balance check, input validation (min ₹100), UPI ID formatting, instant feedback, and balance updates.
- **Admin Withdrawals Console (`Withdrawals.tsx`)**:
  - Filter tabs, metric summary cards, approval modal with UTR input, rejection modal with mandatory reason, and status badges.
- **Admin Layout (`AdminLayout.tsx`)**:
  - Added "Payout Requests" menu item with active link navigation.
- **Admin Overview (`AdminDashboard.tsx`)**:
  - Quick action links to Payout Approvals and QR generation.

---

## Complete End-to-End Capstone Lifecycle
1. **Admin logs in** ➔ Creates Product ➔ Generates batch of unique QR codes (SHA-256 tokens).
2. **Customer logs in** ➔ Scans QR code with camera or manual input.
3. **Backend atomically** validates token, marks QR `REDEEMED`, credits 1,000 points (₹10), and logs to ledger.
4. **Customer checks Wallet** ➔ Sees live points balance and audit history.
5. **Customer requests Payout** ➔ Enters ₹100 and UPI ID ➔ Points are reserved (`WITHDRAWAL_RESERVED`).
6. **Admin checks Payouts Console** ➔ Reviews request ➔ Approves (marks `PAID`) or Rejects (auto-refunds points).
