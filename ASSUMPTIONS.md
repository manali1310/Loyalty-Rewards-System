# Assumptions & Design Decisions

This document tracks all foundational architecture, security, and business assumptions established across development phases.

---

## 1. Business Economics & Reward Rules

- **Fixed Points per Scan**: Every valid, unique physical box QR scan awards exactly **1,000 points**. Variable point values are disallowed.
- **Conversion Rate**: **1,000 points = ₹10** (100 points = ₹1 INR).
- **Minimum Withdrawal Threshold**: **₹100** (equivalent to **10,000 points**). Withdrawal requests below this threshold must be rejected by both client UX validation and backend business logic.
- **Single Redemption**: Every physical QR code is linked to a single physical product box and can only be redeemed once. Once redeemed, the status becomes `REDEEMED` and the record becomes immutable.
- **Backend Authority**: Points balances, transaction ledgers, and withdrawal eligibility are determined exclusively by the backend database. Client-side state is never trusted.

---

## 2. Security & Token Cryptography (Phase 5)

- **256-Bit Entropy**: Redeemable QR tokens must have at least 256 bits of cryptographic entropy, generated via `crypto.randomBytes(32).toString('hex')`.
- **Zero Plaintext Token Storage**: Raw redeemable tokens are NEVER stored in the database. Only one-way cryptographic SHA-256 hashes (`secureTokenHash`) are persisted in the `qr_codes` MySQL table.
- **Ephemeral QR Output**: Raw redeemable tokens and generated QR images are provided strictly once in the generation API response for immediate printing or label production. The server does not retain or provide an endpoint to re-fetch raw tokens.
- **Hash Leakage Prevention**: Ordinary QR listing APIs (`GET /api/qr`) must never expose `secureTokenHash` in API responses to protect against offline dictionary attacks.
- **Ledger Immutability**: Redeemed QR codes cannot be disabled, reactivated, or deleted, ensuring the integrity of historical reward ledger entries.
- **Deactivation Over Deletion**: Products with associated QR codes cannot be deleted from the database. Admins must deactivate products (`isActive: false`) to preserve referential integrity and audit trails.

---

## 3. Identity & Authentication (Phase 3)

- **Single Sign-On Provider**: Google OAuth 2.0 is the sole authentication provider for both new profile creation and returning user sign-in. Traditional username/password authentication is intentionally excluded.
- **Automatic Account Provisioning**: First-time Google sign-ins automatically receive a `User` entity with `role: CUSTOMER` and an initial `Wallet` record with `balancePoints: 0` in a single transaction.
- **Admin Role Assignment**: The `ADMIN` role cannot be requested or modified by users. Initial admin users are provisioned via `ADMIN_INITIAL_EMAIL` in `server/.env` or via direct database administration.
- **HttpOnly Cookies**: Session tokens are stored in `HttpOnly`, `SameSite=Lax` cookies, protecting against token theft via XSS.

---

## 4. Frontend & Admin Console Design (Phase 4 & 5)

- **Role Guarding**: Customer routes are protected by `ProtectedRoute`. Administrator routes (`/admin/*`) are guarded by `AdminRoute`, which displays a 403 Forbidden screen if a customer attempts access.
- **Print Optimization**: QR label sheets use `@media print` CSS to hide non-label elements (sidebars, navigation, action buttons) and render multi-column label grids suitable for physical box printing.
- **Placeholder Transparency**: Features planned for subsequent phases (QR redemption in Phase 6, points crediting in Phase 7, withdrawal payouts in Phase 8) display clear informational placeholder notices rather than pretending operations succeeded.
