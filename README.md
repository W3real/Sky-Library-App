![Sky Library Store](docs/store.png)

# Sky Library

A desktop app built for your Steam game library. Games, store, movie/TV show player, profile, Steam Workshop, Online Fix, and a built-in speed test — all in one place.

## Download

**Latest version (v2.1.93):** https://github.com/W3real/Sky-Library-App/releases/latest

Download `Sky-Library-Setup-2.1.93.exe` from the Releases page. (Because of GitHub's file size limits, the installer is kept inside the Release rather than in the repository.)

Alternatively, you can download the latest version with PowerShell:

```powershell
./download.ps1
```

## Installation

1. Download the setup file.
2. Double-click it and complete the setup wizard. You'll be asked to choose a language and installation folder.
3. Open the app using the **Sky Library** shortcut on your desktop.

To uninstall: use the **Sky Library Uninstall** shortcut in the Start menu, or go to Windows Settings → Apps.

## Features

- **Discover:** featured games, recently added titles, a 5,320-game Steam catalog, movies/TV shows/anime.
- **Store:** all genres (games / DLC & packages / software & tools), live search, trailers, and screenshots; covers are served from the correct CDN path through VDS.
- **My Games / Game Manager:** installed Steam games, adding games to Steam, adding DLCs individually or in bulk, Online Fix status.
- **Steam Workshop:** lists subscribed items; downloads items and integrates them into the game folder.
- **Online Fix:** fetches archives directly from online-fix.me, backs up your game files, and installs them into the game folder. Files are not stored on VDS.
- **Cinema:** movies and TV shows play inside the app; no external player required.
- **Profile:** avatar upload, level/XP, notes, ratings, collections, backup and restore.
- **Speed test:** powered by Cloudflare.
- **6 languages:** English, Türkçe, Deutsch, Русский, Français, العربية (with RTL support).

## Requirements

- Windows 10/11 (64-bit).
- Steam must be installed; games are read from your Steam library.
- Covers, videos, and descriptions come from the Steam Store API; an internet connection is required.

## Sign In

A login screen appears on first launch. You can create a local account or continue as a guest.
