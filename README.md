# DAYMARK PWA starter

## What is included
- Calendar-first monthly habit tracker with circular completion markers
- Swipe between active habits and 50%-width searchable left drawer
- Add/edit habits; daily, weekdays and custom weekday schedules
- Per-habit photo background (stored locally; image limited to 3 MB)
- Day statuses: completed, incomplete, skipped/rest
- Daily time tracking with quick presets, custom minutes and a stopwatch
- Optional per-habit daily time target with progress indicator
- Monthly time invested, daily average and weekly time chart
- Existing records are retained when upgrading from the previous version
- Monthly completion count, streaks and weekly chart
- Archive, Deleted Habits, restore from archive/trash
- Permanent deletion confirmation
- JSON export/import backup
- PWA manifest and service worker for Home Screen/offline shell

## Time tracking
Tap a date to tick it; tap the time under it for presets, custom minutes, stopwatch or skip. They are independent: saving time does not tick the day.

## Habit actions
Open the drawer to Archive, Delete, Restore or Delete forever. Light/Dark follows the iPhone setting.

## Important limitations
This starter stores data in browser localStorage on the current device. It is not a hosted product and does not yet have Google Drive OAuth or automatic sync. Export JSON backups regularly and store them in Google Drive manually. Automatic Google Drive sync needs an HTTPS deployment, a Google Cloud project, OAuth client configuration, and Drive API integration. Do not put a Google client secret in browser code.

## Deploy without a Mac
1. Extract this ZIP on a computer or use a hosting provider's web upload workflow.
2. Publish the contents of this folder to an HTTPS static host (for example, a static-site hosting service).
3. Open the resulting HTTPS URL in Safari on your iPhone.
4. In Safari tap Share -> Add to Home Screen -> enable Open as Web App -> Add.
5. Test adding a habit, recording days, exporting a backup, and restoring it before relying on it.

Apple's instructions: https://support.apple.com/en-in/guide/iphone/iphea86e5236/27/ios/27

## Data safety
Do not clear Safari website data unless you have exported a backup. Photos are embedded in local app data and included in the JSON export, so backups may be large.
