<p align="center"><img width="88" src="https://github.com/user-attachments/assets/e9b4d86b-6ce8-4550-bde2-bdf9a3818644" alt="AfuseKt"></p>
<h1 align="center">AfuseKt TV</h1>
<p align="center"><strong>Android phone · Android TV · iPhone/iPad · Mac · Apple TV · Windows</strong></p>
<p align="center">Organize your own media and pick up where you left off on the big screen.</p>
<p align="center">
  <a href="https://github.com/AttemptD/AfuseKtV-release/releases/latest"><strong>Download APK</strong></a> ·
  <a href="https://github.com/AttemptD/AfuseKtV-release/releases">All releases</a> ·
  <a href="https://www.afusekt.cn/AfuseKt/">Official website</a> ·
  <a href="https://www.afusekt.cn/AfuseKt/InstructionsForUse/">User guide (Chinese)</a> ·
  <a href="./README.md">简体中文</a>
</p>

> This is the official APK release repository for AfuseKt TV. It does not contain the app’s source code. The latest GitHub release may be a beta; check the version label before installing.

<p align="center"><img width="880" src="https://www.afusekt.cn/AfuseKt/img/hero/android-tv.webp" alt="AfuseKt TV local media library home screen"></p>

## Download and install

1. Open [Releases](https://github.com/AttemptD/AfuseKtV-release/releases) and expand **Assets** under the version you want. Download an **APK**, not a **Source code** archive.
2. Choose the APK based on the **Android system’s supported ABI**, not just the processor’s specifications. A 64-bit processor can run a 32-bit Android system.

   | Android system supports | APK filename |
   | --- | --- |
   | `arm64-v8a` (64-bit) | `armRelease` in current split releases |
   | `armeabi-v7a` only (32-bit) | `armeabi-v7aRelease` in current split releases |

3. Open the APK on the TV or box to install it. If Android prompts you, allow installation for the app you used to open the APK.

Older ARM APKs bundled both ABIs. If an older ARM build installed but a new one does not, check your system ABI and try the v7a APK if it is 32-bit. The legacy Android 5 builds are in the 2.x series; check the release notes for your chosen version.

## From library to playback

- **Keep your library organized**: Add folders to separate movies, TV series, and documentaries.
- **Browse by poster**: Matched titles can show artwork, ratings, and cast information. Browse TV series by season and episode.
- **Pick up where you left off**: Enable progress sync to resume playback on supported devices.

To get started, open **Library** in the [AfuseKt Android phone app](https://github.com/AttemptD/AfuseKt-release), tap **+**, and add a media server, cloud drive, or file location. You can then sync the library to your TV. AfuseKt organizes and plays personal media you can access; it does not provide movies or TV shows.

## Media and playback

| What you want to do | Options |
| --- | --- |
| Connect a media server | Emby and Jellyfin (direct connections), Plex |
| Browse shared files | AList, SMB, WebDAV |
| Connect cloud storage | Aliyun Drive, Baidu Netdisk, 115, 123, Google Drive, Tianyi Cloud Drive. Availability may vary by version. |
| Browse your library on TV | Browse posters and metadata, or sync an existing library from the [AfuseKt Android phone app](https://github.com/AttemptD/AfuseKt-release). |
| Choose a playback engine | ExoPlayer, MPV or VLC, depending on the installed version. ISO, Dolby and HDR playback depend on the media, player and device. |

## More screenshots

<p align="center">
  <img width="48%" alt="AfuseKt TV interface screenshot 1" src="https://github.com/user-attachments/assets/2345bbc4-a586-4f8c-bf89-eaea01f349bd">
  <img width="48%" alt="AfuseKt TV interface screenshot 2" src="https://github.com/user-attachments/assets/7a8010e4-586d-4fb5-a666-769801e305c5">
</p>
<p align="center">
  <img width="48%" alt="AfuseKt TV interface screenshot 3" src="https://github.com/user-attachments/assets/0c809fd2-eaa4-4e36-b149-a5d71dee9ccc">
  <img width="48%" alt="AfuseKt TV interface screenshot 4" src="https://github.com/user-attachments/assets/4292bb88-4a47-44c6-a5e3-f00cec42ae8e">
</p>

## Frequently asked questions

**Why can I see the poster but not play the video?** Artwork and descriptions are metadata, not playable sources. Check that the original file is still in your library and that the TV can access it.

**What if an in-app update fails?** Check the Android system ABI, then download the matching APK from Releases. The ARM label on older APKs is not enough to identify the right build.

## Download by platform

| Platform | Where to download |
| --- | --- |
| Android phone | [GitHub Releases](https://github.com/AttemptD/AfuseKt-release/releases) · [Latest APK](https://github.com/AttemptD/AfuseKt-release/releases/latest) |
| Android TV and TV boxes | [AfuseKt TV on GitHub](https://github.com/AttemptD/AfuseKtV-release) |
| Apple | [iPhone and iPad](https://apps.apple.com/app/afusekt/id6760249287?platform=iphone) · [Mac](https://apps.apple.com/app/afusekt/id6760249287?platform=mac) · [Apple TV](https://apps.apple.com/app/afusekt/id6760249287?platform=tv) |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9p3kjz64cjmz) · [GitHub](https://github.com/AttemptD/Afusekt-Desktop) |

Features and supported sources vary by platform. For an overview, see the [official website](https://www.afusekt.cn/AfuseKt/).

## Help and feedback

- **Setup:** [User guide (Chinese)](https://www.afusekt.cn/AfuseKt/InstructionsForUse/) · [Support center](https://www.afusekt.cn/AfuseKt/support/) · [AfuseKt for Android phones](https://github.com/AttemptD/AfuseKt-release)
- **Community and support:** [Official Telegram group](https://t.me/PayForAfusekt). For a bug report, include the app version, TV or box model, Android version, and steps to reproduce it. For playback issues, also include the player engine if known. Please don’t post passwords or access tokens.
- **Subscription:** [Purchase a subscription](https://c.fakamiao.top/shopDetail/aac86t)
