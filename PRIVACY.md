# Privacy policy: Smoogi's Music Player for Mac

Last updated: 6 December 2026

**In short:** the app has no accounts, no analytics, no crash reporting, no advertising and no trackers, and the developer receives nothing from it. Playing music and managing your library work fully offline. The app uses the internet only for features you start yourself.

## What the app stores, and where

Everything the app learns or you create is stored in its own folder, `~/Library/Application Support/io.github.smoogi.musicplayer.mac`, and in the app's preferences (the window's place):

- the list of your songs and what it read from them (titles, artists, albums, covers, lengths),
- your playlists, favorites, hidden songs, play history and counts,
- your edits to song details, covers you chose or downloaded, and results of lookups you applied,
- lyrics you added to a song,
- your settings, and any keys you pasted for optional sources.

Your music files are only read while playing, scanning and looking up. The app also reads a lyrics file (`.lrc`) that sits next to a song, in the folders you chose, and never changes it. Edits to song details are kept in the app's own folder; they are not written into your audio files. The one exception is deleting: if you choose **Delete** on a song, the app asks you first and then moves the file to the Trash through Finder (the first time, macOS asks whether the app may control Finder).

The app does not upload its data anywhere.

## What stays when you delete the app

Moving the app to the Trash does not remove its folder in Application Support (your library, playlists, history, settings and pasted keys), your music files, your backup files or exported playlists. Delete those yourself if you no longer want them.

## What the app asks macOS for

- **Access to the folders you choose** with the system folder picker. It scans only those folders. If you choose a folder for automatic backups, the app writes there.
- **Control of Finder**, only when you delete a song to the Trash.
- **Media keys and Now Playing:** while a song plays, macOS shows its title, artist and cover in Control Center and to any connected device such as Bluetooth headphones.

## When the app uses the internet

Only when you start it, by pressing a button. Nothing is sent at start-up, and the app makes no requests while it is closed.

| What you start | Where the request goes | What is sent |
|---|---|---|
| Search online / Batch lookup | musicbrainz.org, and coverartarchive.org for covers (which may forward the picture request to the Internet Archive, archive.org) | the title, artist and album of the song(s) you look up; for covers, the id of the matched release |
| Ask other sources, or Test, on a source you switched on | query.wikidata.org, ws.audioscrobbler.com (Last.fm), api.discogs.com (Discogs), www.theaudiodb.com (TheAudioDB) | the artist and title of the song; for Last.fm and Discogs the key you pasted, and for TheAudioDB your key if you pasted one, otherwise its public test key |
| Find lyrics online, after you switched it on, then Search | lrclib.net | the title and artist of the song as shown on that page, the album if you typed one, and the app's name and version in the request header; no key and no account |
| The Online page, after you switched it on in Settings and chose a yt-dlp file | the web addresses you open there, through yt-dlp (a program you download yourself; it is not part of the app), and the sites that serve the audio | the address you open, and what yt-dlp and the player send to that site as any browser would. The app checks the site's certificate against the roots macOS ships |
| Check for updates, Privacy policy, Support | github.com or ko-fi.com, in your browser | nothing from the app: it only opens the page, and that site's own policy applies there |

Lyrics found online are contributed by the users of lrclib.net and may be protected by copyright. The app keeps one only if you tap **Use these lyrics**; a search alone stores nothing.

Like any web request, these reach the service together with technical information such as your IP address and the app's name in the request header, and the service may log them under its own privacy policy. The app does not collect or store those addresses, and the developer does not receive or see these requests.

Keys you paste for Last.fm, Discogs or TheAudioDB are stored as plain text in the app's own folder (not encrypted, and not included in backup files). The app does not write them to logs.

## Backups

**Backup & Restore** writes a file where you choose (or, with **Automatic backups**, into the folder you chose). The file is yours and the app does not upload it. It holds your playlists, favorites, play history, edits and settings, and cover pictures if you include them; it does not hold your music files or your pasted keys.

## Children

The app has no accounts, no social features and collects no data, so it collects no data from children either.

## Changes and contact

If this changes, the new text is published here with a new date. Questions or problems: open an issue on this page (the Issues tab). Please do not post personal information or keys there.
