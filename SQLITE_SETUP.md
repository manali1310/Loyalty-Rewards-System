# SQLite setup (Windows PowerShell)

This project has been adapted from MySQL to SQLite. You do not need WAMP, MySQL, phpMyAdmin, or a manually-created database.

From the extracted repository root (the folder containing the root `package.json`):

```powershell
# Install root runner and each app's dependencies
npm.cmd install
npm.cmd install --prefix server
npm.cmd install --prefix client

# Create local environment file (only the first time)
Copy-Item server\.env.example server\.env

# Generate Prisma Client for SQLite and create/update the local schema
npm.cmd run db:generate
npm.cmd run db:migrate

# Add demo products and the configured admin seed record
npm.cmd run db:seed

# Start API and web client together
npm.cmd run dev
```

Open `http://localhost:5173`. The API health endpoint is `http://localhost:5000/api/health`.

The database file is created automatically at `server/dev.db` by Prisma using `DATABASE_URL="file:../dev.db"` (relative to `server/prisma/schema.prisma`). Back up this file to preserve local data. Do not commit it.

Google OAuth still requires valid Google Cloud OAuth client credentials in `server/.env`. The seed creates/configures the initial admin user record using `ADMIN_INITIAL_EMAIL`; it does not create a password login. Use the same Google email to authenticate as that admin.

If PowerShell blocks `npm.ps1`, use `npm.cmd` exactly as shown above. If `server/.env` already exists, edit it instead of overwriting it with the example.

To run tests after dependencies are installed: `npm.cmd test`. To build: `npm.cmd run build`.
