# EasyDocs Lanka – Fresh Start

Premium mobile-first invoicing PWA starter for EasyDocs Lanka Pvt Ltd.

## Included in this first build
- Customer create/edit and duplicate phone number check
- Clipboard paste helper for customer details (browser permission permitting)
- Service/item management
- Invoice item search (not a dropdown)
- Quantity controls and automatic totals
- Advance payment and balance calculation
- Invoice history and printable invoice layout
- Browser print dialog can save/open as PDF
- JSON backup download and restore
- LKR currency; no tax fields
- Responsive iPhone-friendly layout and PWA manifest

## Important limitations in this starter
- Records currently save in the browser's local storage on this device.
- Google Drive OAuth, server-side daily scheduled backups, and cross-device sync are NOT connected yet.
- For reliable daily Drive backups, the next phase needs a secure backend/scheduled job and Google OAuth setup. Do not store Google passwords or client secrets in this static app.
- Contact import is clipboard-based; direct iOS Contacts access requires a separate permission-capable integration.

## Deploy to GitHub Pages
1. Create a new GitHub repository, e.g. `easydocs-lanka-app` (or a new branch/repository for the fresh build).
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. In GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Open the published URL in Safari on iPhone.
5. Safari Share → Add to Home Screen.

## Test before using with real customer data
Use sample customers and invoices first. Download a JSON backup after testing. Do not rely on this starter for sole storage of business records until cloud backup and restore have been implemented and tested.
