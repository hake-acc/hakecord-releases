# hakecord-releases

Public release distribution and update metadata for **Hakecord**, a Rust-powered native Android enhancement layer for Discord.

The source repository (`hake-acc/hakecord`) is private. Every release here ships signed APK(s) and checksums; install by sideloading.

## Download

- Latest release: <https://github.com/hake-acc/hakecord-releases/releases/latest>
- Update feed: [`update.json`](update.json)

## Which APK do I install?

| File | What it is | Who it is for |
|---|---|---|
| `Hakecord-Discord-309.11-arm64-v8a.apk` | **The real Discord 309.11 Stable mobile client** (chat, voice, login and all) with the Hakecord dex, Rust engine library and floating-bubble provider injected. | **Almost every phone (arm64-v8a).** |
| `Hakecord-Discord-309.11-x86_64.apk` | The same patched Discord 309.11 client for x86_64. | x86_64 devices and emulators. |
| `Hakecord-2.0.1.apk` | Standalone Hakecord settings app: Rust engine + native 11-section UI. **It is not Discord** - there is no chat and no login; it opens the settings screen directly. | Previewing Hakecord settings without Discord. |

All files come from the same codebase and the same signing key (`com.hake.cord` settings code runs inside `com.discord` in the patched builds).

## Install the patched Discord client (phones)

1. Uninstall official Discord first: the patched APK is signed with the Hakecord key, so Android will not update Discord in place.
2. Install `Hakecord-Discord-309.11-arm64-v8a.apk` (or the `x86_64` build on x86_64 devices/emulators).
3. Open **Discord** and log in normally inside Discord. Hakecord never asks for your password and never reads or stores your token.
4. A draggable Hakecord bubble appears on Discord activities; tap it to open Hakecord's settings.

## Notes for 2.0.1

- **Real Discord client + Hakecord:** the patched APKs are built from Discord 309.11 Stable (`versionCode 309011`) plus Hakecord's shared dex (`classes6.dex`, identical SHA-256 to the standalone `classes.dex`), `libhakecord_engine.so` and manifest components (`SettingsActivity`, `FloatingEntryProvider` / authority `com.hake.cord.floating`). Discord's own code, React Native bundle and resources are untouched. The arm64-v8a variant is merged from base + arm64_v8a + xxhdpi + en splits; x86_64 from base + x86_64 + hdpi + en.
- **Startup crash fixed:** on phone-width layouts 2.0.0 re-parented the tab strip's inner layout without detaching it from its throwaway parent, raising `IllegalStateException` during the first `renderAll()` in `onCreate`. 2.0.1 detaches it before adding it to the real strip; wide (rail) layouts were unaffected. The fix is in the shared dex, so every APK carries it.
- **Hardening:** `onCreate` and snapshot updates now catch any `Throwable` and show a scrollable diagnostic screen with device/ABI/version details instead of closing; the overlay provider and engine state handle null contexts safely.
- **Native packaging:** engine ELF segments use 16 KiB page alignment (`0x4000`). The standalone APK extracts native libraries on install (`extractNativeLibs=true`); patched Discord APKs store the injected 16 KiB-aligned library uncompressed with the rest of Discord's libs (`extractNativeLibs=false`). Both patched variants were aligned with build-tools 35 `zipalign -P 16 4` and signed with build-tools 35 `apksigner`, and pass `zipalign -c -P 16 4`. A `<queries>` entry lets Android 11+ detect an installed Discord.
- Hakecord 2.0 is **not** a WebView client: it is a Rust core (SQLite storage, preferences, plugins, themes, cache, events, perf counters, compatibility adapter) bridged over JNI to a native Kotlin UI with no AndroidX runtime.
- **Features:** 11 settings sections, global search, dark/light/system themes, theme editor with live preview, 5 plugins with real effects (floating bubble, adaptive accent, compact density, event journal, performance pill), diagnostics, measured self-test.
- **Honest limits:** Discord's own React Native views are not re-skinned yet; Themes/Messages/Profiles/Media affect Hakecord's UI and previews and persist in SQLite. The Compatibility section reports this honestly.
- **No on-device/emulator run has been recorded yet.** Verification is build + 20 Rust tests + 11 Android JVM tests (including a Robolectric test that boots the real settings activity with a Rust snapshot and reproduces the 2.0.0 phone crash before the fix) + host JNI harness + `aapt`/`apksigner`/`zipalign`/dex/zip/ELF inspection. The build host has no hardware virtualization and TCG emulator attempts did not boot. See `SHA256SUMS.txt` in this repo for checksums.
- All APKs are signed with the project's release keystore; the standalone app updates in place across 1.0.0 -> 2.0.0 -> 2.0.1 (same key).
- See `update.json` for the latest version, APK URLs and release notes.
