# Daily Planner (Android)

A daily planner: one-off and recurring tasks, priorities, a calendar date picker, mark done, extend time,
skip to the next day, overdue carry-over, history and streaks, plus backup and restore.

The whole UI is `app/src/main/assets/index.html`, running in a WebView.
Data stays on the phone (WebView localStorage), and the app needs no internet permission.

## Get the APK
Every push to `main` builds the app on GitHub Actions and publishes it under **Releases**.
Open the latest release on your phone, download `DailyPlanner-N.apk` and install it.
Installing a newer build over an older one keeps your tasks.

## Back up your data
History → Backup & data → Copy backup. Uninstalling the app deletes its data, so copy a backup first.
