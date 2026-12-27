# DouyinLocal Desktop (Windows 公开免费版)

基于 Rust + Tauri v2 构建的轻量级 Windows 抖音桌面客户端。本仓库为**公开免费版安装包与版本发布专仓**（源码闭源托管在私有仓库，公开版安装包由编译期裁剪构建，不包含 Pro 模块代码）。

## 免费版功能清单

- **基础观影套组**：精简看抖音、多档页面净化（日常精简 / 极简沉浸 / 自定义 / 官方完整版一键切换）、直播滚轮切台、画中画置顶小窗 (`Ctrl+Shift+P`)、窗口置顶、老板键隐身静音 (`Ctrl+Shift+H`)、防息屏保护、本地视频库。
- **多账号独立隔离**：支持多抖音号独立 WebView2 Cookie 隔离、扫码添加新号、热键秒切 (`Ctrl+Shift+A`)。
- **直播高清录制 & 高能打点**：基于 FFmpeg 无损录制与自动转封装 MP4、支持手动高能打点 (`Alt+M`)。*（免费版同时限录制 1 路直播）*
- **单个无水印视频/图集下载**：短视频页一键无水印保存、支持提取纯音频 MP3 与分享口令直达。*（免费版仅支持单视频下载，不含博主主页全账号批量下载）*

## 专业版 (Pro) 专属功能（免费版仅界面展示入口，未内置代码）

- 多路同时录制、高光自动批切、录播话术全拆解
- 博主主页全账号批量下载 & 电商素材包归档
- 2/4 宫格多直播间分屏盯播墙
- 播放增强、开播后台监控与自动录播、原画无水印截图、独立代理、AI 语音转文字稿 (Whisper / API)
- 主播半透明悬浮提词器、场控高价值提问屏、巨量百应中控台 & 抖音电商罗盘独立窗

## 安装与校验

1. 前往右侧 **[Releases](https://github.com/manman9990/douyin-desktop-releases/releases)** 下载最新版本的 Windows 安装包（`.exe` / `.msi`）及 `SHA256SUMS.txt`。
2. 建议下载后校验 SHA256 哈希，确认安装包未被篡改：
   ```powershell
   Get-FileHash .\DouyinLocal_*_free.exe -Algorithm SHA256
   ```
3. 如需使用直播录制 / 提取 MP3 功能，请确保本机已安装 FFmpeg 并加入系统 `PATH`。

## 问题反馈

欢迎在本仓库 [Issues](https://github.com/manman9990/douyin-desktop-releases/issues) 提交 Bug 反馈或功能建议。