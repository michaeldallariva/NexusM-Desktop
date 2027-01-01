# NexusM Desktop

The desktop client for [NexusM](https://nexusm.org), the self-hosted media server. Browse and play your NexusM library on Windows, Linux and macOS: movies, TV shows, anime, documentaries, music, music videos, audiobooks, ebooks and Internet TV.

<img width="1639" height="960" alt="Screenshot 2027-01-01 190456" src="https://github.com/user-attachments/assets/65e87f78-567f-4375-a824-dbcb47fb32a7" />
<img width="1489" height="655" alt="Screenshot 2027-01-01 190406" src="https://github.com/user-attachments/assets/d57597f2-e38f-4995-b487-f86d64a65469" />
<img width="1776" height="994" alt="Screenshot 2027-01-01 190329" src="https://github.com/user-attachments/assets/e25b316d-ce79-4567-9137-dd809788f8c3" />
<img width="1755" height="977" alt="Screenshot 2027-01-01 190201" src="https://github.com/user-attachments/assets/fbc7c392-0036-4793-bc92-df0c94fc2409" />
<img width="1625" height="952" alt="Screenshot 2027-01-01 190714" src="https://github.com/user-attachments/assets/e4bb9b33-9830-49ac-b5b0-c08dcaf571a9" />
<img width="1646" height="950" alt="Screenshot 2027-01-01 190629" src="https://github.com/user-attachments/assets/5a99eb31-b1ee-436a-934e-b19e5b7820c4" />
<img width="1619" height="956" alt="Screenshot 2027-01-01 190557" src="https://github.com/user-attachments/assets/acf8f5be-7efe-4eb0-b4d7-b4f2cb93ba8a" />

## Features

### Video

- **Playback:** the original file plays directly when the computer supports it, otherwise the server converts it. Maximum bitrate and codec can be set.
- **Dolby Vision and surround sound:** Dolby Vision where the computer supports it. Dolby Digital, Dolby Digital Plus and Dolby Atmos tracks play from the original sound, and on Windows and Linux also DTS and Dolby TrueHD.
- **Audio tracks:** pick the track while you watch, set a preferred language, and adjust the audio sync (Windows and Linux).
- **Subtitles:** text, styled and picture subtitles, a preferred language, online search (needs an OpenSubtitles or SubDL key on the server), timing, and style: size, position, colour, background and edge.
- **Getting around:** chapters, Skip Intro and Skip Recap when the file marks them, preview pictures on the seek bar, and previous and next episode.
- **Picture size:** fit, zoom, stretch or original.
- **RTX Video Super Resolution:** sharper low-resolution videos on Windows with an NVIDIA RTX graphics card.
- **Video details:** resolution, codec, bitrate and buffer during playback.

### Movies and shows

- **Sections:** Movies, TV Shows, Anime, Documentaries and Music Videos, with Continue Watching and resume where you left off.
- **Browse:** watchlist, favourites, top rated, new additions, collections, genres, decades and Lucky Dip for a random title.
- **Title pages:** cast and crew, actor pages, trailers, quality badges, season tabs, star ratings and watched marks.
- **Search:** movies, shows, actors, artists, albums, songs, music videos and ebooks, with results as you type.

### Music

- **Library:** albums, songs, artists and playlists, with several ways to sort, including Hi-Res / Lossless first.
- **Artist pages:** photo, biography, social links, albums and songs.
- **Auto playlists:** most played, favourites, by decade and by genre.
- **Player:** queue, shuffle, repeat, lyrics, ratings, favourites and streaming quality.
- **13 player skins,** such as a jukebox, a record player, a fireplace or a canyon with a waterfall.
- **Equalizer:** 10 bands with presets. On macOS it works for songs, not for videos.

### Audiobooks, ebooks and comics

- **Audiobooks:** chapters, bookmarks with notes, speed from 0.5x to 3x, sleep timer and the next book in the series.
- **Built-in reader:** EPUB, KEPUB, MOBI, AZW, AZW3, FB2, FBZ and PDF, and CBZ, CBR and CB7 comics. Books have bookmarks, highlights, notes, themes and fonts.

### Internet TV

- **Channels:** search, filters by country, category and language, and favourites.
- **Recording:** save what you watch as a video file.
- **Channel management:** administrators can add, edit and delete channels.

### Casting

- **Google Cast** on Windows, Linux and macOS, for movies, episodes, music videos, songs and audiobooks.
- **AirPlay** and the Now Playing media controls on macOS.

### Downloads and offline mode

- **Downloads:** movies, episodes, whole seasons, songs, music videos, ebooks and audiobooks, managed on one page.
- **Offline library:** your downloads and your own folders as a full media library without a server, with covers, search, playlists, favourites, artist details and resume.
- **Open with NexusM:** open video and music files from the file manager.

### Administration

- **Metadata:** edit details and posters, find the right title, refresh from TMDB, change the media type, and import and export NFO files.
- **Library:** remove titles or delete their files.
- **Server:** restart it or shut it down from the app.

### The app

- **Connection:** finds servers on your network and connects to the last one by itself.
- **Profiles:** choose who is watching, with PIN and the option to stay signed in.
- **25 languages,** including right-to-left layout for Arabic, Hebrew and Farsi.
- **Themes:** six accent colours and an adjustable UI size.

## Download

Get the latest release from [nexusm.org](https://nexusm.org/download/) or from the [releases on GitHub](https://github.com/michaeldallariva/NexusM-Desktop/releases). What is new: [changelog.md](changelog.md).

| Platform | Package |
|---|---|
| Windows 10/11 (x64) | Zip with a single .exe |
| Linux (x64) | .deb for Debian, Ubuntu and Linux Mint, or a tar.gz for other distributions |
| macOS (Apple silicon, M1 or newer) | .dmg, signed and notarized by Apple |

On macOS, open the .dmg and drag NexusM onto Applications.

A NexusM server is required for streaming. On Linux, the tar.gz needs libmpv, WebKitGTK 4.1 and secret-tool (run the included `install-libmpv.sh`); the .deb installs them automatically.

## Status

**Beta (version 0.96).** The app is in daily use on all three platforms, but expect rough edges.

- The Windows build is not code-signed yet, so Windows SmartScreen may warn on first launch.
- Version 0.96 is available for Windows, Linux and macOS.
- In offline mode, the app connects to network shares itself on Windows. On Linux and macOS, connect the share in the system first, then add it as a folder.

## Plans

- Code signing for Windows.
- In-app update notifications.
- Built-in network share access on Linux and macOS in offline mode.

## Built with

[.NET](https://dotnet.microsoft.com), [Avalonia UI](https://avaloniaui.net), [libmpv](https://mpv.io), [FFmpeg](https://ffmpeg.org), [foliate-js](https://github.com/johnfactotum/foliate-js) and [pdf.js](https://mozilla.github.io/pdf.js/). Third-party licences are listed in [nexusm-desktop_client_licenses.md](nexusm-desktop_client_licenses.md).
