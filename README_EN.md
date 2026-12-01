# C-SSH 0.9.10

[简体中文](README.md) · [Website](https://c-ssh.com/en) · [Install](INSTALL_EN.md) · [Features](FEATURES_EN.md) · [Self-hosting](SELF_HOSTING_EN.md) · [Changelog archive](CHANGELOG_EN.md)

C-SSH brings host management, terminals, files, monitoring, and an AI assistant into one client. Version 0.9.10 is available for Windows, Mac, Linux, and Android.

## What's changed

- Batch uploads and multi-file downloads transfer two files at a time by default. Resume the same task after a disconnect or after reopening the client.
- Improves host monitoring, switching and reconnecting persistent terminal sessions, and file operations on desktop and Android.
- Run multiple AI conversations on the same host in parallel, with less local storage growth during long chats and queries across hosts.

Download and install the update manually. See the [0.9.10 release notes](https://github.com/suiyuebaobao/C-SSH/releases/tag/v0.9.10) for all changes.

## Main features

- Manage hosts, terminals, files, and monitoring through Agent or plain SSH connections.
- Use AI across all hosts, a project, or one host, with visible progress and results.
- Manage and sync cloud configuration manually, or use local features without signing in.
- The desktop server browser uses Google Chrome. This feature is not currently available on mobile.

See [Features](FEATURES_EN.md) for platform differences.

## Downloads

| Platform | File | Bytes | Download |
|---|---|---:|---|
| Windows x64 | C-SSH_0.9.10_portable-Windows-x64.zip | 47,382,004 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_portable-Windows-x64.zip) |
| Mac Apple Silicon | C-SSH_0.9.10_macOS-arm64.dmg | 47,452,875 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_macOS-arm64.dmg) |
| Linux x86_64 | C-SSH_0.9.10_amd64.AppImage | 124,611,064 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_amd64.AppImage) |
| Android arm64 | C-SSH_0.9.10_android-arm64.apk | 47,270,957 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_android-arm64.apk) |

To upgrade the Windows x64 portable version, close C-SSH, extract the full ZIP, and update the executable and `resources/` together. Keep the existing `data/` folder.

See [Installation](INSTALL_EN.md) for setup and data preservation. Older Linux ARM64 and deb packages remain in [past releases](https://github.com/suiyuebaobao/C-SSH/releases); they are not new builds in this release. iOS remains paused.

## SHA256

| File | SHA256 |
|---|---|
| C-SSH_0.9.10_portable-Windows-x64.zip | `de5ab976dfbd79b17279de1b1068634f7021fee1f5ad2ac7b672736f0c3467b3` |
| C-SSH_0.9.10_macOS-arm64.dmg | `5dcb34db0f3b045836e11a233ebdd5b8303ae1a2120515218fc122000973f89e` |
| C-SSH_0.9.10_amd64.AppImage | `9c7d9748fb189886be9c6b82a9155e95f695cd85d4beb5555ce08e121fba5b35` |
| C-SSH_0.9.10_android-arm64.apk | `e0fc286ef4f9bb2ed672606a10aafa7c56ba7cd1a7bbdaecc9804b660fcb8c97` |
