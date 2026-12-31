# hakecord-releases

Public release distribution and update metadata for **Hakecord** (`com.hake.cord`), a Rust-powered native Android enhancement layer for Discord with a dedicated 11-section settings app.

The source repository (`hake-acc/hakecord`) is private. Every release here ships the signed APK(s) and checksums; the app is installed by sideloading.

## Download

- Latest release: <https://github.com/hake-acc/hakecord-releases/releases/latest>
- Update feed: [`update.json`](update.json)
- Package: `com.hake.cord` - Android 7.0+ (minSdk 24), targetSdk 34, engine ABIs `arm64-v8a` + `x86_64`

## Releases

Each tag (`vX.Y.Z`) carries:

- `Hakecord-X.Y.Z.apk` - signed standalone universal release APK (Rust engine + native settings app)
- `Hakecord-Discord-309.11-x86_64.apk` (2.0.0+) - Discord 309.11 Stable patched with the same Hakecord dex, engine library and manifest components (x86_64 only)
- `SHA256SUMS.txt` - SHA-256 checksums

## Install

**Standalone (all arm64 / x86_64 phones):**

1. Download `Hakecord-2.0.1.apk` from Releases.
2. Allow install from unknown sources and open the file. It installs over 2.0.0 (same signing key).
3. Launch **Hakecord**: General, Appearance, Themes, Messages, Profiles, Media, Privacy, Plugins, Performance, Compatibility, About.

**Patched Discord proof build (x86_64 only):**

1. Uninstall official Discord (the patched APK uses the Hakecord signing key).
2. Install `Hakecord-Discord-309.11-x86_64.apk` and log in inside Discord normally.
3. A draggable Hakecord bubble appears on Discord activities; tap it to open the Hakecord settings.

## Notes for 2.0.1

- **Startup crash fixed:** on phone-width layouts 2.0.0 re-parented the tab strip's inner layout without detaching it from its throwaway parent, raising `IllegalStateException` during the first `renderAll()` in `onCreate`. 2.0.1 detaches it before adding it to the real strip; wide (rail) layouts were unaffected. The fix is in the shared dex, so both APKs carry it.
- **Hardening:** `onCreate` and snapshot updates now catch any `Throwable` and show a scrollable diagnostic screen with device/ABI/version details instead of closing; the overlay provider and engine state handle null contexts safely.
- **Native packaging:** engine ELF segments use 16 KiB page alignment (`0x4000`); the standalone APK extracts native libraries on install (`extractNativeLibs=true`), and the patched APK stores the injected library 16 KiB-aligned. A `<queries>` entry lets Android 11+ detect an installed Discord.
- Hakecord 2.0 is **not** a WebView client: it is a Rust core (SQLite storage, preferences, plugins, themes, cache, events, perf counters, compatibility adapter) bridged over JNI to a native Kotlin UI with no AndroidX runtime.
- Features: 11 settings sections, global search, dark/light/system themes, theme editor with live preview, 5 plugins with real effects (floating bubble, adaptive accent, compact density, event journal, performance pill), diagnostics, measured self-test.
- Hakecord never requests a Discord password and never reads or stores Discord authentication tokens.
- Discord's own React Native views are not re-skinned yet; Themes/Messages/Profiles/Media affect Hakecord's UI and previews and persist in SQLite. The Compatibility section reports this honestly.
- **No on-device/emulator run has been recorded yet.** Verification is build + 20 Rust tests + 11 Android JVM tests (including a Robolectric test that boots the real settings activity with a Rust snapshot and reproduces the 2.0.0 phone crash before the fix) + host JNI harness + `aapt`/`apksigner`/`zipalign`/dex/zip/ELF inspection. The build host has no hardware virtualization and TCG emulator attempts did not boot. See the release notes and the source `docs/` for details.
- The APK is signed with the project's release keystore so newer versions install over older ones (1.0.0 -> 2.0.0 -> 2.0.1 uses the same key).
- See `update.json` for the latest version, APK URL and release notes.
