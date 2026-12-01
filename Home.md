# A1 Swaara — Official Developer & Architecture Wiki

**A1 Swaara** is a sovereign, high-fidelity music streaming application for Android built with **Kotlin**, **Jetpack Compose Material 3**, **AndroidX Media3 ExoPlayer**, **Room SQLite**, **Firebase Firestore**, and **Supabase**.

* **Source Repository**: [VarshuDev/A1Swaara](https://github.com/VarshuDev/A1Swaara)
* **APK Distribution Hub**: [VarshuDev/A1Swaara_apk](https://github.com/VarshuDev/A1Swaara_apk)
* **Author**: [@VarshuDev](https://github.com/VarshuDev)
* **License**: GNU General Public License v3.0

---

## Key Capabilities

1. **High-Fidelity Audio Pipeline (`com.varshudev.a1swaara.player`)**
   * Media3 ExoPlayer pipeline supporting 32-bit float PCM output, direct OPUS/AAC stream selection, and lookahead pre-caching.
2. **Real-Time Live Jamming (`com.varshudev.a1swaara.cloud.SwaaraJamEngine`)**
   * Firestore-backed synchronized group listening sessions with guest/anonymous hosting, lockstep seek sync, democratic queue voting, and dedications.
3. **Synchronized Karaoke Lyrics (`com.varshudev.a1swaara.utils.SynchronizedLyrics`)**
   * Parses timestamped transcripts and LRC lyrics with synced auto-scroll.
4. **9:16 Social Story Canvas Studio (`com.varshudev.a1swaara.utils.SwaaraStoryExporter`)**
   * Hardware `Canvas` rendering to export 1080×1920 story cards.
5. **1-Click Playlist Importer & Podcasts**
   * Import playlists from Spotify, YouTube Music, or CSV exports, plus a dedicated spoken-audio podcast hub (`com.varshudev.a1swaara.ui.screens.podcast`).
6. **Dual-Track Sovereign OTA Updater (`com.varshudev.a1swaara.updater`)**
   * Play Store-style background delta updates alongside classic GitHub full-APK downloads, 100% self-hosted on GitHub and Firebase.

---

## Codebase Structure (`app/src/main/kotlin/com/varshudev/a1swaara/`)

| Package | Responsibility |
| :--- | :--- |
| `cloud/` | Cloud sync (`SwaaraAccountSyncEngine`), Live Jam (`SwaaraJamEngine`), Remote Config, Top Listener stats |
| `downloader/` | Background audio downloads and offline caching |
| `extractor/` | NewPipeExtractor stream negotiation and metadata parsing |
| `models/` | Data models (Song, Album, Artist, Playlist, Lyrics) |
| `player/` | Media3 playback service and audio pipeline |
| `preferences/` | Persistent DataStore settings (`DataPreferences`, etc.) |
| `repositories/` | Room SQLite DAOs, repositories, and offline storage |
| `service/` | Foreground playback service (`PlayerService`), `PrecacheService`, and notification channels |
| `ui/` | Jetpack Compose Material 3 screens and components |
| `updater/` | Dual-Track OTA update manager, `SwaaraDeltaPatcher`, `SwaaraPackageInstaller`, `SwaaraInstallStatusReceiver` |
| `utils/` | Lyrics parser, playlist importer, story exporter, HTTP transport helpers |
| `work/` | WorkManager workers (`DatabaseAutoBackupWorker`, `SwaaraPushWorker`, `SwaaraOtaWorker`) |
