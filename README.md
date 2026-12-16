# MACT Desk

Offline Rajasthan MACT and employee compensation calculator. `index.html` is the single-file version; Android embeds the same file. See `android/README.md` for Android build steps. After editing the HTML, copy it to `android/app/src/main/assets/index.html`.

This is an illustrative settlement calculator, not validated legal advice. Historical wage coverage and statutory injury descriptions are incomplete. Verify rates, legal provisions, dates, calculations and evidence against authoritative sources before use. No result should be filed or relied upon without independent review.

Cases are stored locally in browser or WebView storage. Use Export backup to retain a copy; it contains sensitive case data and must be kept private. Clearing data or uninstalling deletes local cases. Import merges backups by ID. Backup download and restore depend on browser / WebView capabilities.

Android GitHub Actions builds a **debug-signed** APK artifact, not a production release. For distribution or updates, build a release signed with your own long-term signing key. Test all functionality on actual devices before deploying. An iOS local HTML file cannot register an offline service worker; Home Screen installation and offline availability depend on iOS/browser deployment and should not be assumed for a hosted page.
