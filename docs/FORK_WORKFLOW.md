# Working with this fork

This is `tolyashaksta/free-my-tv`. Use `main`, tracking `origin/main`.
Read `CLAUDE.md` first and the ignored `LOCAL_SETUP.md` for computer-specific details.

## Windows tools and checks

The restored portable tools live inside the ignored `.local/toolchain/` directory:

- `jdk/<JDK directory>/bin/javac.exe`: Temurin JDK 17.
- `android-sdk/build-tools/34.0.0/`: Android build tools.
- `android-sdk/platforms/android-34/android.jar`: Android API 34.
- `android-sdk/platform-tools/adb.exe`: Android platform tools.

Git for Windows supplies Bash; Python and Node must also be installed. If this checkout is deleted, these tools can
be downloaded again from Adoptium and Google's Android SDK repository. Verify the archive checksums published by
those providers. Keep the directory layout above; no global environment changes are required.

From PowerShell in the project directory:

```powershell
./tools/local.ps1                 # Android build, Java tests, translations, web tests and LG/Samsung packages
./tools/local.ps1 -Action Build   # Own settings and ORIGINAL signing key, both restored first
./tools/local.ps1 -Action Generic # Settings chosen on the TV, still needs the ORIGINAL signing key
```

Check mode uses a separate verification key and leaves its APK at `.local/verification.apk`; it is for validation.
It preserves any existing `FreeMyTV.apk`. Build mode produces `FreeMyTV.apk` for installation. No command here
installs anything or changes the TV. Installation requires a separate request.

## Files to back up privately

Git restores source changes, but deliberately excludes these files:

- `freemytv.keystore`: original APK signing identity, essential for updating an installed personal build.
- `config.properties`: city, preferences and private API credentials.
- `LOCAL_SETUP.md`: TV address/model, local paths and setup notes (never put passwords or tokens here).
- Any TV pairing keys or Samsung signing certificates used for this installation.

Keep a separate private backup outside the checkout. Never commit these files. A newly generated signing key cannot
replace a lost original key for an in-place Android update. Do not uninstall or reset the TV just to resolve that.

## Import a published upstream release

Only after the owner asks to update, verify the latest published release and its exact tag. Fetch that tag, not
`upstream/main`. Ensure the working tree is clean and `origin/main` has been fetched before merging.

```powershell
git fetch origin main
git fetch --no-tags upstream tag v1.4.0
git merge --no-commit --no-ff v1.4.0
# Resolve conflicts, run ./tools/local.ps1, then commit and push main.
```

Replace the example tag with the requested release. Preserve the fork's TV Settings top button and configurable
All Apps shelf shortcut. These coexist with 1.4's Recent Apps, App Store and draggable top buttons.

The old round Wi-Fi/VPN indicators were deliberately removed at the owner's request. On Android, use the upstream
Status icons setting: Wi-Fi/Ethernet, VPN, Bluetooth audio and USB. VPN appears only while connected and visible to
the app, in the same style as the other icons. Android can hide a per-app VPN from a launcher excluded from its
allowed apps: include Free My TV in that VPN's app list if its status should be visible through these normal APIs.
Bluetooth means an audio connection (headphones/speaker), not merely an enabled adapter or a connected remote.
A single network subscription within the upstream status lifecycle tracks the underlying
connection and VPN together; turning the setting off or leaving Home stops it. Never restore the old separate
NetworkStatus watcher, its glass circles or its Top Buttons entries. Saved legacy indicator keys are ignored while
the real top buttons keep their order. Existing explicitly selected legacy indicators enable Status icons once;
subsequent changes to the switch are preserved. LG/Samsung no longer draw the old custom indicators; the upstream
status feature and VPN detection are Android-only.

Use HTTPS for `origin` if SSH authentication is unavailable. Never force-push an update.

## Recovery on 2026-11-10

Recovered source at `690f7ed` from the fork and merged published upstream `v1.4.0` (`d400001`). The former imported
upstream baseline was `7235308`, so some items in the full 1.4 release notes already existed in this fork.
The original private configuration, signing key and TV notes were initially absent from this checkout. Later on
2026-11-10 they were recovered from the Windows Recycle Bin, along with old local helpers and verification records
(archived under `.local/recovered/`). These files remain excluded from Git and still need a private backup outside
the checkout.

The customized 1.4 APK was then built using the recovered original signing key and installed over 1.3 without
uninstalling. The installed APK's SHA-256 matched the build, and the home activity and screensaver remained selected.
The private installation record is `.local/installed-build.json`; the previous APK is `.local/tv-before-update.apk`.

## Release update on 2026-11-13

Merged published upstream `v1.5.0` (`0e33f16`) into `main`, starting from `1bced2b`.
Preserved TV Settings and configurable All Apps, the unified status icons with VPN and their one-time migration.
The web editor combines the new input ordering with the fork's top-button editor and Arabic direction support.
Windows checks now include NetPicture tests; translation catalogues stay LF through `.gitattributes`, as required
by upstream's translation check. The full `tools/local.ps1` check passed: Android build, remote/order/status/network
picture tests, all translations, web preferences/fork controls, LG/Samsung packages and old-TV syntax/CSS checks.
This source update does not install anything on the TV; its last verified installation remains the customized 1.4.

## Release update on 2026-12-04

Merged published upstream `v2.0.0` (`eb943af`) into `main` at `60fab42`, after the owner reported the new release
and chose the full update (merge, build and install). No `upstream/main` was fetched or merged.

Conflicts kept the fork's customizations next to 2.0:
- `HomeApps`/`HomeView`: the configurable top buttons now offer TV Settings beside 2.0's Bluetooth; the All Apps
  shelf shortcut resolves together with 2.0's shelf inputs (`ShelfKeys`) in `shelf()`, `onShelf()`, `toggleShelf()`
  and the shelf editor, and still counts toward the shelf limit.
- `SettingsActivity`: the shelf editor lists an app that launches, the All Apps shortcut, or an input the TV lists.
- `web/home.js`: the configurable top row still draws any number of chosen buttons, now positioned by 2.0's
  `placeButtons()` so the small clock has room; the All Apps shortcut stays in `pickShelf()`. `topCandidates()` uses
  2.0's `boxKey()`, and `tests/ForkControlsTest.js` extracts it with the other functions.
- `web/data.js`, `tools/check.sh`, `tools/test-web.sh`: union of the fork's entries and 2.0's (deduped shelf,
  `test-shelf.sh`, the new web tests).

The full `tools/local.ps1` check passed (Android build, Java tests, all translations, the web tests, LG/Samsung
packages), and `tools/test-shelf.sh` passed separately (1775 assertions). The installable `FreeMyTV.apk` was built
with the original key and the owner's settings: `versionName=2.0`, `versionCode=7`, SHA-256
`1E1408B1CCAD39B529D6BDAA6CAB4DA49E9E0A75551944A698DEA2FAA574B206`.

Installed over 1.5 on the TCL (192.168.3.4:5555) with `adb install -r`: the certificate matched the previous APK,
the installed APK's SHA-256 matched the build, the launcher and screensaver were unchanged, and `APP_AUTO_START` was
granted (this firmware has no `AUTO_START`). Twitch was in front and was left alone, so the new home screen had not
been looked at yet. Backup: `.local/tv-before-v2.0.0.apk`; installed copy: `.local/tv-after-v2.0.0.apk`; record:
`.local/installed-build.json`.

## Release update on 2026-12-24

Merged published upstream `v2.1.0` (`758da1d`) into `main` at `34e579f`, after the owner reported the new release
and asked to rebuild. No `upstream/main` was fetched or merged, and nothing was installed on the TV.

The only conflict was `web/home.js`: the settings list keeps both the fork's `Top Buttons` row and 2.1's LG
`Return to Free My TV` row, and the top-row focus code (`renderTop`, shelf to top, left/right in `Z.TOP`) uses 2.1's
`tabsOn()` together with the fork's configurable top button count. Other fork customizations (All Apps shelf
shortcut, top-button editor, unified status icons with VPN) merged cleanly.

The full `tools/local.ps1` check passed (Android build, Java tests, all translations, the web tests, LG/Samsung
packages), and `tools/test-shelf.sh` passed separately (1775 assertions). The installable `FreeMyTV.apk` was built
with the original key and the owner's settings: `versionName=2.1`, `versionCode=8`, SHA-256
`086977A4F9E09A55EC83C4AB79B5C7F2077C815D316C9FD4094444E24C8A356D`; its signing certificate matches the previous
installed 2.0 APK.

Installed over 2.0 on the TCL (192.168.3.4:5555) at the owner's request with `adb install -r`: the installed APK's
SHA-256 matched the build, the signing certificate matched the previous APK, `io.freemytv/.HomeActivity` stayed the
default home, the screensaver stayed `io.freemytv/io.freemytv.ScreensaverAlone`, and `APP_AUTO_START` stayed allowed.
Twitch was in front and was left alone, so the new home screen had not been looked at yet. Backup:
`.local/tv-before-v2.1.0.apk`; installed copy: `.local/tv-after-v2.1.0.apk`; record: `.local/installed-build.json`;
previous record: `.local/installed-build-v2.0.0.json`.
