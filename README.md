# The Cutting Board

A mobile-first, installable web app foundation for The Cutting Board.

## Files
- `index.html` — app interface and starter functionality
- `manifest.json` — installable app metadata
- `service-worker.js` — basic offline caching

## Put it on GitHub Pages
1. Create a new GitHub repository named `the-cutting-board`.
2. Upload these three files to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the supplied website address on your Android phone.
7. In Chrome, use the browser menu and choose **Install app** or **Add to Home screen**.

## Important status
This is the first working foundation, not the finished full specification. It includes the welcome screen, category navigation, local recipe creation, basic recipe viewing, favorites, notes, a user-set timer, speech playback, wellness entries, BMI calculation, simple day planner, pantry, leftovers matching, shopping list, profile, and JSON backup/restore.

Some requested capabilities still need full implementation and testing: robust ingredient quantity scaling, automatic nutrition calculation from a food database, URL recipe extraction, bulk imports from permitted sources, duplicate/near-duplicate review and merge, calendar-based seven-day planning and automatic menu generation, allergy profiles and ingredient checks, multi-step voice commands, family profiles, photo editing, full shopping-list generation from meal plans, and native Android APK packaging.

## Offline notes
App data is stored in the browser's local storage on the device. Do not clear browser/app storage before making a backup. The first launch and remote food photos require internet; local recipe photos can be added. Voice recognition depends on Android/browser speech services and may require internet. GitHub Pages hosts the files but does not store users' private recipe data.
