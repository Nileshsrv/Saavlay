# Saavn Lyrics Overlay (Android)

A Kotlin companion app that brings your **Saavn Modern & Lyrics Sidekick** extension features to the installed **JioSaavn Android app** as a floating overlay.

## How it works
- `MediaListenerService` + `MediaSessionTracker` hook into Android's `MediaSessionManager` to read JioSaavn's currently playing song, album art, live playback timestamp, and transport controls (`play`, `pause`, `next`, `previous`, `seekTo`).
- `LyricsLib.kt` & `LrcLibClient.kt` port your exact `lib.js` & `background.js` logic: title/artist normalization, 3-step LRCLIB lookup, LRC timestamp parsing, and cover-art color extraction.
- `OverlayService.kt` draws a draggable, cover-art-tinted floating synced-lyrics card (and compact pill) on top of JioSaavn using `SYSTEM_ALERT_WINDOW`.

## Get the APK

### Option A: download it from GitHub Actions (no setup)
Every push to `main` builds a debug APK.
1. Open the repo's **Actions** tab → **Build Android Debug APK** → the latest green run.
2. Download the **SaavnLyricsOverlay-debug-apk** artifact (a zip) and unzip it to get `app-debug.apk`.
3. Copy it to your phone and open it (allow "Install unknown apps" for your file manager/browser when asked).

You can also start a build manually from the Actions tab with **Run workflow**.

### Option B: build it yourself
Requirements: **JDK 17** and the **Android SDK** (Platform 34). The easiest way to get both is to install **Android Studio** (Jellyfish or newer).

- **Android Studio:** File → Open → select this folder, let Gradle sync, then *Build → Build App Bundle(s) / APK(s) → Build APK(s)*.
- **Command line** (with `JAVA_HOME` pointing to JDK 17, and `ANDROID_HOME` set or a `local.properties` file containing `sdk.dir=...`):
  ```bash
  ./gradlew assembleDebug        # macOS / Linux
  gradlew.bat assembleDebug      # Windows
  ```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

### Updating
Debug builds are signed with the fixed key in `keystore/debug.keystore`, so a newer APK installs straight over the old one and keeps its permissions. (Versions before 1.1.1 were signed with a random key: uninstall those once before installing 1.1.1 or newer.) This key is public and for debug builds only; don't use it for a Play Store release.

## First-time setup on the phone
1. Open **Saavn Lyrics Overlay**.
2. Tap **1. Grant Notification Access** and enable **Saavn Media Session Listener**.
   - On Android 13+ a sideloaded app may show this switch as greyed out ("Restricted setting"). Tap **Open App Info**, open the **⋮** menu (top right), choose **Allow restricted settings**, then go back and repeat this step.
3. Tap **2. Allow Display Over Other Apps** and enable it for **Saavn Lyrics Overlay**.
4. Tap **Start Floating Lyrics Overlay**, open **JioSaavn**, and play a song.

Lyrics come from [LRCLIB](https://lrclib.net), so the phone needs an internet connection. Use the **−0.5s / +0.5s** buttons if the lyrics run ahead of or behind the song, and tap any line to seek to it.

### Floating window controls
- **⌄** shrinks the lyrics card into a compact pill (tap the pill to expand it again).
- **—** (on the card or the pill) minimizes everything into a small album-art bubble docked to the nearest side of the screen. Drag it up or down, or flick it to the other side; it snaps to the edge. Tap it to restore. The bubble dims while playback is paused.
- **✕** closes the overlay.
