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

