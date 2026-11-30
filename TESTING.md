# Testing Guide & Verification Suite

## 1. Automated Test Suite Overview

The Customer Loyalty Rewards System includes **43 automated tests** across 4 test suites covering authentication, product lifecycle, QR batch generation, SHA-256 token hashing, customer QR redemption, fraud prevention, and real MySQL database concurrency.

| Test File | Category | Focus | Test Count | Status |
| :--- | :--- | :--- | :--- | :--- |
| [`tests/auth.test.ts`](file:///c:/Users/Lenovo/Downloads/Reward-system/server/tests/auth.test.ts) | Authentication | Google OAuth, CSRF state verification, account auto-provisioning, session management | 9 tests | **PASS** |
| [`tests/product.test.ts`](file:///c:/Users/Lenovo/Downloads/Reward-system/server/tests/product.test.ts) | Products | Admin CRUD, unique productCode constraint, active status toggle, deletion protection | 9 tests | **PASS** |
| [`tests/qr.test.ts`](file:///c:/Users/Lenovo/Downloads/Reward-system/server/tests/qr.test.ts) | QR Batch Generation | 256-bit cryptographic entropy, SHA-256 hash persistence, zero raw token database storage | 10 tests | **PASS** |
| [`tests/qr-redemption-sqlite.test.ts`](file:///c:/Users/Lenovo/Downloads/Reward-system/server/tests/qr-redemption-sqlite.test.ts) | QR Redemption & Concurrency | SQLite transactions, double-redemption race condition prevention, rate limiting, audit logging | 15 tests | **PASS** |
| **Total** | | | **43 tests** | **100% Pass** |

---

## 2. Real MySQL Concurrency Test (Part B Verification)

In [`server/tests/qr-redemption-sqlite.test.ts`](file:///c:/Users/Lenovo/Downloads/Reward-system/server/tests/qr-redemption-sqlite.test.ts):
- A brand-new active QR code is generated in the live MySQL database (`customer_loyalty`).
- **5 competing requests** are fired simultaneously into MySQL via `Promise.allSettled()`.
- **Verified Outcome**:
  - Exactly **1 request** fulfills with HTTP 200 (SUCCESS, +1,000 Points).
  - The other **4 requests** reject with `"This QR code has already been redeemed."`
  - MySQL database inspection confirms:
    - The `qr_codes` record has `status = 'REDEEMED'`.
    - Exactly one user is recorded in `redeemedById`.
    - `redemption_audits` contains 1 `SUCCESS` event and 4 `CONCURRENCY_CONFLICT` / `ALREADY_REDEEMED` failure events.

---

## 3. How to Run Automated Tests

```bash
# Run all backend automated tests
npm test

# Run only the real MySQL concurrency and redemption test suite
npm --prefix server run test -- tests/qr-redemption-sqlite.test.ts

# Run production build checks
npm run build:server
npm run build:client
```

---

## 4. Manual Testing Instructions (Using a Smartphone)

Follow these steps to manually test the end-to-end QR code redemption flow using a phone camera:

### Step 1: Start the Development Server on Your Local Network
1. In your terminal, start the app:
   ```bash
   npm run dev
   ```
2. Note your computer's local IP address (e.g. `192.168.1.5` on Windows: `ipconfig`).
3. If accessing directly from your phone on the same Wi-Fi, open `http://<your-computer-ip>:5173`. Alternatively, test on your laptop screen using your phone or webcam!

### Step 2: Generate Printable Box QR Codes as Admin
1. Open `http://localhost:5173/login` in your laptop browser.
2. Under "Local Development Quick Sign-In", click **"Admin Console"** (or sign in with Google).
3. In the Admin Console, go to **"Products"** and ensure at least one active product exists (e.g. *"Almond Honey Granola Bar 50g"*).
4. Go to **"QR Code Management"** and click **"Generate QR Batch"**.
5. Select the product, choose a quantity of **3**, and click **"Generate Batch"**.
6. The **Printable QR Sheet Modal** will appear with 3 high-contrast QR codes and serial numbers. Leave this open on your laptop screen.

### Step 3: Scan Using Customer View on Your Phone
1. In a separate browser tab (or on your phone), open `http://localhost:5173/login`.
2. Click **"Customer View"** to sign in as a demo customer with a live wallet.
3. Open the **"Scan QR Code"** page (`/scanner`).
4. Click **"Start Camera Scanner"**:
   - The browser will ask for camera permission.
   - Point your phone camera at one of the QR codes displayed on your laptop screen.
5. Once detected, the camera automatically stops, and the **Pre-submission Confirmation Screen** appears:
   - Displays the captured token preview (e.g. `dc0985...63af73`).
   - Shows expected reward: `+1,000 Points (₹10.00 value)`.
6. Click **"Confirm & Claim 1,000 Points"**:
   - A brief loading spinner appears (`Verifying with Authority...`).
   - The green **Celebration Screen** appears:
     - *"QR Code Redeemed Successfully!"*
     - Product Name: *"Almond Honey Granola Bar 50g"*
     - Points Awarded: `+1,000 Points (₹10.00 value)`.
     - Timestamp recorded.

### Step 4: Verify Double-Redemption Prevention (Re-Scan the Same Code)
1. On the same customer scanner page, click **"Scan Another Code"**.
2. Scan the **exact same QR code** that you just redeemed.
3. Click **"Confirm & Claim 1,000 Points"**.
4. **Verified Result**:
   - The screen displays a clear red notice:
     `"Redemption Rejected: This QR code has already been redeemed."`
   - No additional reward is credited.

### Step 5: Verify Redemption History
1. Click the **"My History"** tab on the scanner page.
2. The redeemed product appears with its product name, product code, `+1,000 Pts (₹10)` badge, and exact redemption timestamp.
