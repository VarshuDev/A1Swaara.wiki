# Dual-Track Sovereign OTA Update System

A1 Swaara uses a **Dual-Track OTA** architecture hosted entirely on GitHub ([`VarshuDev/A1Swaara_apk`](https://github.com/VarshuDev/A1Swaara_apk)) and Firebase Firestore—without requiring Google Play Store hosting.

---

## Discovery Tiers (`SwaaraUpdateManager`)

`SwaaraUpdateManager.checkForUpdates()` checks for newer versions (`versionCode` / semantic `version`) across four tiers:
1. **Tier 1**: Firebase Firestore (`app_config/update`)
2. **Tier 2**: Configured `SUPABASE_VERSION_URL` manifest
3. **Tier 3**: GitHub Raw [`version.json`](https://raw.githubusercontent.com/VarshuDev/A1Swaara_apk/main/version.json)
4. **Tier 4**: GitHub Releases API (`VarshuDev/A1Swaara_apk`)

---

## Track A: Background Delta Auto-Update (Play Store-Style)

1. **Autonomous Scheduling (`SwaaraOtaWorker`)**
   * Scheduled every 12 hours via AndroidX `WorkManager` (`MainApplication.kt`).
   * Controlled by `DataPreferences.autoUpdateEnabled` (default `true`) and `DataPreferences.otaWifiOnly` (default `true`, requiring `NetworkType.UNMETERED` and `requiresBatteryNotLow = true`).
2. **Binary Delta Patching (`SwaaraDeltaPatcher`)**
   * Checks `version.json` `patches[]` for an entry matching the installed `BuildConfig.VERSION_CODE`.
   * Downloads the compact `SWAARADIFF1` GZIP-compressed binary patch instead of the full APK.
   * Reads the installed APK at `context.applicationInfo.sourceDir`, reconstructs the target APK in `cacheDir/updates/`, and validates the output size and **SHA-256** checksum before staging.
   * Automatically falls back to the full APK if delta reconstruction or checksum verification fails.
3. **Silent Self-Installation (`SwaaraPackageInstaller` & `SwaaraInstallStatusReceiver`)**
   * Streams the verified APK into an Android `PackageInstaller.Session`.
   * **Android 12+ (API 31+)**: Sets `USER_ACTION_NOT_REQUIRED` (with `REQUEST_INSTALL_PACKAGES` and `UPDATE_PACKAGES_WITHOUT_USER_ACTION` in `AndroidManifest.xml`) so updates apply silently once the user grants *Install unknown apps*.
   * **Android 6–11 (API 23–30)** or ungranted permission: Handles `STATUS_PENDING_USER_ACTION` by posting a 1-tap notification to finish installation immediately.

---

## Track B: Classic Direct GitHub Full APK

* Preserved inside `SwaaraForceUpdateDialog` and `SwaaraUpdateManager.downloadAndInstallUpdate()`.
* Lets users manually download the full `.apk` with live progress tracking, choose between **Fast Delta Update** and **Download Full APK**, or fall back to GitHub Releases in the browser.

---

## User Controls (`Settings → About`)

Users can configure OTA behavior directly in `About.kt`:
* **Background Auto-Updates (Delta)** — Enable/disable `SwaaraOtaWorker`
* **Auto-Update on Wi-Fi Only** — Restrict background downloads to unmetered networks
* **Silent Install Permission** — Opens `Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES` to allow silent Android 12+ installs