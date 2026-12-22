# Installation

## Requirements
- macOS 13 Ventura or newer, a Mac with **Apple Silicon** (M1 and newer) – the program is built for arm64 only.
- Swift compiler: Xcode 15+ or the Command Line Tools:
  ```sh
  xcode-select --install
  ```
- On macOS 26 the system "glass" look (Liquid Glass) appears when the app is compiled with Xcode 26. An older Xcode
  builds a version with a blurred background.

## Ready-made app (DMG)
1. Download `QSO-Studio-<version>.dmg` from [Releases](https://github.com/SP5XTF/QSOStudio/releases) (the *Assets* section).
2. Open the disk image and drag **QSO Studio** to *Applications*.
3. The app is not notarized by Apple: on first launch right-click it → **Open**, or in Terminal:
   ```sh
   xattr -dr com.apple.quarantine "/Applications/QSO Studio.app"
   ```
4. Optionally verify the checksum (in the folder with the downloaded files):
   ```sh
   shasum -a 256 -c QSO-Studio-<version>.dmg.sha256
   ```

### Updates
The program checks by itself (at every launch and every 24 h while it is open) whether there is a newer release on
GitHub, and offers to download the DMG. Manually: menu *QSO Studio → Check for updates…*. To update, drag the new
version to *Applications* and replace the old one; your log and settings are kept.

## Building and installing
```sh
git clone https://github.com/SP5XTF/QSOStudio.git
cd QSOStudio
./build_app.sh --install
```

| Command | Result |
|---|---|
| `./build_app.sh` | `build/QSO Studio.app` for this Mac's processor |
| `./build_app.sh --install` | the same, plus a copy in `/Applications` |
| `./build_app.sh --dmg` | additionally a disk image `build/QSO-Studio-<version>.dmg` (with a `.sha256` checksum) |
| `swift run` | run without building the `.app` |
| `open Package.swift` | the project in Xcode |

The first build takes a few minutes: `build_app.sh` downloads and builds the **Hamlib 4.7.2** library (built-in driver
for more than 300 radios, internet needed), while RNNoise and ft8_lib are compiled together with the program. Later
builds use the ready library from `vendor/hamlib`. Without Hamlib: `SKIP_HAMLIB=1 ./build_app.sh`.

**FTDI drivers (FT-710 scope):** `build_app.sh` bundles the `libft4222` and `libftd2xx` libraries installed on the
Mac you build on (by default `/usr/local/lib`, another folder: `FTDI_LIB_DIR=...`), together with the full FTDI licence
text (`Design/FTDI/FTDI-Driver-Licence.txt`). Users of the app install nothing. Without the libraries:
`SKIP_FTDI=1 ./build_app.sh`.

## DMG disk image
`--dmg` creates a disk image with the app, a shortcut to *Applications* (drag and drop), the licence and first-launch
instructions. Without an Apple Developer account the app has an ad-hoc signature – on another Mac open it with a
right-click → **Open** (or `xattr -dr com.apple.quarantine "/Applications/QSO Studio.app"`).

With an Apple Developer account (signing and notarization – no Gatekeeper warnings):
```sh
xcrun notarytool store-credentials qsostudio --apple-id <e-mail> --team-id <TEAMID>   # once
SIGN_ID="Developer ID Application: First Last (TEAMID)" NOTARY_PROFILE=qsostudio ./build_app.sh --dmg
```

On GitHub the DMG is built automatically (Actions → *DMG*) after you push a tag, e.g. `git tag v1.0.2 && git push --tags`,
and is attached to the draft release in *Releases*.

With `swift run` and in Xcode the program looks for Hamlib in `vendor/hamlib` (run `bash scripts/build_hamlib.sh` first)
or in Homebrew (`brew install hamlib`).

## First opening
The app is signed locally (ad-hoc). Built on your own Mac it opens normally. A copy moved from another computer or
downloaded from the internet needs, once:
- right-click on the app → **Open** → **Open**, or
- ```sh
  xattr -dr com.apple.quarantine "/Applications/QSO Studio.app"
  ```

## Permissions
macOS will ask for:
- **Microphone** – reading audio from the radio over USB (monitoring, spectrum, FT8, CW, RTTY, PSK, SSTV).
- **Local network** – Hamlib `rigctld` and receiving QSOs from WSJT-X/JTDX.
- **Notifications** – DX Cluster and POTA alerts (optional).
- **Keychain** – when reading passwords for the first time, including passwords moved over from MacLogger/FT710Control.
  After each update macOS may ask again – click **Always Allow**.

## Updating a build from source
```sh
git pull
./build_app.sh --install
```
The log and settings are stored outside the app, so an update does not change them. If the Dock shows the old icon:
`killall Dock`.
