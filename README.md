<h1 align="center">⚡ Rapid Browser™: a neon Windows browser</h1>

<p align="center"><img src="docs/banner.png" alt="Rapid™: a neon browser for Windows, built with Rust and WebView2"></p>

<p align="center">
<img src="https://img.shields.io/badge/platform-Windows-0078D4" alt="Windows">
<img src="https://img.shields.io/badge/built%20with-Rust-ff8020" alt="Built with Rust">
<img src="https://img.shields.io/badge/engine-WebView2-ff3b3f" alt="WebView2">
<img src="https://img.shields.io/badge/version-0.1.6-a66bff" alt="Version 0.1.6">
</p>

<h3 align="center"><a href="../../releases/latest">⬇ Download Rapid</a></h3>
<p align="center"><i>Download to become Rapid!</i></p>

![Rapid's new tab page](docs/home-lava-dark.webp)

## Why switch?

- **Keeps what you typed:** refresh by accident and your text comes back. Passwords and card fields are never kept.
- **Watch part of a page:** checks a price or notice every 5, 10, 15 or 30 minutes while Rapid is open.
- **Scam guard:** warns about common lookalike addresses and fake login windows. It does not catch everything.
- **Tidy tabs:** moves old tabs to a Later shelf.
- **Your tools:** switch them on or off and pin your favourites.

![Skills and tools](docs/skills-dark.webp)

## Features

- **Ad and tracker blocker** built in
- **Encrypted DNS** with a choice of providers or your own server
- **Stealth mode** in a separate temporary profile
- **Three performance modes:** Less RAM, Normal (tabs sleep after 5, 7 or 10 minutes) and Hyper
- **Video tools:** see-through pop-out and an Enhance button that sharpens (not AI upscaling)
- **Screenshot tool, RAM meter and download manager** with pause and resume
- **One-click updates** from GitHub releases
- **Offline cat game** when the internet drops
- **Greeting with your name** on the new tab page
- **Backup and restore** for bookmarks, history, settings and open tabs
- **History page and panel** with search, date filter and export
- **Tab groups**, and drag a tab out into its own window
- **Chrome Web Store extensions**
- **Import** from Edge and Chrome
- **16 themes**, each in light and dark
- **11 languages:** English, العربية, Español, Français, 中文, 日本語, 한국어, Português, Русский, Українська, Deutsch

## Stealth mode

- Runs in a separate temporary profile, so cookies and site data don't carry into normal browsing or survive a restart.
- DNS always goes through encrypted Cloudflare.
- Ad blocking, strict tracking prevention, HTTPS and tracking-code removal are forced on. Autofill and password saving are off.
- Downloads aren't saved to download history. The files stay on your PC.
- Your normal session no longer fetches its tab icons.

Websites and your internet provider can still see you.

## Screenshots

| Light mode | Appearance |
|---|---|
| ![Light mode](docs/home-lava-light.webp) | ![Appearance settings](docs/appearance-dark.webp) |

### History
![History page](docs/history-dark.webp)

### Offline game
![Offline cat game](docs/offline-dark.webp)

### Performance
![Performance settings](docs/performance-dark.webp)

### All 16 themes
![All 16 themes](docs/themes.webp)

*Screenshots show sample data.*

## Install

1. Download `RapidSetup.exe` (64-bit, most PCs) or `RapidSetup-32bit.exe` from [Releases](../../releases/latest).
2. Run it. The installer isn't code-signed, so if Windows SmartScreen appears, choose **More info → Run anyway**.

### SHA-256 (version 0.1.5)

```
b58ffb3c771b5040b4995f09867bc2e0795fde5c99d41a3be556f99337c0245b  RapidSetup.exe
0d7a3c68bbd8fbec5dbf2258a5d7a0c06d077ada382f3bc8ea1d4b7d64ffc16e  RapidSetup-32bit.exe
```

## Build from source

You need [Rust](https://rustup.rs) on Windows.

```bat
cargo build --release
```

The app is written to `target\release\rapid-browser.exe`. To build the installer, install [Inno Setup](https://jrsoftware.org) and run `BUILD-INSTALLER.bat`.

## Author

Made by **[KILLER_EG](https://linktr.ee/killer_eg)** · [Links](https://linktr.ee/killer_eg) · [YouTube](https://youtube.com/@ikiller_eg) · [AIOSTEAMCS2](https://aiosteamcs2.vercel.app/) · killeregcorp@gmail.com

## License

Copyright © 2026 [KILLER_EG](https://linktr.ee/killer_eg). Released under the [MIT License](LICENSE).

Rapid™ and the Rapid logo are trademarks of [KILLER_EG](https://linktr.ee/killer_eg).
