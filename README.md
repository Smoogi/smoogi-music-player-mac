# Smoogi's Music Player for Mac

### 📥 Download

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20for%20Mac-2ea44f?style=for-the-badge&logo=apple)](https://github.com/Smoogi/smoogi-music-player-mac/releases/latest)

Download the latest version from GitHub Releases. The Android app has its own page: [smoogi-music-player-android](https://github.com/Smoogi/smoogi-music-player-android).

A music player for the Mac that works fully offline. It plays the music files on your computer, from the folders you choose, and keeps everything it learns about them on the computer: no account, no cloud, no ads, no tracking.

## Highlights

- **Plays your files:** gapless playback, equalizer, fades, volume levelling, speed, A-B repeat, seeking, and sleep pause.
- **Smart Shuffle:** favorites, new songs, forgotten songs and a cooldown, each adjustable, with presets.
- **Queue tabs:** several queues at once, like browser tabs.
- **Your folders only:** the app scans only what you choose; fast search, also in Japanese.
- **Playlists and smart playlists** that fill themselves from rules; M3U import and export.
- **Lyrics:** from `.lrc` files, word by word when the file has word times.
- **Edit details and covers** without touching your files; optional online lookup.
- **Statistics, and four looks:** Material, Cyberpunk, Frutiger Aero and PC-94, with your own wallpaper.
- **Backup and restore**, also automatic. Backup files are the same format as on Android and Windows.
- **Made for the Mac:** a Playback menu, media keys and Now Playing, the window remembers its place, and the music pauses when the Mac sleeps.
- **Self-contained:** the audio engine is inside the app. Nothing else to install.

## Install and update

1. Open the newest release and download the `.dmg` (the `.zip` holds the same app; the `.sha256` file is only a checksum).
2. Drag **Smoogi Music Player** into Applications and open it.
3. The app is not signed by an Apple developer account, so macOS will not open it at first. **Right-click the app, choose Open, then Open again.** On macOS 15 or later: try to open it once, then go to System Settings > Privacy & Security and press **Open Anyway**. Do this only if you trust where the file came from.
4. Choose your music folder(s).

Needs a Mac with Apple Silicon (M1 or later) and macOS 12 or newer. Intel Macs are not supported.

**Updating:** from version 1.9.26 on, open Settings > App updates, press Check for updates, then Install and restart: the app downloads the new version from this page, checks it and replaces itself. You can also quit the app and replace it with the new one by hand. Your library, playlists and settings are kept: they live in `~/Library/Application Support/io.github.smoogi.musicplayer.mac`, outside the app.

## Privacy

- No account, no analytics, no ads, no trackers. The app looks nothing up on its own.
- The internet is used only for things you start yourself.
- Your music files are only read. Everything the app adds stays on your Mac.

Full details in the **[privacy policy](PRIVACY.md)**.

## Known issues

- Not every file type the Windows version plays is supported on the Mac: the bundled audio engine is a trimmed, audio-only build.
- Nothing is signed or notarized (see Install).

## Licence

Free to install and use for yourself; see [LICENSE.md](LICENSE.md). The open source software the app is built with is listed in the app under Settings > About > Open source licences.

## Problems and ideas

Open an issue on this page (the Issues tab) with what you did, what you expected and what happened, your Mac model, macOS version and the app version. Song titles are not needed.
