# C-SSH 0.9.12

[English](README_EN.md) · [官网](https://c-ssh.com) · [安装说明](INSTALL.md) · [功能介绍](FEATURES.md) · [自建云](SELF_HOSTING.md) · [历史更新日志](CHANGELOG.md)

C-SSH 把终端、文件、监控和 AI 助手放在同一工作空间，支持 Windows、macOS、Linux 和 Android。

## 0.9.12 更新亮点

- **Android 主机筛选** 状态和分组改为底部单选列表，当前选项一目了然。
- **监控圆环** CPU、内存和磁盘用量达到 80% 时显示琥珀色，达到 90% 时显示红色。
- **手机操作** 文件页把返回上层、路径和刷新放在一起。账号、日志、设置和弹层统一了布局。
- **GitHub** 桌面端从顶部工作栏进入，Android 从铃铛左侧或“更多”页底部进入。
- **Agent** Windows 和 Linux 保持 0.1.1。从 0.9.11 升级无需重装同版 Agent。

[阅读完整公告与升级提醒](https://github.com/suiyuebaobao/C-SSH/releases/tag/v0.9.12)

## 主要功能

- 管理主机、终端、文件和监控，支持 Agent 与普通 SSH 连接。
- 在全局、项目或单台主机中使用 AI，查看任务进度和结果。
- 手动管理与同步云端配置，也可不登录使用本机功能。
- 桌面服务器浏览器使用 Google Chrome；手机端暂不提供该入口。

功能与平台差异见[功能介绍](FEATURES.md)。

## 下载

| 平台 | 文件 | 字节 | 下载 |
|---|---|---:|---|
| Windows x64 | C-SSH_0.9.12_portable-Windows-x64.zip | 45,599,793 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_portable-Windows-x64.zip) |
| macOS Apple Silicon | C-SSH_0.9.12_macOS-arm64.dmg | 46,625,348 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_macOS-arm64.dmg) |
| Linux x86_64 | C-SSH_0.9.12_amd64.AppImage | 122,423,800 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_amd64.AppImage) |
| Android ARM64 | C-SSH_0.9.12_android-arm64.apk | 44,819,897 | [下载](https://github.com/suiyuebaobao/C-SSH/releases/download/v0.9.12/C-SSH_0.9.12_android-arm64.apk) |

**本次提供手动下载，请先备份本地数据。** 从 0.9.11 升级无需额外迁移，更早版本首次启动时可能需要升级本地数据。

- Windows 请退出程序，完整解压便携包，成套替换主程序和 `resources/`，保留原有 `data/`。
- Mac 需 Apple Silicon 和 macOS 13 及以上版本。DMG 内的应用采用 ad-hoc 签名，未经 Apple 公证。
- Android 可直接覆盖安装，后台监控受手机省电策略影响。
- 旧版 Agent 在首次符合条件的连接时更新。Windows DVC Bridge 初次安装需运行 Setup。

安装步骤与数据保留要求见[安装说明](INSTALL.md)。Linux ARM64 与 deb 等旧包保留在[历史发布](https://github.com/suiyuebaobao/C-SSH/releases)，不属于本次新包。iOS 暂停。

## SHA-256

| 文件 | SHA-256 |
|---|---|
| C-SSH_0.9.12_portable-Windows-x64.zip | `6ea07bfb7bae843c8cb2f8e02473a739240b3287e3fcdd5e94043b2101698129` |
| C-SSH_0.9.12_macOS-arm64.dmg | `ee37df017417171069abb734f69117784acc70382f7a2db41d7cd8e8fdfd7027` |
| C-SSH_0.9.12_amd64.AppImage | `590a366474415fa11c9ac850eb1808d13991ccbcf8808fef843e29dd5df7982e` |
| C-SSH_0.9.12_android-arm64.apk | `c299d978dae3b2240e8668081c5eac7e19a70cc1b07262feb895f3c8ad4c5e31` |
