# NexusM Desktop

The desktop client for [NexusM](https://nexusm.org), the self-hosted media server. Browse and play your NexusM library on Windows, Linux and macOS: movies, TV shows, anime, documentaries, music, music videos, audiobooks, ebooks and Internet TV.

## Features

- **Video:** direct play or server transcoding, audio track and subtitle selection with timing adjustment, surround sound, Dolby Vision where the computer supports it, and resume where you left off.
- **Movies and shows:** season tabs, ratings, favourites, watchlist and watched marks.
- **Music:** albums, artists, playlists, auto playlists (most played, favourites, decades, genres), lyrics, ratings and favourites.
- **Audiobooks:** chapters, bookmarks, playback speed and a sleep timer.
- **Ebooks and comics:** built-in reader for EPUB, PDF and comic files.
- **Internet TV:** search, filters, favourites and live playback.
- **Casting:** Google Cast on all platforms, and AirPlay on macOS.
- **Library management:** edit metadata, refresh from TMDB, change media types, import and export NFO files (admins).
- **Downloads:** save movies, episodes, whole seasons, songs, music videos, ebooks and audiobooks for offline use, and manage them on one page.
- **Offline mode:** a full media library for your downloads and local folders, with playlists, favourites and artist details, without a server.
- **Equalizer:** 10 bands, on Windows and Linux.
- **19 languages,** including right-to-left layout for Arabic, Hebrew and Farsi.
- **Themes:** six accent colours and an adjustable UI size.

## Download

Get the latest release from [nexusm.org](https://nexusm.org/download/).

| Platform | Package |
|---|---|
| Windows 10/11 (x64) | Zip with a single .exe |
| Linux (x64) | .deb for Debian, Ubuntu and Linux Mint, or a tar.gz for other distributions |
| macOS (Apple silicon, M1 or newer) | .dmg, signed and notarized by Apple |

On macOS, open the .dmg and drag NexusM onto Applications.

A NexusM server is required for streaming. On Linux, the tar.gz needs libmpv, WebKitGTK 4.1 and secret-tool (run the included `install-libmpv.sh`); the .deb installs them automatically.

## Status

**Beta (version 0.93).** The app is in daily use on all three platforms, but expect rough edges.

- The Windows build is not code-signed yet, so Windows SmartScreen may warn on first launch.
- Version 0.93 is available for macOS. The Windows and Linux packages will follow, until then they are at 0.92.
- The equalizer is not available on macOS yet.
- In offline mode, the app connects to network shares itself on Windows. On Linux and macOS, connect the share in the system first, then add it as a folder.

## Plans

- Code signing for Windows.
- In-app update notifications.
- Smoother browsing and scrolling on large libraries.
- Equalizer on macOS.
- Built-in network share access on Linux and macOS in offline mode.

## Built with

[.NET](https://dotnet.microsoft.com), [Avalonia UI](https://avaloniaui.net), [libmpv](https://mpv.io), [FFmpeg](https://ffmpeg.org), [foliate-js](https://github.com/johnfactotum/foliate-js) and [pdf.js](https://mozilla.github.io/pdf.js/). Third-party licences are listed in [nexusm-desktop_client_licenses.md](nexusm-desktop_client_licenses.md).
