# NexusM Desktop Client Changelog

# NexusM Desktop 0.92 (In progress)

Release date: 19 December 2026. Windows, Linux and macOS.

## New features

- **Audiobooks:** browse, search and listen to your audiobooks. The home page has an Audiobooks section, sorted by recent, title, author or category, and a Continue Listening row that resumes where you stopped.
- **Audiobook pages:** cover, author, narrator, series, description, progress, bookmarks and chapters, with Play or Resume, Start over, favourite and download.
- **Audiobook player:** skip back and forward, previous and next chapter, speed from 0.5x to 3x, sleep timer (minutes or end of chapter), bookmarks with titles and notes, and the next book in the series when one ends. Books made of several files play as one book. Your place and speed are saved on the server.
- **Original surround sound:** Dolby Digital, Dolby Digital Plus, Dolby Atmos and, on Windows and Linux, DTS and Dolby TrueHD tracks are now played from the original sound instead of being converted to stereo. With two speakers the app mixes the sound down itself.
- **Dolby Vision:** Dolby Vision videos keep their Dolby Vision data when the computer can play it.
- **Picture and styled subtitles:** PGS, VobSub, DVB and styled ASS subtitles now work. Windows and Linux draw them directly when the original file is played. Otherwise, and on macOS, the server burns them into the picture.
- **Google Cast:** send movies, episodes, music videos, songs and audiobooks to Google Cast TVs and speakers from Windows, Linux and macOS, and control them from the app.
- **AirPlay on macOS:** play on an Apple TV or AirPlay speaker from the video, music and audiobook players. The title, artist, cover and file details show on the Apple TV.
- **macOS media controls:** songs and audiobooks show in the macOS Now Playing controls, with play, pause, skip and jump.
- **Picture size:** new button in the video players to fit, zoom, stretch or show the original size. Your choice is remembered.
- **Video Details:** new information button in all video players. It shows the file details next to live playback details such as resolution, codec, bitrate and buffer.

## UI changes

- **Home page:** the section buttons (Home, Movies, TV Shows, Music, eBooks, Audiobooks, Internet TV) now have coloured icons matching the web UI and the mobile apps.
- **Music player:** the file type, frequency and bitrate of the song now show in the player.
- **Top bar:** new line icon for Music.
- **Settings:** the page now names your system: NexusM Desktop Client for Windows, Linux or macOS.
- **Translations:** all new texts are available in the app's 19 languages.

## Optimisations

- **Music videos start much faster:** videos with Opus sound now play directly instead of waiting 3 to 8 seconds for a sound conversion.
- **Less work for the server:** the app now tells the server which video and sound formats the computer can play, so fewer files are converted.
- **Conversions stop sooner:** changing the audio track or a burned in subtitle now stops the previous conversion on the server.

## Bug fixes

- **Linux:** videos could play with sound but without a picture.
- **macOS:** a video that had to be started a second time began from the start instead of your saved position.
- **eBooks:** the list could show in the wrong layout after using the Categories sort.
- **Arabic, Hebrew and Farsi:** icons were slightly off centre in their buttons.

Dolby Vision and original surround sound on macOS, burned in subtitles and casting of movies and episodes need the latest NexusM server.

-----------------------------------

# NexusM Desktop 0.91

Release date: 5 December 2026. Windows, Linux and macOS.

## New features

- **Downloads:** download movies, episodes, songs and music videos to your computer. Downloads keep running in the background, with a small progress panel in the corner.
- **More (⋯) menu** on detail pages, with the same entries as the NexusM web UI: edit or refresh metadata, import and export NFO, watch trailer, change the media type, download a whole season, remove from library and delete files. Editing and deleting are for admins only.
- **Metadata editor:** edit titles, year, genres, cast, ratings, overview and more, change the poster, and find the right title on TMDB (or Tenrai for anime).
- **Episode pages:** episodes now open their own page with Play, Download and more, instead of playing straight away.
- **Subtitles on macOS:** subtitles now show in the macOS video player, using your subtitle size, colour, background and outline settings.
- **More subtitles:** subtitles uploaded through the web UI now appear in the subtitle list.
- **Default subtitle language:** your preferred subtitle language from Settings is switched on automatically when a video starts. All other available languages stay in the list.
- **Debian package:** a new .deb package for Debian, Ubuntu and Linux Mint. It adds a menu entry and installs the needed libraries automatically.

## UI changes

- **Movie, TV show, documentary and anime pages:** new design matching the web UI, with a full backdrop, quality badges, genre pills, crew photos, a media info bar and an audio track picker. Series pages show season and episode counts, library completeness and the next episode to watch.
- **Home carousel:** year, running time, rating and quality now show as badges under the title.
- **Video, music video, Internet TV and downloaded video players:** new look with line icons, round buttons, a large play button in your theme colour and a thinner seek bar.
- **Downloaded videos:** new back 10 s and forward 30 s buttons.
- **Music player:** same new look, with a round close button and the album or playlist name at the top.
- **Emerald theme:** button text on green is now black for better readability.

## Bug fixes

- **Linux:** videos, music and Internet TV channels could stop playing after the first one on systems using a comma as decimal separator (Belgian, German, French and similar regional settings).
- **Downloaded videos:** videos of an hour or more showed the wrong length (a 1:29:24 film showed as 29:24).

-----------------------------------

- **Version:** 0.9.0 (previous release: 0.8.0)
- **Work done:** 2 and 3 December 2026
- **Platforms:** Windows, Linux, macOS

## Highlights

- Ebooks and comics now open inside the app, online and offline.
- Ebooks and comics can be downloaded.
- Search works.
- The app is fully translated into 19 languages, with right-to-left layout for Arabic, Hebrew and Farsi.
- The Home carousel and the movie and TV show pages show the whole backdrop picture.
- The zoom set on Home now applies to every page.
- Scrolling is smoother.
- Several login and Mac playback problems are fixed.

## Home page

- **Carousel:** it has a new layout that matches the NexusM server.
  - The whole picture shows, and its edge fades into a dark, blurred copy of itself.
  - It shows up to 30 Continue Watching titles and changes every 5 seconds.
  - Resume plays the title. Details opens its page.
  - It shows a progress bar and the time left.
  - If nothing is in progress, it shows the 20 latest additions.
- **Top bar:** it now sits above the carousel, so it no longer covers the picture.
- **Progress:** the carousel and the Continue Watching row update when you return to Home.

## Browsing

- **Top Rated:** it now checks the whole library and shows titles rated 7.0 or higher. Each TV show appears once.
- **Lucky Dip:** it now opens one random movie or TV show.
- **Browse by Genre:** each genre has its own heading and row. Each title appears once, under its first genre.
- **Browse by Decade:** each TV show appears once.
- **New Additions:** each TV show appears once. Click it to see all its episodes.

## Search

- The Search button had no action. It now opens a search page with results as you type.
- It finds movies, TV shows, anime, documentaries, actors, artists, albums, songs, music videos and ebooks.
- Your last search is still there when you open Search again.

## Movie, TV show and documentary pages

- The whole backdrop picture shows, with nothing cut off.
- Text is brighter, and larger on the TV show and documentary pages.
- The Home button no longer covers the picture.

## Zoom

- Every page now follows the zoom set on Home, including Settings, Search, albums, playlists, ebooks and offline pages.
- The lyrics, "Add to playlist" and equalizer pop-ups follow it too.

## Speed and scrolling

- Graphics memory for images was raised from about 28 MB to 256 MB.
- Pictures are shrunk to the size they are shown at.
- The picture cache is limited to 384 MB.
- The carousel pauses when it is out of view.
- Mouse wheel scrolling was rewritten. It no longer jumps after you drag the scrollbar or click a letter in the A-Z list.

## Music player

- The rating button shows one clear star instead of five tiny ones.
- The progress bar uses the theme color.
- **Lyrics:** if the server has none, the app searches lrclib.net by itself. It saves what it finds to the server.
- Lyrics can be selected and copied.

## Ebooks and comics (new)

- **In-app reader:** it uses Foliate and pdf.js, like the Web UI.
- **Book formats:** EPUB, KEPUB, MOBI, AZW, AZW3, FB2, FBZ and PDF.
- **Comic formats:** CBZ, CBR and CB7 (CB7 is new).
- **Book tools:** contents, bookmarks, highlights, notes, themes, fonts, text size, line spacing and margins.
- **PDF tools:** the pdf.js toolbar and dark pages.
- **Online:** your place, notes and reading settings are saved on the server and shared with the Web UI.
- **Download:** there is a button on the ebook page and in the comic reader. It shows the progress and where the file was saved.
- **Offline mode:** books and comics open inside the app. Your place is saved on that computer, and so are book notes and settings.
- **Open in another app:** it no longer fails when a download takes more than 10 seconds.

## Languages

- All 19 languages are fully translated: English, French, German, Spanish, Portuguese, Italian, Dutch, Swedish, Polish, Russian, Turkish, Chinese, Japanese, Korean, Indonesian, Hindi, Arabic, Hebrew and Farsi.
- **Right-to-left layout:** it turns on by itself for Arabic, Hebrew and Farsi. Video, pictures and play controls are not flipped.
- Changing the language updates the app right away, with no restart.

## macOS

- **Music:** the end of a song could be reported several times, which could skip songs. This is fixed.
- **Full screen:** controls now hide after 5 seconds and come back when you move the mouse.
- **MKV with AV1 video:** if the Mac cannot open it, the app asks the server to convert it.
- **OGG and Opus songs, and HQ/MQ/LQ quality:** the app now asks for MP3, because the Mac player cannot handle the end of OGG and Opus files.
- **Errors:** a message now appears when a file cannot be played.
- **Network permission:** the app contacts the network when it opens, so macOS can ask for permission right away. If access is blocked, the app explains which setting to turn on.
- **Settings:** they are now saved in `~/Library/Application Support/NexusM`.

## Linux

- `install-libmpv.sh` now installs three packages: `libmpv` (video and music), WebKitGTK 4.1 (ebooks) and `libsecret-tools` (staying signed in).
- It installs only what is missing, keeps going if one package fails, and says what works at the end.
- Alpine Linux was removed from the script, because this build is not made for it.
- The app file in the download is now marked as runnable.

## Known limits

- **macOS:** the equalizer, subtitles picked in the app and offline MKV files do not work.
- **macOS:** the app is not approved by Apple yet, so users must click **Open Anyway** in **System Settings > Privacy & Security**.
- **Windows:** the app has no paid certificate, so Windows may show a warning.
- **Windows:** the ebook reader needs Microsoft Edge WebView2, which is normally already on Windows 11.
- **Search:** movies and shows cannot be found by genre or description.
