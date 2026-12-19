# RupeeTrack — iPhone expense tracker (PWA)

## Included
- Monthly dashboard, income/expense tracking
- Category and overall monthly budgets
- Account balances (cash, bank, UPI, cards, investments, loans)
- Recurring transaction templates (tap Add to post)
- Category spending and 6-month trend reports
- CSV export
- Offline caching and local browser storage

## Important privacy notes
Transaction data is stored in this browser's localStorage on this device. It is not synced or backed up. Clearing Safari website data can erase it. Export CSV regularly and keep it somewhere safe.
This first web version does not implement Face ID. The app-lock feature needs a secure authentication flow; a native iOS app can use LocalAuthentication/Face ID directly. Do not rely on a client-only PIN as strong protection for financial data.

## Install on iPhone
A PWA must be served from an HTTPS website to install reliably. Opening index.html as a local file is not enough for service-worker offline installation.
1. Extract this ZIP on your computer.
2. Publish the folder as a static HTTPS site (for example, a private GitHub repository with GitHub Pages, or another static host).
3. Open the HTTPS URL in Safari on your iPhone.
4. Tap Share → Add to Home Screen → Add.
5. Launch RupeeTrack from the new Home Screen icon. Open it once while online so offline files are cached.
6. Add a test transaction, then enable Airplane Mode and confirm the app still opens.

For a private finance app, use a private hosting arrangement and avoid sharing the URL. The hosting server serves the app files; transaction data remains in Safari storage on the iPhone.

## Development
Edit index.html. The service worker cache version is in sw.js; increment CACHE when shipping updates.
