<h1 align="center">AfuseKt TV</h1>
<p align="center">在安卓电视和电视盒子上浏览媒体库、播放影片。</p>
<p align="center">
  <a href="https://github.com/AttemptD/AfuseKtV-release/releases/latest"><strong>下载 APK</strong></a> ·
  <a href="https://github.com/AttemptD/AfuseKtV-release/releases">全部版本</a> ·
  <a href="https://www.afusekt.cn/AfuseKt/InstructionsForUse/">使用手册</a> ·
  <a href="./README-EG.md">English</a>
</p>

> 这里是 AfuseKt TV 的官方 APK 发布仓库，不包含应用源码。「最新发布」可能是测试版，安装前请留意版本名称。

## 下载安装

1. 打开 [版本发布页](https://github.com/AttemptD/AfuseKtV-release/releases)，找到要安装的版本，展开 **Assets**。请下载 **APK**，不要下载 **Source code** 压缩包。
2. 按 **安卓系统支持的 ABI** 选择安装包，不要只看芯片型号。64 位芯片也可能运行 32 位安卓系统。

   | 设备系统支持 | 当前分架构版本的安装包 |
   | --- | --- |
   | `arm64-v8a`（64 位） | 文件名含 `armRelease` |
   | 仅支持 `armeabi-v7a`（32 位） | 文件名含 `armeabi-v7aRelease` |

3. 在电视或盒子上打开 APK 安装。若系统提示，请为打开 APK 的应用允许安装未知来源应用。

旧版 ARM 安装包曾同时包含 v7a 和 v8a。以前能装 ARM、现在装不上的话，先确认系统架构；32 位系统应下载 v7a 包。安卓 5 设备请查看旧版 2.x，其他版本以对应发布说明为准。

## 媒体来源与播放

| 你想做什么 | 支持方式 |
| --- | --- |
| 连接媒体服务器 | Emby、Jellyfin（直连），Plex |
| 浏览共享文件 | AList、SMB、WebDAV |
| 连接网盘 | 阿里云盘、百度网盘、115、123、Google Drive、天翼云盘；支持情况以实际版本为准。 |
| 在电视上浏览媒体库 | 浏览海报及刮削信息，也可通过 [AfuseKt 安卓手机版](https://github.com/AttemptD/AfuseKt-release) 同步已有媒体库。 |
| 选择播放内核 | ExoPlayer、MPV、VLC，具体以安装版本为准。ISO、杜比和 HDR 的播放效果取决于片源、播放器和设备。 |

## 界面截图

<p align="center">
  <img width="48%" alt="AfuseKt TV 界面截图 1" src="https://github.com/user-attachments/assets/2345bbc4-a586-4f8c-bf89-eaea01f349bd">
  <img width="48%" alt="AfuseKt TV 界面截图 2" src="https://github.com/user-attachments/assets/7a8010e4-586d-4fb5-a666-769801e305c5">
</p>
<p align="center">
  <img width="48%" alt="AfuseKt TV 界面截图 3" src="https://github.com/user-attachments/assets/0c809fd2-eaa4-4e36-b149-a5d71dee9ccc">
  <img width="48%" alt="AfuseKt TV 界面截图 4" src="https://github.com/user-attachments/assets/4292bb88-4a47-44c6-a5e3-f00cec42ae8e">
</p>

## 帮助与反馈

- **配置与使用：** [使用手册](https://www.afusekt.cn/AfuseKt/InstructionsForUse/) · [AfuseKt 安卓手机版](https://github.com/AttemptD/AfuseKt-release)
- **交流与问题反馈：** [官方 Telegram 群](https://t.me/PayForAfusekt)。反馈时请附上应用版本、电视或盒子型号、安卓系统版本以及复现步骤。播放问题也请注明播放器内核（如已知）。请勿在群里发送密码或访问令牌。
- **订阅：** [购买订阅](https://c.fakamiao.top/shopDetail/aac86t)
