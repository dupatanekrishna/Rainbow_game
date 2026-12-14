# Rainbow Splash

Rainbow Splash is a browser-based color-painting game. The original web game
remains at the repository root on `main`; the Android packaging work is kept on
the separate [`play-store-android` branch](https://github.com/dupatanekrishna/Rainbow_game/tree/play-store-android).

## Architecture

```mermaid
flowchart LR
    player([Player])

    subgraph web["Web delivery"]
        webHost["Web host serves root files"]
        browser["Web browser"]
        webHost -->|"index.html, JS, logo"| browser
    end

    subgraph android["Android delivery · play-store-android"]
        webAssets["www/ game files"]
        capacitor["Capacitor Android project"]
        gradle["Gradle release build"]
        bundle["Signed Android App Bundle"]
        play["Google Play"]
        device["Installed Android app"]
        webAssets --> capacitor --> gradle --> bundle --> play --> device
    end

    browser --> gameUI
    device --> activity["Capacitor Activity + local WebView"]
    activity --> gameUI

    subgraph game["Shared game runtime · HTML, CSS, JavaScript"]
        gameUI["Game UI: easel, color balls, canvas, HUD"]
        input["Pointer input: drag, drop, reset"]
        controller["Game controller: validate drops, update color state"]
        animation["Animation loop"]
        renderer["Canvas renderer"]
        status["HUD status text"]
        voiceMap["game-voice-data.js<br/>embedded prompt clips"]
        audio["HTML audio player"]
        logo["dupatane-logo.png<br/>watermark"]

        gameUI --> input --> controller
        controller --> animation --> renderer
        renderer --> gameUI
        controller --> status --> voiceMap --> audio
        logo --> gameUI
    end

    player --> gameUI
    audio --> player
```

### High-level player journey

```mermaid
flowchart LR
    player["🧑‍🎨 Player"] --> channel{"📲 Choose how to play"}
    channel --> browser["🌐 Web browser"]
    channel --> android["📱 Android app"]
    browser --> game["🌈 Rainbow Splash"]
    android --> game
    game --> painting["🎨 Paints a rainbow"]
    game --> voice["🔊 Speaks game prompts"]
```

Both delivery paths run the same game logic. The browser receives static files
from a web host. The Android build packages local copies of those files into
the app; after installation, its WebView loads them from the device instead of
requesting the game from a remote website. In both versions, player input
updates the controller, which updates the canvas animation and HUD; HUD messages
select prerecorded audio clips for playback.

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
