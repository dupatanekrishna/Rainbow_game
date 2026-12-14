# Rainbow Splash

Rainbow Splash is a browser-based color-painting game. The original web game
remains at the repository root on `main`; the Android packaging work is kept on
the separate [`play-store-android` branch](https://github.com/dupatanekrishna/Rainbow_game/tree/play-store-android).

## Architecture

```text
Web browser
  index.html + CSS + JavaScript
      ├── paints the canvas and handles touch/mouse input
      ├── loads game-voice-data.js for prerecorded voice prompts
      └── loads dupatane-logo.png for the watermark

Android app (play-store-android branch)
  Capacitor Android shell
      └── local WebView loads packaged HTML/CSS/JavaScript and assets
            └── Android Gradle build packages the app as APK or AAB
```

### Web game (`main`)

- A static site: the browser loads `index.html`, which contains the layout,
  styles, game logic, canvas drawing, and pointer-based ball dragging.
- The JavaScript draws the painting and rainbow directly into the HTML canvas.
- `game-voice-data.js` contains the prerecorded status prompts; `index.html`
  plays them locally after the first interaction. `dupatane-logo.png` is the
  watermark.
- There is no game server or account system. A web host serves the static files;
  after they load, gameplay and audio work locally in the browser.
- The GitHub Pages workflow is configured in
  [`.github/workflows/pages.yml`](.github/workflows/pages.yml). GitHub Pages
  must be enabled and the deployment workflow must succeed before the site has
  a published URL.

### Android app (`play-store-android`)

- The game remains HTML, CSS, and JavaScript. Capacitor supplies the Android
  project and opens the bundled game in a local Android WebView.
- The app does not simply navigate to a remote copy of the website: the web
  files and voice clips are copied into the Android project and packaged with
  the app. This lets the game run offline.
- Android adds app-specific pieces such as the launcher icon, splash screen,
  application ID, and installable/releasable APK or Android App Bundle.
- Google Play distributes a **signed `.aab`**. A debug APK is for testing; an
  unsigned release bundle cannot be uploaded.
- The Android application ID is `com.dkalki.dupatane.rainbowsplash`.

The Play Store branch has its own README with Android build and publishing
instructions: [Play Store README](https://github.com/dupatanekrishna/Rainbow_game/blob/play-store-android/README.md).

## Keeping the two versions aligned

The web source of truth on `main` is the three root-level files
`index.html`, `game-voice-data.js`, and `dupatane-logo.png`. The Android branch
contains packaged copies under `www/`. When changing shared gameplay, carry the
same changes into those `www/` files on `play-store-android`, then sync and
rebuild the Android app. Web-only hosting changes do not publish an Android
update, and an Android release does not automatically publish the website.
