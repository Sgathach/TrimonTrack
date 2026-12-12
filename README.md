# Trim on Track — GitHub Pages / PWA package

## Publish with GitHub Pages
1. Upload **all files and folders** in this package to the root of your GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
4. Wait for the Pages deployment to finish. Open the published HTTPS address.

Keep `index.html`, `manifest.webmanifest`, `service-worker.js`, and the `icons` folder together at the repository root. The relative paths are intentional, so this also works when the repository is published as a project site (username.github.io/repository/).

## Install on a phone
- **Android / Chrome:** Open the published site, then use the browser's Install app / Add to Home screen option. On supported browsers, an Install Trim on Track button also appears in Settings.
- **iPhone / iPad:** Open the published site in Safari → Share → Add to Home Screen → Add. iOS does not expose the same install prompt button as Android.

This creates an installable Progressive Web App (PWA), not an App Store / Play Store native app.

## Important data and offline notes
- Horse records and photos are saved in the browser's **IndexedDB** on that device/browser. The first launch after this update automatically migrates existing records and photos from the old `localStorage` store. Keep the old version data intact until the new app has opened successfully and you have checked your records.
- You can continue adding photos from your Android phone using the existing photo controls. IndexedDB is designed for larger structured data and photos, so it avoids the small localStorage quota, although browser/device storage is still finite. Use Settings → Download JSON Backup regularly.
- Data remains local to that browser/device; it does **not** automatically sync to another phone or computer. Clearing browser/app site data can erase it, so keep backups somewhere safe.
- The service worker caches the app shell and makes a best effort to cache Tailwind and Google Fonts after they load online. First visit requires internet; offline presentation may be incomplete if those third-party resources have not been cached. The current app has no cloud sync or shared account storage.

## Mobile checks performed
- Responsive viewport metadata and existing Tailwind responsive layouts retained.
- Added safe-area spacing for bottom navigation and phone cut-outs.
- Added constrained scrolling for dialogs on short screens.
- Added installable PWA metadata, app icons, install prompt handling, and service-worker caching.
- Added per-trim timing: each trim after Trim 1 is compared with the due date calculated from the previous trim plus the horse's current trim-cycle setting.
- Migrated persistent records and photo data from localStorage to IndexedDB, with automatic one-time migration of existing data.
- JavaScript syntax and HTML ID uniqueness checked. This is a static/code check, not a hands-on test on every iOS/Android device.
