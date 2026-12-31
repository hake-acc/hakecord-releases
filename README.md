# hakecord-releases

Public release distribution and update metadata for **Hakecord** (`com.hake.cord`), a Rust-powered native Android enhancement layer for Discord with a dedicated 11-section settings app.

The source repository (`hake-acc/hakecord`) is private. Every release here ships the signed APK(s) and checksums; the app is installed by sideloading.

## Download

- Latest release: <https://github.com/hake-acc/hakecord-releases/releases/latest>
- Update feed: [`update.json`](update.json)
- Package: `com.hake.cord` — Android 7.0+ (minSdk 24), targetSdk 34, engine ABIs `arm64-v8a` + `x86_64`

## Releases

Each tag (`vX.Y.Z`) carries:

- `Hakecord-X.Y.Z.apk` — signed standalone universal release APK (Rust engine + native settings app)
- `Hakecord-Discord-309.11-x86_64.apk` (2.0.0+) — Discord 309.11 Stable patched with the same Hakecord dex, engine library and manifest components (x86_64 only)
- `SHA256SUMS.txt` — SHA-256 checksums

## Install

**Standalone (all arm64 / x86_64 phones):**

1. Download `Hakecord-2.0.0.apk` from Releases.
2. Allow install from unknown sources and open the file.
3. Launch **Hakecord**: General, Appearance, Themes, Messages, Profiles, Media, Privacy, Plugins, Performance, Compatibility, About.

**Patched Discord proof build (x86_64 only):**

1. Uninstall official Discord (the patched APK uses the Hakecord signing key).
2. Install `Hakecord-Discord-309.11-x86_64.apk` and log in inside Discord normally.
3. A draggable Hakecord bubble appears on Discord activities; tap it to open the Hakecord settings.

## Notes for 2.0.0

- Hakecord 2.0 is **not** a WebView client: it is a Rust core (SQLite storage, preferences, plugins, themes, cache, events, perf counters, compatibility adapter) bridged over JNI to a native Kotlin UI with no AndroidX.
- Features: 11 settings sections, global search, dark/light/system themes, theme editor with live preview, 5 plugins with real effects (floating bubble, adaptive accent, compact density, event journal, performance pill), diagnostics, measured self-test.
- Hakecord never requests a Discord password and never reads or stores Discord authentication tokens.
- Discord's own React Native views are not re-skinned yet; Themes/Messages/Profiles/Media affect Hakecord's UI and previews and persist in SQLite. The Compatibility section reports this honestly.
- **No on-device/emulator run has been recorded yet.** Verification is build + 20 Rust tests + 8 JVM tests + `aapt`/`apksigner`/dex/zip inspection. See the release notes and the source `docs/` for details.
- The APK is signed with the project's release keystore so newer versions install over older ones (1.0.0 → 2.0.0 uses the same key).
- See `update.json` for the latest version, APK URL and release notes.
