# Crazy Cravings — Security update (Phase 1)

## Included files

- `app.html`: updated login flow using Firebase Authentication (email + password), email verification, and auth-gated Firestore listeners.
- `data.js`: the original visual assets, copied unchanged.
- `firestore.rules`: restrictive Firestore rules with an email allowlist placeholder.

## Important

The administrator allowlist is already configured for `emmanuelbarbozadasilva@gmail.com` in **both** `firestore.rules` and the `AUTHORIZED_EMAILS` array near the Firebase bootstrap in `app.html`. To authorize another staff member later, add their exact, lowercase email to both lists before publishing the rules.

The rule grants full read/write access to the app's shared data to each email on that allowlist. It does not implement separate staff roles. A later phase can add read-only or manager permissions if the company needs them.

## Deployment order

1. Back up the current Firestore data and save a copy of the current Security Rules.
2. In Firebase Console, open **Authentication → Sign-in method** and enable **Email/Password**.
3. In **Authentication → Users**, create the company user account(s) manually. Do not add a public sign-up form to the app.
4. Replace the `app.html` currently hosted with this updated `app.html`. Keep `data.js` in the same folder/path because the page loads it as `data.js`.
5. Confirm that `emmanuelbarbozadasilva@gmail.com` is the intended administrator, then publish the included `firestore.rules` without changing the allowlist. Keep the same email in the `AUTHORIZED_EMAILS` array in `app.html`.
6. Open the app, enter the authorized email and password. On the first sign-in, the app will send a verification email and sign out. Verify the email, then sign in again.
7. Test all workflows: Quotes, Invoice PDF, Invoice Status, Contacts, Cash Book, and Agenda integration. Confirm that another account not on the allowlist receives permission denied.

## What changed in `app.html`

- Removed the two hardcoded passwords from client-side JavaScript.
- Removed the `sessionStorage` flag that could be set manually to bypass the login screen.
- Added Firebase Authentication email/password sign-in.
- Added email verification before showing private app data.
- The app checks the signed-in email against a client-side allowlist for a clear denial message; the server-side Firestore allowlist remains the real security boundary.
- Firestore listeners are only attached after Firebase confirms an authenticated, verified, allowlisted session.
- Firestore listeners are unsubscribed on sign-out; the browser's local cache for invoices, quotes, ledger and contacts is cleared, and the page reloads to drop private form drafts from memory.
- Improved HTML escaping for dynamic values and changed the Agenda event table to use `textContent` instead of inserting event data as HTML.

## Limitations / next security work

- These changes are a first security baseline, not a full security certification.
- The allowlisted users currently share the same permissions. Do not add staff unless they should be able to see and modify all shared records.
- Firestore field-level validation and server-side validation for financial totals, late fees, invoice numbering and event links still need a dedicated pass.
- Configure Firebase App Check and restrict the Firebase API key to the required APIs and authorized domains.
- The app still uses some localStorage cache while a signed-in session is active. It is not a secure vault; users with access to the signed-in browser profile can inspect browser storage.
- The email action still opens the user's mail app via `mailto:` and requires the invoice PDF to be attached manually; this update does not add server-side email delivery.
- This update does not modify Firestore data or delete any existing records.

## Rollback

If an issue occurs, restore the saved previous `app.html` and previous Firestore Rules. Keep the `data.js` asset file available. Do not roll the database back unless a separate data backup restore is necessary.
