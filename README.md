# Xgo Warehouse Barcode Scanner AI v1000.0

Wide-area warehouse barcode scanning, zone by zone — aisles, bays and levels. Manual entry, optional camera scan, inventory, search, low-stock alerts, smart local sorting, duplicate detection, CSV/JSON export. A$20/month. By Joel Garland / Xgo.

## How to use — step by step
1. Open `index.html` in your browser (phone-first, works offline).
2. Pick a zone: aisle, bay and level where you are standing.
3. Scan with camera if your browser supports it, or type/paste the barcode manually.
4. Add name and quantity. Same barcode + same location merges; duplicate detection warns if it also lives in another zone.
5. Move to the next bay and repeat — the wide-area workflow.
6. Check Zones for low stock, search Inventory, export CSV/JSON.

## Features
- Manual barcode entry (always works)
- Optional camera scanning via BarcodeDetector — only after you tap Start and grant permission
- Simulated wide-area scan (demo sample stock, clearly labelled)
- Inventory with quantity +/-, delete, location, low-stock threshold
- Search, zone filter, low-stock and duplicate filters
- Smart sorting local rules: location, low first, name, quantity
- Export CSV/JSON, copy JSON, import JSON, demo stock
- localStorage on this device only — no cloud, no account, no tracking

## Honest limits
No fake AI: smart sorting and duplicate detection are local rules, not machine learning. This page does not access your camera unless you tap Start camera, your browser supports BarcodeDetector, and you grant permission; otherwise use manual entry. Simulated scan adds demo sample stock and does not read real barcodes. Not a warehouse management system; follow workplace safety rules and watch forklifts. Clearing browser data deletes stock — export is your backup.

## Permission rule
Ask first before coding: open an issue, pull request only, at least one approval from moelzy, moelzy merges. All Rights Reserved.

## Style + picture guide
- Big transparent 3D realistic icon (`icon.webp`, AI-generated illustration) behind the title writing, spacey 3D icon buttons, smaller clearer font.
- Labelled SVG picture diagram in Guide/Help: Pick zone → Scan barcode → Check low stock → Export list.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Files (18 top-level entries)

`.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODE_OF_CONDUCT.md` · `CODEOWNERS` · `CONTRIBUTING.md` · `icon.webp` · `index.html` · `LICENSE` · `PRIVACY.md` · `README.md` · `SECURITY.md` · `SUPPORT.md` · `test.js`

The app/demo files are the starting point; the support, privacy, security, licence, changelog and GitHub permission files explain the honest demo/starter limits and how to get help. Ask first / pull request only / only moelzy merges; never send passwords, card details or one-time codes. Where a subscription is shown, pay only through the official Stripe checkout link in this README (PayPal only once the owner confirms it is live).

## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Warehouse Barcode Scanner uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: This page does not access your camera unless you tap Start camera, your browser supports BarcodeDetector,….
