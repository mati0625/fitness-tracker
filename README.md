# Fitness Workout Tracker — Version 2.0

## Publish / update with GitHub Pages
1. Create or open your GitHub repository.
2. Upload and replace the app files at the repository root.
3. Commit to the branch configured for GitHub Pages.
4. Open the HTTPS site in Safari on iPhone, then Share → Add to Home Screen.

## Version 2.0 features
- Enhanced training dashboard with weekly volume, training target, streak and recent workout.
- Workout duration timer and configurable rest timer.
- Strength progression, estimated 1RM, PRs and recent workout history.
- Custom exercises assigned to Push/Pull/Legs days.
- Four-day default schedule, with five- and six-day options.
- Versioned JSON export/import with merge behavior that preserves existing records; CSV export.

## Data preservation
Workout data remains in the existing IndexedDB database `pf-workout-data`, store `records`, key `main`. Version 2.0 intentionally retains the same database name, version and record key. Existing `sessions` and `body` arrays are retained and new fields (`customExercises`, `settings`) are added without resetting prior records. App updates replace cached app files only; they do not clear IndexedDB.

**Before updating:** export a JSON backup from the current app. After uploading the new files, reopen the installed app while online and confirm Version 2.0 loads. Keep the backup in a separate location. iOS can evict website data, so an export is still important.

The app stores data locally on this device; it does not sync automatically between devices.
