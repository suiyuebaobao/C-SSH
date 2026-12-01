# C-SSH 0.9.10

[English](README_EN.md) · [官网](https://c-ssh.com) · [安装说明](INSTALL.md) · [功能介绍](FEATURES.md) · [自建云](SELF_HOSTING.md) · [历史更新日志](CHANGELOG.md)

C-SSH 将主机管理、终端、文件、监控和 AI 助手放在同一个客户端中。0.9.10 提供 Windows、Mac、Linux 和 Android 四端下载。

## 这次更新

- 批量上传和多选下载默认同时传输两个文件，连接中断或重开客户端后可继续原任务。
- 改善主机监控、持久终端的会话切换与重连，以及桌面和 Android 的文件操作。
- 同一台主机可并行运行多个 AI 会话，并减少长会话和全局查询的本机存储占用。

请手动下载安装。完整变更见 [0.9.10 发布说明](https://github.com/suiyuebaobao/C-SSH/releases/tag/v0.9.10)。

## 主要功能

- 管理主机、终端、文件和监控，支持 Agent 与普通 SSH 连接。
- 在全局、项目或单台主机中使用 AI，查看任务进度和结果。
- 手动管理与同步云端配置，也可不登录使用本机功能。
- 桌面服务器浏览器使用 Google Chrome；手机端暂不提供该入口。

功能与平台差异见[功能介绍](FEATURES.md)。

## Downloads

| Platform | File | Bytes | Download |
|---|---|---:|---|
| Windows x64 | C-SSH_0.9.10_portable-Windows-x64.zip | 47,382,004 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_portable-Windows-x64.zip) |
| Mac Apple Silicon | C-SSH_0.9.10_macOS-arm64.dmg | 47,452,875 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_macOS-arm64.dmg) |
| Linux x86_64 | C-SSH_0.9.10_amd64.AppImage | 124,611,064 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_amd64.AppImage) |
| Android arm64 | C-SSH_0.9.10_android-arm64.apk | 47,270,957 | [Download](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.10/C-SSH_0.9.10_android-arm64.apk) |

Windows x64 便携版升级时，请先退出客户端，完整解压 ZIP，一起更新主程序和 `resources/`，保留原 `data/` 文件夹。

安装步骤与数据保留要求见[安装说明](INSTALL.md)。Linux ARM64 与 deb 等旧包保留在[历史发布](https://github.com/suiyuebaobao/C-SSH/releases)，不属于本次新包；iOS 暂停。

## SHA256

| File | SHA256 |
|---|---|
| C-SSH_0.9.10_portable-Windows-x64.zip | `de5ab976dfbd79b17279de1b1068634f7021fee1f5ad2ac7b672736f0c3467b3` |
| C-SSH_0.9.10_macOS-arm64.dmg | `5dcb34db0f3b045836e11a233ebdd5b8303ae1a2120515218fc122000973f89e` |
| C-SSH_0.9.10_amd64.AppImage | `9c7d9748fb189886be9c6b82a9155e95f695cd85d4beb5555ce08e121fba5b35` |
| C-SSH_0.9.10_android-arm64.apk | `e0fc286ef4f9bb2ed672606a10aafa7c56ba7cd1a7bbdaecc9804b660fcb8c97` |
