# RAIDER // ARC Raiders Blueprint Tracker

A responsive, installable static website for tracking the 91 blueprint entries included in this checklist.

## Features
- Search, category filters, sorting, hide learned, and bulk mark/unmark.
- Progress auto-saves in the current browser with `localStorage`.
- Export/import progress as JSON to transfer between browsers/devices.
- Five theme presets and full color, background, card, spacing, layout, glow, and font customization.
- Installable PWA with a service worker and offline app shell.
- Item cards attempt to load matching ARC Raiders Wiki item artwork through MediaWiki's `Special:FilePath` endpoint. Weapon cards use the base weapon's tier-I image where appropriate. If a specific image is unavailable, the card tries the matching blueprint art and then the shared blueprint icon.

## Run locally
Open `index.html` in a modern browser. For PWA install/offline support, serve the folder over HTTPS or localhost (for example, GitHub Pages).

## Publish on GitHub Pages
1. Upload the contents of this folder to the repository's `main` branch.
2. In **Settings → Pages**, select **GitHub Actions** as the build/deployment source.
3. Wait for the Pages workflow to complete, then open the Pages URL shown by GitHub.

## Important notes
- Progress and appearance settings are saved separately in each browser/device. Use the JSON export/import controls to transfer them; this package does not include cloud account sync.
- Individual item art is loaded from the ARC Raiders Wiki and requires an internet connection. The game and wiki artwork are third-party copyrighted assets; this project does not claim ownership.
- The checklist's 91 names are retained from the supplied tracker dataset. The live game blueprint pool can change; compare against the current wiki list when updating the checklist.
