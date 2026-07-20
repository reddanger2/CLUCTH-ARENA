# Clutch Arena — Admin (Expo / React Native)

This is a React Native (Expo) port of the web admin panel: login (main
admin + up to 10 sub-admins), dashboard, banners & welcome-notice editor,
matches (per-category CRUD, winner payout, refund, per-match ban, manual
results, logo picker), results publishing, leaderboard, users (balance
edit, charge, block), deposit transaction codes, withdrawals, broadcast
notifications, and sub-admin management with security alerts.

State lives in memory for the current session (same as the original —
mock/seed data resets on reload), except the admin login session and the
admin/sub-admin account roster, which persist on-device via
`@react-native-async-storage/async-storage`.

## Project layout
```
App.js                    entry point
app/AdminApp.js           root component: auth + state + drawer nav
app/theme/colors.js        color palette + constants
app/data/seed.js           mock/seed data (matches original web app)
app/components/ui.js       shared UI primitives (Field, Btn, Modal, Card, ...)
app/screens/*.js           one file per admin tab
assets/                    icon.png, adaptive-icon.png, splash.png, favicon.png
```

## 1. Install dependencies (on your machine — needs internet)
```bash
npm install
```

## 2. Run it in development
```bash
npx expo start
```
Scan the QR code with the **Expo Go** app (Android/iOS), or press `a` to
launch an Android emulator.

## 3. Build an installable APK
This project ships with an `eas.json` "preview" profile that produces a
standalone `.apk` (rather than the Play Store `.aab` format).

```bash
npm install -g eas-cli
eas login                       # create a free Expo account if needed
eas build:configure             # links this project to your Expo account,
                                 # replaces the placeholder projectId in app.json
eas build --platform android --profile preview
```
EAS builds in the cloud; when it finishes it gives you a link to download
the `.apk` directly to your phone or PC — no Android Studio required.

### Fully local build (no EAS account)
If you'd rather build locally with Android Studio's SDK/Gradle installed:
```bash
npx expo prebuild -p android
cd android
./gradlew assembleRelease
# APK will be at android/app/build/outputs/apk/release/app-release.apk
```

## Notes / things simplified for the RN port
- The web version's CSS gradients are approximated with solid colors
  (`purpleSolid`, `limeSolid`, etc. in `app/theme/colors.js`) since RN
  needs an extra library (`expo-linear-gradient`) for true gradients —
  add it if you want the exact gradient look back.
- The web `<select>`/searchable dropdown became a bottom-sheet picker.
- Image uploads for banner/match logos accept a pasted image URL instead
  of a native file picker; wire up `expo-image-picker` if you want device
  photo library access.
- The drawer/sidebar navigation is a custom slide-out `View`, not
  `@react-navigation/drawer`, to keep dependencies minimal — swap it in
  if you want native drawer gestures.
