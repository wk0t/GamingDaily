<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="Gaming Daily — Ad-free daily video-game magazine" src="docs/assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Release](https://img.shields.io/github/v/release/wk0t/GamingDaily?style=flat-square&labelColor=0d1117&color=f43f5e)](https://github.com/wk0t/GamingDaily/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Win%20%C2%B7%20Android%20%C2%B7%20Linux%20%C2%B7%20iOS-0d1117?style=flat-square&labelColor=0d1117&color=fb923c)](#install)
[![Sources](https://img.shields.io/badge/RSS%20outlets-29-0d1117?style=flat-square&labelColor=0d1117&color=38bdf8)](#sources)
[![Languages](https://img.shields.io/badge/UI-EN%20%2F%20FR-0d1117?style=flat-square&labelColor=0d1117&color=a78bfa)](#features)
[![License: MIT](https://img.shields.io/badge/license-MIT-0d1117?style=flat-square&labelColor=0d1117&color=22c55e)](LICENSE)

<p>
  <a href="#preview">Preview</a> &nbsp;&middot;&nbsp;
  <a href="#features">Features</a> &nbsp;&middot;&nbsp;
  <a href="#install">Install</a> &nbsp;&middot;&nbsp;
  <a href="#updates">Updates</a> &nbsp;&middot;&nbsp;
  <a href="#build-it-yourself">Build</a> &nbsp;&middot;&nbsp;
  <a href="#structure">Structure</a> &nbsp;&middot;&nbsp;
  <a href="#privacy">Privacy</a> &nbsp;&middot;&nbsp;
  <a href="#sources">Sources</a>
</p>

</div>

---

A daily **100% video-game magazine** covering news, consoles, PC, modding &amp; retro, and esports — on **Windows, Android, Linux, and iPhone**.

The app pulls articles from **29 outlets** (French and English) through their public RSS feeds, strips ads, translates non-English stories into your selected language, and renders each article in full inside a shared editorial *"morning wire"* UI. **No account, no ads, no server.**

## Preview

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshot-light.png">
  <img alt="Gaming Daily editorial reader preview" src="docs/screenshot.png" width="100%">
</picture>

<details>
<summary><strong>Compare Dark &amp; Light themes side by side</strong></summary>

<br/>

| Dark Theme | Light Theme |
| :---: | :---: |
| ![Gaming Daily dark theme](docs/screenshot.png) | ![Gaming Daily light theme](docs/screenshot-light.png) |

</details>

<sub>Screenshots use sample articles.</sub>

## Features

| Area | Highlights |
| :--- | :--- |
| **Built-in Reader** | Full article text extracted from the original page, ad-free, reformatted with a direct link back to the source |
| **Bilingual EN / FR** | Language picker in Settings (UI, dates, notifications, TTS, tips, quiz, and glossary) + on-the-fly translation |
| **Five Categories** | `News` &middot; `Consoles` &middot; `PC` &middot; `Modding & Retro` &middot; `Esports` |
| **Discovery &amp; Signals** | **Hype of the day** (Nintendo Direct, State of Play, buyouts, delays, leaks), **tracked topics** floated &amp; highlighted, cross-outlet duplicate clustering |
| **Reading Comfort** | Search, offline favorites, read stories dimmed, estimated reading time, 7-day archives, light &amp; dark themes |
| **Interactive &amp; Audio** | Short top-of-article summary (TL;DR), tap-to-define gaming glossary, quiz of the day, **podcast mode** &amp; text-to-speech |

## Install

Grab the files from the [**latest release**](https://github.com/wk0t/GamingDaily/releases/latest):

| Platform | File | Notes |
| :--- | :--- | :--- |
| **Windows** | `GamingDaily.exe` | Opens today's magazine in your browser. Optional FR edition: `powershell -File GamingDaily.ps1 -Lang fr`. Unsigned (SmartScreen &rarr; *More info* &rarr; *Run anyway*). Autostart at 8 AM: `enable-autostart.ps1` (`disable-autostart.ps1` to remove). |
| **Android** | `GamingDaily.apk` | Android 7.0+. Allow installation from this source when prompted. |
| **Linux** | `GamingDaily-x86_64.AppImage` | `chmod +x GamingDaily-x86_64.AppImage && ./GamingDaily-x86_64.AppImage` |
| **iPhone (iOS)** | `GamingDaily-unsigned.ipa` | **Unsigned**, untested on physical hardware. Re-sign with your Apple ID via [AltStore](https://altstore.io) or [Sideloadly](https://sideloadly.io) (free Apple ID expires every 7 days). |

## Updates

At startup, the app compares its version against this repository's latest release tag and displays a banner when a newer release is available:

- **Android**: downloads the APK and launches the system installer on confirmation.
- **Windows, Linux, iPhone**: opens the GitHub Releases page (nothing is downloaded automatically).

## Build It Yourself

| Target | Toolchain |
| :--- | :--- |
| **Windows** | PowerShell 5.1 and .NET Framework (preinstalled on Windows) |
| **Android** | JDK 17, Android SDK `build-tools 34`, platform `android-34` *(no Gradle)* |
| **Linux** | Node 20 and `electron-builder` |
| **iPhone** | macOS, Xcode 16, XcodeGen |

```powershell
# Windows: embeds the PowerShell engine into GamingDaily.exe
./build_exe.ps1

# Android: aapt, javac, d8, zipalign, apksigner (no Gradle)
cd android
./build_apk.ps1
```

```bash
# Linux
cd linux && npm install && npm run dist

# iPhone (macOS)
cd ios && cp ../android/assets/index.html GamingDaily/index.html && cp -r ../android/assets/fonts GamingDaily/fonts && xcodegen generate
```

Linux and iOS artifacts are also built via GitHub Actions (`.github/workflows/build.yml`).

> [!IMPORTANT]
> The first Android build generates `android/gamingdaily.jks` (excluded via `.gitignore`). Keep this key safe: Android rejects updates signed with a different key.

## Structure

```text
GamingDaily.ps1                               PC engine: fetch feeds, extract, translate, build page
build_exe.ps1                                 Packages GamingDaily.exe
enable-autostart.ps1 / disable-autostart.ps1  Windows scheduled daily launch (8:00 AM)
android/                                      Shared UI (assets/index.html) + native Java bridge
linux/                                        Electron wrapper reusing the shared UI
ios/                                          WKWebView wrapper reusing the shared UI
docs/                                         Screenshots and README visual assets
```

A single web template (`android/assets/index.html`, with embedded fonts in `android/assets/fonts/`) powers **all four platforms**. Each target adds a thin native bridge for CORS-free HTTP, text-to-speech, sharing, and update checks. See [`CHANGELOG.md`](CHANGELOG.md) for version history.

## Privacy

No server, no account, no analytics. Favorites, read history, and settings stay strictly on your device. Outgoing connections are limited to the outlets' public RSS feeds, Google's free translation endpoint for non-English stories, and this repository's GitHub Releases API.

## Sources

<details>
<summary><strong>View all 29 RSS outlets</strong></summary>

<br/>

jeuxvideo.com, Gamekult, ActuGaming, Gameblog, JVFrance, IndieMag, NoFrag, PlayStation Blog, Xbox Wire, Nintendo-Town, XboxSquad, Gamergen, Frandroid Gaming, IGN, GameSpot, Eurogamer, Kotaku, Polygon, VGC, Destructoid, Insider Gaming, PC Gamer, Rock Paper Shotgun, Push Square, Nintendo Life, Pure Xbox, Wololo, Time Extension, RetroRGB.

</details>

Every story links back to its original outlet. Texts, images, and trademarks belong to their respective owners. Personal project, not affiliated with these outlets.

## License

[MIT](LICENSE). Article content is not covered by this license.
