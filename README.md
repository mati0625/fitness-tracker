# Fitness Workout Tracker — Version 2.1

A mobile-first, installable PWA for Push/Pull/Legs training.

## Version 2.1
- Home dashboard focused on weekly consistency, a visual weekly goal ring, scheduled-day calendar, and workout streak.
- Workout tab focused on the selected day's exercises, set logging, and previous-session comparisons.
- Progressive-overload recommendations: when every prescribed set reaches the top of its rep range, the next session recommends the exercise's configured weight increment. Otherwise it recommends maintaining the prior load while building reps.
- Analytics includes estimated 1RM trends, weekly training volume, personal records, workout history, calendar, and body measurements.
- Settings contains schedule options, exercise customization, weight increments, and all backup/restore tools.
- Workout and rest timers removed.

## Important data compatibility
This release intentionally retains the IndexedDB database name `pf-workout-data`, database version `1`, object store `records`, and record key `main`. It reads the existing Version 2.0 data structure and adds settings defaults without deleting workout sessions, body measurements, or custom exercises. The service-worker cache is bumped to `pf-tracker-shell-v3` so clients fetch the new app shell.

Before publishing, export a JSON backup from Settings. Keep the same GitHub Pages repository and URL. Upload/replace the files in this folder at the repository's existing publishing location. Do not delete browser website data or create a new site URL if you want the existing locally stored workouts to remain available.

## Install on iPhone
Open the published GitHub Pages URL in Safari → Share → Add to Home Screen → Add. Enable “Open as Web App” if offered.

## Data
Workout records are stored locally in the browser on this device. Export JSON backups regularly, especially before clearing Safari data or changing devices.
