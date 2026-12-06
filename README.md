# RISE: Rise Every Day. Become Better.
Offline-first personal growth app (study, fitness, coffee reduction, habits, focus timer, analytics). Plain HTML/CSS/JS in `www/`, wrapped for Android with Capacitor. Data stays on the device; back up from Settings.

App ID: com.rise.personalgrowth

## Get the APK from your phone (free)
1. Create a GitHub repo and upload the CONTENTS of this folder to the root (including the hidden `.github` folder; if the phone hides it, use Chrome "Desktop site").
2. Open the **Actions** tab, run **Build RISE Android APK** if it didn't start.
3. When it succeeds, download the **RISE-debug-APK** artifact, unzip it, and install `app-debug.apk` (allow installs from your browser/files app).

Debug build for personal use, not a Play Store release.

## Reminders
On Android, course and habit reminders (set a time on a course or habit) are scheduled as weekly system notifications, so they fire with the app closed and after reboot. Allow notifications when asked. Focus-timer end alerts work the same way. In a browser they only fire while the app is open.

## Local
`npm install`, `npx cap add android`, `npm run android:assets`, `npm run android:sync`, `npm run android:open` (Node 22+, Android Studio, JDK 21).
Web only: `npm run serve`.
