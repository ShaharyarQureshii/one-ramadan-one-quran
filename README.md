# One Ramadan One Quran: app package

## A. Installable web app (PWA)
1. Upload everything inside `www/` to any HTTPS host (Netlify Drop, GitHub Pages, Cloudflare Pages).
2. Open the link on the phone: Android Chrome > menu > "Install app"; iPhone Safari > Share > "Add to Home Screen".
3. Works offline after the first visit. Reminders show while the app is open or recently active.

## B. Android app with reminders when closed (Capacitor)
Needs Node.js and Android Studio.
    npm install
    npx cap add android
    npx cap sync
    npx cap open android      (Build > Build APK, or run on a phone)
The app schedules a daily reminder at the chosen time, plus the "remind me later today" reminder, using Android local notifications.
For iPhone, run `npm i @capacitor/ios && npx cap add ios` on a Mac with Xcode.
