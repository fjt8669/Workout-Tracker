# My Workout Tracker (iPhone installable web app)

## Publish it once
This folder must be hosted on an HTTPS website before iPhone can install it as a Home Screen app. A simple free option is GitHub Pages:
1. Sign in or create a free GitHub account.
2. Create a new public repository, e.g. `workout-tracker`.
3. Upload all files in this folder to the repository root (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png).
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. It will show an HTTPS address.

## Add it to iPhone Home Screen
1. Open the published HTTPS address in Safari on your iPhone.
2. Tap the Share button (square with upward arrow).
3. Scroll and tap **Add to Home Screen**.
4. Keep the name “Workout Log” and tap **Add**.
5. Open it from the new Home Screen icon.

## Storage and backup
- Workouts are stored in IndexedDB on that iPhone, in that browser's installed web app storage.
- Entries remain after closing the app and restarting the phone. They are not automatically synced to other devices.
- Use **Backup & restore → Export backup** regularly. Save the JSON file in iCloud Drive or Files.
- To restore, open the app and use **Import backup**.
- Clearing Safari website data, deleting the installed app, or device failure can remove local data. The backup is the protection against that.
- This app does not send workout data to a server and does not require an account.

This is a Progressive Web App (PWA), not an App Store app.
