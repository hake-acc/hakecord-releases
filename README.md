# hakecord-releases

Public release distribution and update metadata for **Hakecord** (`com.hake.cord`), a custom Discord mobile client for Android.

The source repository (`hake-acc/hakecord`) is private. Every release here ships the signed APK and checksums; the app is installed by sideloading.

## Download

- Latest release: <https://github.com/hake-acc/hakecord-releases/releases/latest>
- Update feed: [`update.json`](update.json)
- Package: `com.hake.cord` · Android 7.0+ (minSdk 24) · targetSdk 34

## Releases

Each tag (`vX.Y.Z`) carries:

- `Hakecord-X.Y.Z.apk` — signed release APK
- `SHA256SUMS.txt` — SHA-256 checksum for the APK

## Install

1. Download `Hakecord-X.Y.Z.apk` from Releases.
2. Allow install from unknown sources and open the file.
3. Launch **Hakecord** and log in through Discord's web login.
4. Tap the gear icon (native plugin settings) or the floating **HC** button inside Discord (quick panel).

## Notes

- Hakecord wraps Discord's web client in a native Android shell and injects a Vencord-style plugin engine (`assets/hakecord.js`).
- Plugins: Token Grabber, Hakecord Cyan Theme, No Typing Indicator, Hide Nitro Upsells, Compact Messages, Hakecord Title.
- The APK is signed with the project's release keystore so newer versions install over older ones.
- See `update.json` for the latest version, APK URL and release notes.
