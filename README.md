# NexusM Desktop

The desktop client for [NexusM](https://nexusm.org), the self-hosted media server. Browse and play your NexusM library on Windows, Linux and macOS: movies, TV shows, anime, documentaries, music, music videos, Internet TV and ebooks.

## Features

- **Video:** direct play or server transcoding, audio track and subtitle selection, 10-band equalizer, resume where you left off.
- **Music:** albums, artists, playlists, auto playlists (most played, favourites, decades, genres), lyrics, ratings and favourites.
- **Ebooks and comics:** built-in reader for EPUB, PDF and comic files.
- **Internet TV:** channel browsing, favourites and live playback.
- **Library management:** edit metadata, refresh from TMDB, change media types, import and export NFO files (admins).
- **Downloads:** save movies, episodes, songs and music videos for offline playback.
- **Offline mode:** play local files without a server (and network shares on Windows).
- **19 languages,** including right-to-left layout for Arabic, Hebrew and Farsi.
- **Themes:** six accent colours and an adjustable UI size.

## Download

Get the latest release from [nexusm.org](https://nexusm.org/download/).

| Platform | Package |
|---|---|
| Windows 10/11 (x64) | Zip with a single .exe |
| Linux (x64) | .deb for Debian, Ubuntu and Linux Mint, or a tar.gz for other distributions |
| macOS (Apple Silicon) | Zipped .app |

A NexusM server is required for streaming. On Linux, the tar.gz needs libmpv, WebKitGTK 4.1 and secret-tool (run the included `install-libmpv.sh`); the .deb installs them automatically.

## Status

**Beta (version 0.91).** The app is in daily use on all three platforms, but expect rough edges.

- The Windows build is not code-signed yet, so Windows SmartScreen may warn on first launch.
- The macOS build is not notarized yet: right-click the app and choose Open the first time.
- On macOS, playback uses Apple's AVPlayer, so the equalizer and offline MKV playback are not available there yet.

## Plans

- Code signing for Windows and notarization for macOS.
- In-app update notifications.
- Smoother browsing and scrolling on large libraries.
- Equalizer and offline MKV playback on macOS.
- Network share access on Linux and macOS in offline mode.

## Built with

[.NET](https://dotnet.microsoft.com), [Avalonia UI](https://avaloniaui.net), [libmpv](https://mpv.io), [foliate-js](https://github.com/johnfactotum/foliate-js) and [pdf.js](https://mozilla.github.io/pdf.js/). Third-party licences are listed in [nexusm-desktop_client_licenses.md](nexusm-desktop_client_licenses.md).

<img width="1846" height="1232" alt="image" src="https://github.com/user-attachments/assets/89dcf790-81fd-405b-8872-7bb64cdbdb43" />
