# Rainbow Splash

Rainbow Splash is a playful color-painting game by Dupatane. Its web app lives in
`www/`; Capacitor packages the same game as an Android app. The GitHub Pages
workflow also publishes `www/`.

## Android

The Android package ID is `com.dkalki.dupatane.rainbowsplash`. Treat it as
permanent once the app is published.

Requirements: Node.js 24+, JDK 21, and Android SDK 37.

```sh
npm ci
npm run android:sync
npm run android:debug
```

To open the project in Android Studio, run `npm run android:open`. For a Play
Store release, use Android Studio's **Build > Generate Signed Bundle / APK**
wizard to create a signed Android App Bundle (`.aab`) with an upload key. Keep
the upload key and its passwords private and out of Git. The
`npm run android:bundle:unsigned` command is useful for local builds, but its
unsigned bundle cannot be uploaded to Google Play.

Increase `versionCode` in `android/app/build.gradle` for each Play Store update.
