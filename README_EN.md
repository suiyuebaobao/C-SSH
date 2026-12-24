# C-SSH 0.9.12

[简体中文](README.md) · [Website](https://c-ssh.com/en) · [Install](INSTALL_EN.md) · [Features](FEATURES_EN.md) · [Self-hosting](SELF_HOSTING_EN.md) · [Changelog archive](CHANGELOG_EN.md)

C-SSH brings terminals, files, monitoring and AI into one workspace on Windows, macOS, Linux and Android.

## What's new in 0.9.12

- **Host filters on Android** Choose a group or monitoring state from a bottom sheet that marks your current selection.
- **Monitoring rings** CPU, memory and disk usage turn amber at 80% and red at 90%.
- **Mobile navigation** The Android path bar groups the parent folder and refresh actions. Account, log and settings pages use a consistent layout.
- **GitHub** Open the project from the desktop top bar, or from the Android top bar and More.
- **Agents** Both Windows and Linux remain on 0.1.1. Updating from 0.9.11 does not require reinstalling a current Agent.

[Read the release and upgrade notes](https://github.com/suiyuebaobao/C-SSH/releases/tag/v0.9.12)

## Main features

- Manage hosts, terminals, files, and monitoring through Agent or plain SSH connections.
- Use AI across all hosts, a project, or one host, with visible progress and results.
- Manage and sync cloud configuration manually, or use local features without signing in.
- The desktop server browser uses Google Chrome. This feature is not currently available on mobile.

See [Features](FEATURES_EN.md) for platform differences.

## Downloads

| Platform | File | Bytes | Download |
|---|---|---:|---|
| Windows x64 | C-SSH_0.9.12_portable-Windows-x64.zip | 45,599,793 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_portable-Windows-x64.zip) |
| macOS Apple Silicon | C-SSH_0.9.12_macOS-arm64.dmg | 46,625,348 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_macOS-arm64.dmg) |
| Linux x86_64 | C-SSH_0.9.12_amd64.AppImage | 122,423,800 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_amd64.AppImage) |
| Android ARM64 | C-SSH_0.9.12_android-arm64.apk | 44,819,897 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_android-arm64.apk) |

**Manual downloads only. Back up your local data first.** No extra data migration is needed from 0.9.11. Earlier versions may need a data upgrade on first launch.

- On Windows, quit the app, extract the full ZIP, replace the executable and `resources/` together, and keep `data/`.
- Mac requires Apple Silicon and macOS 13 or later. The app in the DMG is ad-hoc signed and has not been notarized by Apple.
- Install the Android APK over the existing app. Power-saving settings may affect background monitoring.
- Older Agents update on the first eligible connection. Windows DVC Bridge requires Setup for its first installation.

See [Installation](INSTALL_EN.md) for setup and data preservation. Older Linux ARM64 and deb packages remain in [past releases](https://github.com/suiyuebaobao/C-SSH/releases). They are not new builds in this release. iOS remains paused.

## SHA-256

| File | SHA-256 |
|---|---|
| C-SSH_0.9.12_portable-Windows-x64.zip | `6ea07bfb7bae843c8cb2f8e02473a739240b3287e3fcdd5e94043b2101698129` |
| C-SSH_0.9.12_macOS-arm64.dmg | `ee37df017417171069abb734f69117784acc70382f7a2db41d7cd8e8fdfd7027` |
| C-SSH_0.9.12_amd64.AppImage | `590a366474415fa11c9ac850eb1808d13991ccbcf8808fef843e29dd5df7982e` |
| C-SSH_0.9.12_android-arm64.apk | `c299d978dae3b2240e8668081c5eac7e19a70cc1b07262feb895f3c8ad4c5e31` |
