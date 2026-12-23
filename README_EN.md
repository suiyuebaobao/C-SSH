# C-SSH 0.9.11

[简体中文](README.md) · [Website](https://c-ssh.com/en) · [Install](INSTALL_EN.md) · [Features](FEATURES_EN.md) · [Self-hosting](SELF_HOSTING_EN.md) · [Changelog archive](CHANGELOG_EN.md)

C-SSH brings terminals, files, monitoring and AI into one workspace on Windows, macOS, Linux and Android.

## What's new in 0.9.11

- **Desktop workspace** All three desktop platforms share a layout. Choose from five host card sizes or use the monitoring table.
- **Terminals and AI** Open a terminal to connect to the selected host. The assistant follows host selection, reuses cached context and reads large results in sections.
- **Cross-device connections** Sync dedicated SSH keys in encrypted form. A new device tries the synced key first when it is still authorized.
- **Server maintenance** Linux and Windows Agents now share version 0.1.1. An app-only upgrade no longer reinstalls a matching Agent.
- **Android** Eight redesigned pages, background monitoring and an on-demand terminal shortcut bar.

[Read the release and upgrade notes](https://github.com/suiyuebaobao/C-SSH/releases/tag/v0.9.11)

## Main features

- Manage hosts, terminals, files, and monitoring through Agent or plain SSH connections.
- Use AI across all hosts, a project, or one host, with visible progress and results.
- Manage and sync cloud configuration manually, or use local features without signing in.
- The desktop server browser uses Google Chrome. This feature is not currently available on mobile.

See [Features](FEATURES_EN.md) for platform differences.

## Downloads

| Platform | File | Bytes | Download |
|---|---|---:|---|
| Windows x64 | C-SSH_0.9.11_portable-Windows-x64.zip | 45,584,803 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_portable-Windows-x64.zip) |
| macOS Apple Silicon | C-SSH_0.9.11_macOS-arm64.dmg | 46,603,741 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_macOS-arm64.dmg) |
| Linux x86_64 | C-SSH_0.9.11_amd64.AppImage | 122,448,376 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_amd64.AppImage) |
| Android ARM64 | C-SSH_0.9.11_android-arm64.apk | 44,817,569 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_android-arm64.apk) |

**Download manually and back up local data first.** On first launch, the app upgrades existing data. Older clients cannot read the upgraded data directly.

- On Windows, quit the app, extract the full ZIP, replace the executable and `resources/` together, and keep `data/`.
- Mac requires Apple Silicon and macOS 13 or later. The app in the DMG is ad-hoc signed and has not been notarized by Apple.
- Install the Android APK over the existing app. Power-saving settings may affect background monitoring.
- Older Agents update on the first eligible connection. Windows DVC Bridge requires Setup for its first installation.

See [Installation](INSTALL_EN.md) for setup and data preservation. Older Linux ARM64 and deb packages remain in [past releases](https://github.com/suiyuebaobao/C-SSH/releases). They are not new builds in this release. iOS remains paused.

## SHA-256

| File | SHA-256 |
|---|---|
| C-SSH_0.9.11_portable-Windows-x64.zip | `3c1fc727a6cf00448a9bd6f2d083f33b3ad7a922a1c034cb275bf1a7daec23d0` |
| C-SSH_0.9.11_macOS-arm64.dmg | `6e56905d38c47b29262697d3303ac21932ecd3ae515d1353ab0bde5e47058430` |
| C-SSH_0.9.11_amd64.AppImage | `9e5ffeb76e14d550ba136e1d40749f84282eef854c003400094d42bff55a16da` |
| C-SSH_0.9.11_android-arm64.apk | `fec02069bff424dcb0d3458dde1ac1ef37ae8d076a83826c9be5801f1d516cd3` |
