# C-SSH 0.9.11

[English](README_EN.md) · [官网](https://c-ssh.com) · [安装说明](INSTALL.md) · [功能介绍](FEATURES.md) · [自建云](SELF_HOSTING.md) · [历史更新日志](CHANGELOG.md)

C-SSH 把终端、文件、监控和 AI 助手放在同一工作空间，支持 Windows、macOS、Linux 和 Android。

## 0.9.11 更新亮点

- **桌面工作空间** 三端共用一套布局，主机卡片支持五档大小，也可以切换到监控表格。
- **终端与 AI** 打开终端自动连接已选主机。AI 助手随主机切换，支持多轮对话缓存和大型结果分段读取。
- **跨设备连接** 专用 SSH 密钥可以加密同步。新设备优先使用已同步且仍获授权的密钥。
- **服务器维护** Linux 和 Windows Agent 统一为 0.1.1。客户端单独升级时，同版 Agent 无需重装。
- **Android** 新增后台监控，重新设计八个主要页面。终端快捷键默认收起，按需打开。

[阅读完整公告与升级提醒](https://github.com/suiyuebaobao/C-SSH/releases/tag/v0.9.11)

## 主要功能

- 管理主机、终端、文件和监控，支持 Agent 与普通 SSH 连接。
- 在全局、项目或单台主机中使用 AI，查看任务进度和结果。
- 手动管理与同步云端配置，也可不登录使用本机功能。
- 桌面服务器浏览器使用 Google Chrome；手机端暂不提供该入口。

功能与平台差异见[功能介绍](FEATURES.md)。

## 下载

| 平台 | 文件 | 字节 | 下载 |
|---|---|---:|---|
| Windows x64 | C-SSH_0.9.11_portable-Windows-x64.zip | 45,584,803 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_portable-Windows-x64.zip) |
| macOS Apple Silicon | C-SSH_0.9.11_macOS-arm64.dmg | 46,603,741 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_macOS-arm64.dmg) |
| Linux x86_64 | C-SSH_0.9.11_amd64.AppImage | 122,448,376 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_amd64.AppImage) |
| Android ARM64 | C-SSH_0.9.11_android-arm64.apk | 44,817,569 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.11/C-SSH_0.9.11_android-arm64.apk) |

**本次提供手动下载。升级前请先备份本地数据。** 首次启动会升级旧数据，旧版客户端无法直接读取升级后的数据。

- Windows 请退出程序，完整解压便携包，成套替换主程序和 `resources/`，保留原有 `data/`。
- Mac 需 Apple Silicon 和 macOS 13 及以上版本。DMG 内的应用采用 ad-hoc 签名，未经 Apple 公证。
- Android 可直接覆盖安装，后台监控受手机省电策略影响。
- 旧版 Agent 在首次符合条件的连接时更新。Windows DVC Bridge 初次安装需运行 Setup。

安装步骤与数据保留要求见[安装说明](INSTALL.md)。Linux ARM64 与 deb 等旧包保留在[历史发布](https://github.com/suiyuebaobao/C-SSH/releases)，不属于本次新包。iOS 暂停。

## SHA-256

| 文件 | SHA-256 |
|---|---|
| C-SSH_0.9.11_portable-Windows-x64.zip | `3c1fc727a6cf00448a9bd6f2d083f33b3ad7a922a1c034cb275bf1a7daec23d0` |
| C-SSH_0.9.11_macOS-arm64.dmg | `6e56905d38c47b29262697d3303ac21932ecd3ae515d1353ab0bde5e47058430` |
| C-SSH_0.9.11_amd64.AppImage | `9e5ffeb76e14d550ba136e1d40749f84282eef854c003400094d42bff55a16da` |
| C-SSH_0.9.11_android-arm64.apk | `fec02069bff424dcb0d3458dde1ac1ef37ae8d076a83826c9be5801f1d516cd3` |
