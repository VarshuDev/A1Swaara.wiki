# Building & Releasing A1 Swaara

## Prerequisites
* **JDK 17** (configured via `libs.versions.jvm`)
* **Android SDK**: `compileSdk = 37`, `targetSdk = 36`, `minSdk = 23`
* **Python 3** (for generating binary delta patches)

## Flavors & Signing

In `app/build.gradle.kts`, `A1 Swaara` defines two `httpTransport` flavors:
* `http3` *(default)* — Includes `kathttp3` native libraries (`arm64-v8a`, `armeabi-v7a`)
* `http2Only` — Excludes `libkathttp3.so`

> **Important:** Every release APK must be signed with the exact same signing certificate as previously installed versions, or Android `PackageInstaller` upgrades and delta patching will fail signature verification.

## Common Build Commands

```bash
# Clone & configure local SDK path
git clone https://github.com/VarshuDev/A1Swaara.git
cd A1Swaara
cp local.properties.example local.properties

# Setup & build debug
make build
./gradlew :app:assembleHttp3Debug

# Build release
./gradlew :app:assembleHttp3Release
```

## Generating a Delta Patch for `A1Swaara_apk`

Use `tools/patcher/create_delta_patch.py` to compute a `SWAARADIFF1` binary patch between two APKs and update `version.json`:

```bash
python tools/patcher/create_delta_patch.py \
  --old ../A1Swaara_apk/A1_Swaara_v1.0.6.apk \
  --new ../A1Swaara_apk/A1_Swaara_v1.0.7.apk \
  --output ../A1Swaara_apk/patches/patch_v7_to_v8.patch \
  --update-version-json ../A1Swaara_apk/version.json \
  --from-code 7 \
  --from-ver 1.0.6 \
  --patch-url https://github.com/VarshuDev/A1Swaara_apk/raw/main/patches/patch_v7_to_v8.patch
```

The script writes the compressed patch, calculates `patchSha256` and `patchSizeBytes`, and updates the `patches` array inside `version.json`.