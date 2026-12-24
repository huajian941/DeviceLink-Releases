# 轻渡 Qingdu 安装包（原 DeviceLink）

在 Windows 与 Android 之间通过局域网或 Tailscale 跨网聊天、传输文件和访问已授权的共享目录。跨网需要已授权的便携服务器、Tailscale 与双方客户端在线。此仓库只发布安装包和更新说明，不提供程序源码。

**[下载最新版本](https://github.com/huajian941/DeviceLink-Releases/releases/latest)** · [查看更新记录](https://github.com/huajian941/DeviceLink-Releases/releases)

- **Windows x64**：下载 `Windows-x64.zip` 结尾的文件，等待传输结束，从托盘完全退出旧版，完整解压到新目录，运行 `device_link.exe`。
- **Android**：下载 `Android.apk` 结尾的文件，通过系统安装器覆盖安装。请勿卸载旧版或清除数据。
- **两个平台都需要**：分别下载上述两个客户端包。近期版本不再上传合集及服务器大包。`SHA256SUMS.txt` 可用于核对本版下载文件。

从 0.3.9 起，可以在「设置 → 软件更新 → 检查更新」直接获取后续版本，无需登录 GitHub。请勿下载 GitHub 自动生成的 Source code 压缩包，它们不包含可运行的程序。

从 0.5.23 起名称及图标更新为「轻渡／两岸」，保留原应用标识与升级签名，绑定和本机数据沿用。安装包文件名仍以 DeviceLink 开头以兼容旧版更新器；已授权服务器可优先分发更新，失败时回退 GitHub。正式安装包只保留最近两个版本，历史更新说明继续保留。
