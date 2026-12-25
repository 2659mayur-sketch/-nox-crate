# NOX CRATE — Personal DJ Library

A free, static, private-by-default DJ library starter. No account, backend, paid API or monthly subscription is required.

## What works in this version
- Add, edit, search and delete track entries.
- Store artist, genre, BPM, key, URL and notes.
- Create crates and assign tracks to them.
- Keep a personal DJ watchlist with profile links.
- Save DJ mix links and paste tracklists/timestamps into notes.
- Open external track-identification and DJ-tracklist services.
- Export/import a JSON backup.
- Install as a basic PWA on supported browsers.

## Important limitations
- This version does **not** automatically fingerprint audio, scrape Instagram, scan YouTube/SoundCloud mixes, or automatically follow DJs. Those features need third-party APIs, platform permissions, or a backend and cannot honestly be promised as unlimited and free.
- The library is stored in the browser's local storage on the device/browser where you use it. Clearing site data can erase it. Export backups regularly.
- Do not store copyrighted audio files here. Save metadata and links to music you are authorized to access.

## Deploy free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new repository, e.g. `nox-crate`.
3. Upload all files from this folder to the repository root (not the zip itself).
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main`, folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish the site. Open the URL shown on the Pages settings screen.

GitHub Pages is suitable because this app is static. Availability and account restrictions are controlled by GitHub and can change.

## Use on iPhone/iPad
1. Open your published URL in Safari.
2. Tap Share → Add to Home Screen.
3. Open NOX CRATE from the Home Screen.
4. Use Export backup regularly and keep the JSON file somewhere safe.

## Run locally
Open `index.html` in a modern browser. For full PWA/offline support, serve the folder using a local static server or deploy it over HTTPS.

## Privacy
No analytics or remote database are included. Google Fonts is loaded from Google Fonts; if you want no third-party font request, remove the `@import` line at the top of `styles.css` and the app will use system fonts. Your library data is stored only in the browser's local storage.
