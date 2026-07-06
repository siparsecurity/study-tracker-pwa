# Study Tracker PWA

A lightweight, installable daily study/discipline tracker — works fully offline, installs as a real app on Android/Chrome, and needs no backend, account, or server.

## Features

- **Custom categories & tasks** — add, rename, and delete your own categories and tasks entirely from the UI (no code editing needed).
- **Daily progress tracking** — check off tasks, watch your daily completion bar fill up.
- **History view** — see completion percentage for every past day.
- **Installable app** — add it to your home screen on mobile or install it as a desktop app in Chrome/Edge. No app store needed.
- **Fully offline-capable** — a service worker caches the app shell so it keeps working with no internet connection.
- **Daily motivational quote** — rotates a new discipline/consistency-themed quote every day, pulled fresh from a public quotes API when online, and falling back to a built-in offline list when there's no connection.
- **Backup & restore** — export all your data to a JSON file at any time, and restore it later or on another device.
- **Private by design** — all data lives only in your own browser's local storage. There's no server, no account system, and no way for anyone else to see your data.

## Getting started

This is a static site — no build step, no dependencies.

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/study-tracker-pwa.git
   cd study-tracker-pwa
   ```
2. Open `index.html` directly in a browser, **or** serve it locally for full PWA install support:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Deploying your own copy

Drag the folder (all 5 files: `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`) onto [Netlify Drop](https://app.netlify.com/drop), or connect this repo to Netlify/Vercel/GitHub Pages for automatic deploys. Any static host works, as long as it's served over HTTPS (required for installability).

## Customizing

- All categories and tasks are created by the user at runtime — there are no hardcoded defaults to edit.
- To change the quote themes, edit the `QUOTES` array and the `tags` parameter in `refreshQuotesIfNeeded()` inside `index.html`.
- To change the color palette, edit `COLOR_PALETTE` in `index.html`.

## License

MIT — feel free to fork, modify, and redistribute.
