# Skyzer: Android and iOS app

This folder is Skyzer packaged as a real app (Capacitor). The app itself is `www/index.html`.
GitHub builds the installable files for you in the cloud; you don't need Android Studio, Xcode or a Mac for the Android file.

## Android (APK)
1. Make a free account at github.com and create a new repository (private is fine).
2. Upload everything in this folder to it, including the hidden `.github` folder.
3. Open the repository's **Actions** tab, choose **Build Android APK**, press **Run workflow**.
4. After 5 to 10 minutes open the finished run, download **Skyzer-android-apk** from Artifacts, and unzip it. Inside is `app-debug.apk`.
5. Copy it to your phone and tap it. Android will ask you to allow installing from that source once.

## iOS
1. In the same repository run **Build iOS app (unsigned IPA)** and download **Skyzer-ios-unsigned-ipa**. Inside is `Skyzer-unsigned.ipa`.
2. Apple only runs signed apps, so it must be signed with your Apple ID before it will open:
   - Free: use Sideloadly or AltStore on a computer. It signs with your Apple ID, and the app stops opening after 7 days until you re-sign it.
   - Paid ($99 a year Apple Developer Program): needed for TestFlight or the App Store.

## Building on your own computer instead
```
npm install
npx cap add android      # and/or: npx cap add ios   (iOS needs a Mac with Xcode)
npx capacitor-assets generate
npx cap sync
npx cap open android     # opens Android Studio; or: npx cap open ios
```

## Updating the app
Replace `www/index.html` with the newest Skyzer file (renamed `index.html`), upload it, and run the workflows again.

## Notes
- Draws are stored on the phone. A fresh install starts empty; use Backup .json and Restore .json to move your data.
- Backups open the phone's share sheet (save to Files, WhatsApp, email).
- Network requests go through the phone's own networking, so the browser's cross-site blocking does not apply.
- The Android build is a debug build (fine for your own phone). Google Play needs a signed release build, which this project doesn't set up.
