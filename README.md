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
        gameUI["Game UI: painting easel, spelling game, HUD"]
        input["Pointer input: drag, drop, reset"]
        controller["Game controller: validate drops, update color state"]
        animation["Animation loop"]
        renderer["Canvas renderer"]
        status["HUD status text"]
        spelling["Spelling game: hear a word and trace its letters"]
        speech["Browser speech names the picked-up color and reads spelling words"]
        picture["Picture clue for the word"]
        tracing["Finger tracing over faint letters"]
        spellingData["spelling-words.js<br/>1,000 local word/picture pairs"]
        voiceMap["game-voice-data.js<br/>embedded prompt clips"]
        audio["HTML audio player"]
        logo["dupatane-logo.png<br/>watermark"]

        gameUI --> input --> controller
        controller --> animation --> renderer
        renderer --> gameUI
        input --> speech
        controller --> status --> voiceMap --> audio
        gameUI --> spelling --> speech
        spelling --> picture
        spelling --> tracing
        spelling --> spellingData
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
    game --> rainbowBall["🌈 Throw the rainbow ball to print the finale"]
    game --> spelling["🔊 Hears and spells one word"]
    game --> picture["🖼️ Picture clue"]
    spelling --> tracing["✍️ Trace the faint letters"]
    game --> voice["🔊 Speaks game prompts"]
```

### Web vs. Android: technical delivery

```mermaid
flowchart LR
    subgraph web["🌐 Web game · main"]
        direction TB
        source["📁 Root game files"]
        repo["🐙 GitHub repository"]
        pages["⚙️ Pages workflow<br/>(when enabled)"]
        host["☁️ HTTPS static host"]
        browser["🧭 Player's browser"]
        source --> repo --> pages --> host --> browser
    end

    subgraph android["📱 Android app · play-store-android"]
        direction TB
        assets["📁 www/ game-file copies"]
        sync["🔌 Capacitor sync"]
        project["🛠️ Native Android project"]
        signed["🔐 Signed release AAB"]
        store["🏪 Google Play"]
        device["📲 Installed app"]
        webview["🪟 Capacitor Activity + local WebView"]
        assets --> sync --> project --> signed --> store --> device --> webview
    end

    browser --> runtime
    webview --> runtime
    runtime["🎮 Same core game code<br/>HTML · CSS · JavaScript"]
    runtime --> canvas["🎨 Canvas painting"]
    runtime --> audio["🔊 Local voice prompts"]
```

The web path needs a hosting service to deliver files to a browser. The Android
path builds those files into an app bundle, which Google Play distributes; the
installed app loads its bundled files locally. Both paths then run the same
game code for drawing and voice playback.

Both delivery paths run the same game logic. The browser receives static files
from a web host. The Android build packages local copies of those files into
the app; after installation, its WebView loads them from the device instead of
requesting the game from a remote website. In both versions, player input
updates the controller, which updates the canvas animation and HUD; HUD messages
select prerecorded audio clips for playback.

### Web game (`main`)

- A static site: the browser loads `index.html`, which contains the layout,
  styles, painting game, spelling game, and pointer-based ball dragging.
- The JavaScript draws the painting and rainbow directly into the HTML canvas.
- Picking up a paint ball speaks its color; dropping it on the canvas starts
  the matching recorded painting prompt with the arch animation. The ball tray
  includes a rainbow-striped ball from the start. Dropping it on the canvas
  sweeps in the seven rainbow arches like the color balls, then fills them into
  solid stripes. The ball itself is not drawn on the canvas.
- The spelling game shows a picture clue, then reads one child-friendly word
  aloud using a slower British English setting. It opens full-screen with a
  large tracing area, where children trace over the faint letter guide with a
  finger or mouse, then move to the next word. Open it from the bottom-right
  button. Speech uses the browser's speech support, and the 1,000 local
  word-and-emoji pairs are in `spelling-words.js`. It includes all
  471 unique words from the
  requested phonics and topic lists, plus 529 age-appropriate words to reach
  1,000. Each round first shuffles through all 471 requested words, then moves
  to the 529 additional words; neither phase repeats words. No external
  dictionary service is needed. See
  [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for data attributions and
  licenses.
- `game-voice-data.js` contains the prerecorded status prompts; `index.html`
  plays them locally after the first interaction. `dupatane-logo.png` is the
  watermark.
- There is no game server or account system. A web host serves the static files;
  after they load, gameplay and audio work locally in the browser.
- The GitHub Pages workflow is configured in
  [`.github/workflows/pages.yml`](.github/workflows/pages.yml); it enables
  Pages and deploys from **GitHub Actions**. If repository policy blocks
  automatic setup, enable GitHub Actions under **Settings → Pages**.
- The planned web address is
  [https://rainbow-game.dupatane.dkalki.com](https://rainbow-game.dupatane.dkalki.com).
  In GoDaddy DNS, add a CNAME record with name `rainbow-game.dupatane` and
  target `dupatanekrishna.github.io`. Do not change the root `dkalki.com`
  record.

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
