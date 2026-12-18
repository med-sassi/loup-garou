# WOLF – Offline Loup-Garou (V1.0)
Installable PWA for a human moderator. Vanilla HTML/CSS/JS, IndexedDB, service worker. No backend, no accounts.

## Structure
- `index.html`, `manifest.webmanifest`, `sw.js`, `logo.svg`, `icons/`
- `js/roles.js` role database · `js/engine.js` pure game logic · `js/db.js` IndexedDB · `js/i18n.js` EN/FR/AR · `js/app.js` UI
- `tests/engine.test.js` (logic) · `tests/smoke.mjs` (UI, needs `npm i jsdom fake-indexeddb`)

## Run locally
`python3 -m http.server 8080` then open http://localhost:8080 (service workers need http(s)). Tests: `npm test`.

## Deploy on GitHub Pages
1. Create a GitHub repository (e.g. `wolf`) and upload the contents of this folder to the repo root (not the folder itself).
2. Repo → Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
3. Wait ~1 minute, open `https://<user>.github.io/wolf/`.
4. Install: Android Chrome → menu → "Install app"; iOS Safari → Share → "Add to Home Screen". Open it once online so assets cache; then it works offline.
5. After updating files, bump `V` in `sw.js` (e.g. `wolf-v1.0.1`) so devices refresh the cache.
