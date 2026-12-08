# TechFix HTML Prototype

This directory is the visual and interaction reference for the original service marketplace journey. It is not the live frontend and does not define current API routes, permissions, prices, payment status, or production behavior.

## Files

- `index.html`, `login.html`, `register.html`: public entry and demo authentication.
- `customer/`: customer service-request journey.
- `engineer/`: engineer request and earnings journey.
- `admin/`: core operational dashboard.
- `guide.html`: prototype navigation and journey guide.
- `css/techfix.css`: shared visual system.
- `js/`: demo state, role switching, icons, and page interactions.

The prototype uses browser-local demo data. Uploads, payment gateway, and maps are simulations. Never use demo credentials or localStorage state as real authentication or persistence.

## Current parity boundary (2026-11-16)

The prototype has 46 HTML pages. Commerce, refunds, disputes, finance, and admin flows now run on shared interactive state (`js/commerce.js`, `js/extended*.js`) with role, ownership, and state checks on every action. See `docs/PRODUCT_REFERENCE.md` (behaviour and open decisions), `docs/GAPS_REPORT.md`, `docs/QA_REPORT.md` (what was and was not tested), and `docs/FILE_MAP.md`.

Still simulated and labeled in the UI: payment gateway, image upload, shipment tracking, chat, maps, timeouts, SMS. Financial figures are derived from entities and use illustrative rates. Nothing here proves backend behaviour.

## Rules for extending the prototype

1. Follow the project source-of-truth documents and `docs/PRODUCT_REFERENCE.md` before adding a screen.
2. Reuse the existing CSS tokens, shared navigation, and JavaScript conventions.
3. Keep simulated data clearly labeled; do not fake real payment, upload, geolocation, or authorization behavior.
4. Add loading, empty, error, and unauthorized states to new flows.
5. Update `docs/FILE_MAP.md` and `docs/QA_REPORT.md` when a screen or flow is completed.
