# RAIDER // ARC Raiders Blueprint Tracker

A static, responsive 91-entry ARC Raiders blueprint checklist with a full appearance editor.

## Features
- Search, category filters, sorting, hide learned
- Individual checkboxes and bulk mark/unmark
- Automatic browser-local blueprint progress saving
- JSON export/import for progress backups and device transfers
- Five appearance presets: Wasteland, Speranza, Neon Raider, Stealth Ops, Bright UI
- Custom colors for page, panels, borders, accents, and text
- Custom background image by URL or local upload (up to 1.8 MB)
- Adjustable corners, columns, card density, glow, backdrop, and font
- Theme export/import and automatic local theme saving
- ARC Raiders promotional artwork backdrop and ARC Raiders Database blueprint icon
- PWA manifest, installable app shell, and offline caching for core files
- Responsive layout for desktop, tablet, and phone
- No build step, backend, account, or API key required

## Publish with GitHub Pages
1. Upload the contents of this folder to the root of the repository's `main` branch.
2. Open repository Settings → Pages.
3. Choose **GitHub Actions** as the source (the included workflow deploys the site).
4. Wait for the Pages deployment workflow to finish successfully.

## Phone install
Open the published Pages URL in Safari or Chrome/Edge. On iPhone use Share → Add to Home Screen. On Android use the browser menu → Install app / Add to Home screen.

## Progress and theme storage
Progress and appearance are saved in localStorage in the current browser/device. They do not automatically sync between devices. Use Export progress / Import progress and Export theme / Import theme to transfer them.

## Artwork note
The page backdrop uses ARC Raiders store artwork. Blueprint cards use the ARC Raiders Database's generic Blueprint icon; they are not individual weapon/item portraits. The game artwork and blueprint thumbnail are loaded from their source hosts, so those visuals require an internet connection. The checklist itself remains usable offline after the app shell is cached.

## Credits and disclaimer
Unofficial fan-made tracker. ARC Raiders and related marks/artwork belong to Embark Studios / their respective rights holders. Not affiliated with or endorsed by Embark Studios. Blueprint names are a community reference list and should be checked against the current in-game pool.

References:
- https://store.steampowered.com/app/1808500/ARC_Raiders/
- https://ardb.tools/items/blueprint
- https://arcraiders.wiki/wiki/Blueprints
