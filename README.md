# My Workout Tracker — iPhone PWA

## Publish with GitHub Pages
1. Create a GitHub account at https://github.com if needed.
2. Create a new **public** repository named `planet-fitness-tracker` (do not add a README, license, or .gitignore).
3. On the repository page choose **Add file → Upload files**.
4. Upload every file in this project folder, keeping them at the repository root (not inside another nested folder).
5. Commit the files to the `main` branch.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
8. Wait for GitHub Pages to publish. Your address will be `https://YOUR-USERNAME.github.io/planet-fitness-tracker/`.

## Install on iPhone
1. Open that HTTPS address in Safari (not an in-app browser).
2. Tap Share → Add to Home Screen.
3. Turn on **Open as Web App** if the option appears, then tap Add.
4. Open the new Home Screen icon.

## Data safety / updates
- Workout records and body measurements live in IndexedDB in the installed website's browser storage. App code updates do not overwrite this database.
- Keep a JSON backup using the Data backup panel. Store it somewhere separate from the phone.
- To update the app, upload replacement app files to the same GitHub repository and commit them. The service worker cache version should be incremented in `sw.js` (for example `pf-tracker-shell-v2`) whenever app files change. The new shell will replace the old cached shell while IndexedDB workout data remains.
- Avoid clearing Safari website data or deleting the installed app unless you have exported a backup. iOS may evict website storage in some circumstances.
- GitHub Pages is public hosting: the app source and workout template code are public. Your workout data is not uploaded to GitHub; it stays in local browser storage.

## Included
- Four-day default PPL schedule plus optional Push B, Pull B and Legs B.
- Per-set weight/reps logging and completion.
- History-based suggested weight; increase by configured increment only when all prescribed sets reach the top of the rep range.
- Estimated 1RM chart, records, calendar, body measurements.
- JSON backup/restore and CSV export.
- Offline app-shell caching.
