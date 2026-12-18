<p align="center"><img width="88" src="https://github.com/user-attachments/assets/e9b4d86b-6ce8-4550-bde2-bdf9a3818644" alt="AfuseKt"></p>
<h1 align="center">AfuseKt TV</h1>
<p align="center"><strong>安卓手机 · 安卓电视 · iPhone/iPad · Mac · Apple TV · Windows</strong></p>
<p align="center">在安卓电视和电视盒子上把本地、NAS 和云端影片整理成自己的片库，在大屏上接着看。</p>
<p align="center">
  <a href="https://github.com/AttemptD/AfuseKtV-release/releases/latest"><strong>下载 APK</strong></a> ·
  <a href="https://github.com/AttemptD/AfuseKtV-release/releases">全部版本</a> ·
  <a href="https://www.afusekt.cn/AfuseKt/">官网</a> ·
  <a href="https://www.afusekt.cn/AfuseKt/InstructionsForUse/">使用手册</a> ·
  <a href="./README-EG.md">English</a>
</p>

> 这里是 AfuseKt TV 的官方 APK 发布仓库，不包含应用源码。「最新发布」可能是测试版，安装前请留意版本名称。

<p align="center"><img width="880" src="https://www.afusekt.cn/AfuseKt/img/hero/android-tv.webp" alt="AfuseKt TV 本地媒体库首页"></p>

## 下载安装

1. 打开 [版本发布页](https://github.com/AttemptD/AfuseKtV-release/releases)，找到要安装的版本，展开 **Assets**。请下载 **APK**，不要下载 **Source code** 压缩包。
2. 按 **安卓系统支持的 ABI** 选择安装包，不要只看芯片型号。64 位芯片也可能运行 32 位安卓系统。

   | 设备系统支持 | 当前分架构版本的安装包 |
   | --- | --- |
   | `arm64-v8a`（64 位） | 文件名含 `armRelease` |
   | 仅支持 `armeabi-v7a`（32 位） | 文件名含 `armeabi-v7aRelease` |

3. 在电视或盒子上打开 APK 安装。若系统提示，请为打开 APK 的应用允许安装未知来源应用。

旧版 ARM 安装包曾同时包含 v7a 和 v8a。以前能装 ARM、现在装不上的话，先确认系统架构；32 位系统应下载 v7a 包。安卓 5 设备请查看旧版 2.x，其他版本以对应发布说明为准。

## 从片库到播放

- **按类型整理**：把不同目录加入资源库，将电影、剧集和纪录片分开管理。
- **用海报墙找片**：匹配到的影片可显示海报、评分和演职员信息；剧集按季和集浏览。
- **换设备接着看**：开启进度同步后，可在支持同步的设备上继续播放。

首次使用可以先在 [AfuseKt 安卓手机版](https://github.com/AttemptD/AfuseKt-release) 打开「资源库」，点右上角的「+」添加媒体服务器、网盘或文件位置，再把已有资源库同步到电视。AfuseKt 用于管理和播放你有权访问的个人媒体，不提供影视资源。

## 媒体来源与播放

| 你想做什么 | 支持方式 |
| --- | --- |
| 连接媒体服务器 | Emby、Jellyfin（直连），Plex |
| 浏览共享文件 | AList、SMB、WebDAV |
| 连接网盘 | 阿里云盘、百度网盘、115、123、Google Drive、天翼云盘；支持情况以实际版本为准。 |
| 在电视上浏览媒体库 | 浏览海报及刮削信息，也可通过 [AfuseKt 安卓手机版](https://github.com/AttemptD/AfuseKt-release) 同步已有媒体库。 |
| 选择播放内核 | ExoPlayer、MPV、VLC，具体以安装版本为准。ISO、杜比和 HDR 的播放效果取决于片源、播放器和设备。 |

## 更多界面截图

<p align="center">
  <img width="48%" alt="AfuseKt TV 界面截图 1" src="https://github.com/user-attachments/assets/2345bbc4-a586-4f8c-bf89-eaea01f349bd">
  <img width="48%" alt="AfuseKt TV 界面截图 2" src="https://github.com/user-attachments/assets/7a8010e4-586d-4fb5-a666-769801e305c5">
</p>
<p align="center">
  <img width="48%" alt="AfuseKt TV 界面截图 3" src="https://github.com/user-attachments/assets/0c809fd2-eaa4-4e36-b149-a5d71dee9ccc">
  <img width="48%" alt="AfuseKt TV 界面截图 4" src="https://github.com/user-attachments/assets/4292bb88-4a47-44c6-a5e3-f00cec42ae8e">
</p>

## 常见问题

**看得到海报，为什么不能播？** 海报和简介是影片资料，不代表片源已经可用。先确认原文件仍在资源库的对应位置，并且电视能访问它。

**从网上更新失败怎么办？** 先核对 Android 系统 ABI，再从发布页手动下载对应 APK；不要只按旧安装包的 ARM 文件名判断。

## 其他平台与下载

| 平台 | 下载入口 |
| --- | --- |
| 安卓手机 | [GitHub 版本列表](https://github.com/AttemptD/AfuseKt-release/releases) · [最新 APK](https://github.com/AttemptD/AfuseKt-release/releases/latest) |
| 安卓电视及电视盒子 | [AfuseKt TV 发布仓库](https://github.com/AttemptD/AfuseKtV-release) |
| 苹果端 | [iPhone 和 iPad](https://apps.apple.com/app/afusekt/id6760249287?platform=iphone) · [Mac](https://apps.apple.com/app/afusekt/id6760249287?platform=mac) · [Apple TV](https://apps.apple.com/app/afusekt/id6760249287?platform=tv) |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9p3kjz64cjmz) · [GitHub](https://github.com/AttemptD/Afusekt-Desktop) |

各平台支持的功能和片源以对应客户端为准，也可以到 [官网](https://www.afusekt.cn/AfuseKt/) 查看多端界面。

## 帮助与反馈

- **配置与使用：** [使用手册](https://www.afusekt.cn/AfuseKt/InstructionsForUse/) · [帮助中心](https://www.afusekt.cn/AfuseKt/support/) · [AfuseKt 安卓手机版](https://github.com/AttemptD/AfuseKt-release)
- **交流与问题反馈：** [官方 Telegram 群](https://t.me/PayForAfusekt)。反馈时请附上应用版本、电视或盒子型号、安卓系统版本以及复现步骤。播放问题也请注明播放器内核（如已知）。请勿在群里发送密码或访问令牌。
- **订阅：** [购买订阅](https://c.fakamiao.top/shopDetail/aac86t)
