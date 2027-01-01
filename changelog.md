# NexusM Desktop Client Changelog

# NexusM Desktop 0.96

Release date: 01-Jan-2026

## New features

- **Connects by itself:** the app now connects to your last server when it starts, and you only choose your profile. If the server does not answer within 5 seconds, or you press Cancel, you get the list of servers.
- **Music player skins:** the palette button at the top right changes the look of the music player: night drive, green LCD screen, frequency bars, a spinning record with the cover on it, a fireplace with a living fire, where the buttons fade away after 6 seconds and only the name of the song stays, a flight over the earth with a waving red cape, a jukebox, a canyon with a waterfall, a solar eclipse, a waterfall in the moonlight, a hip-hop portrait, or a rugged music player. On the jukebox the labels show your songs, a click on one plays it, and the record is changed for each new song. The rugged player is worked on the device itself: keys that sink in, a volume knob to turn, and a display with the frequencies, the queue, the lyrics in time with the song, the equalizer and your playlists. Without a graphics chip, the cape, the jukebox and the three landscapes are still pictures. The app remembers your choice, and it also works for the songs on your computer.
- **Subtitle style in the player:** the subtitle menu now has a Subtitle style page, as in the Android app. Change the size, position, colour, background and edge of the subtitles while you watch and see the result at once. Your choice is kept for every video, online and offline. These options are no longer on the Settings page.
- **Documentaries:** the home page has a Documentaries button next to TV Shows when your server has documentaries, with the same sorting as the other sections.
- **Six more languages:** Romanian, Ukrainian, Vietnamese, Thai, Brazilian Portuguese and Traditional Chinese. The app now has 25 languages, the same as the Android app. Romanian, Vietnamese and Thai can also be chosen as the preferred sound and subtitle language.
- **Manage Internet TV channels:** administrators can add, edit and delete channels in the app, including the logo. The + button next to the filters adds one; the three dots below a channel, or a right click, edit or delete it.

## UI changes

- **Home banner:** now features the latest movies, TV shows and documentaries in turn, as in the mobile and TV apps. What you are watching stays in the Continue Watching row right below it. The banner is now only on the home page: Movies, TV Shows, Music and the other sections start with their own content.
- **Glass menu bars:** the sections and the icons at the top of the home page now sit in semi-transparent rounded bars, as in the mobile and TV apps, with the colours of the banner showing through.
- **Internet TV tiles:** each channel now sits on a background in the colours of its logo, as in the Android app. The heart is below the tile, so nothing covers the logo, and channels without a logo show their name.
- **Signing out:** the last icon at the top of the home page now says what it does and asks before it signs you out.
- **Settings:** a new page with a menu on the left. The settings are grouped into sections such as Appearance, Video Playback, Subtitles, Server and About, in the colours of your theme. In small windows the menu shows only its icons.
- **Banner rests:** the home banner stops changing after 3 minutes without mouse, touch or keyboard, so the app does no needless work when nobody is there. It goes on as soon as you are back.
- **Subtitle menu:** a new look in the video player and for downloads. The chosen subtitle is highlighted in white, and each one shows where it comes from and its format, such as SRT, ASS or PGS.
- **Audio track menu:** the same new look as the subtitle menu. The track you hear is highlighted in white, and each one shows its channels and format, such as Dolby Digital.
- **One look for all menus:** picture size, casting, chapters, volume, playlists, lyrics, rating, audiobook speed and sleep timer, the menus of the home page and the three-dot menus now match. The sort menu also shows which order is in use.
- **Preview pictures when skipping:** the 10 seconds back and 30 seconds forward buttons now also show a small picture of the place the video goes to.
- **Preview pictures being made:** while the server is still making the pictures of a video, the seek bar shows that they are on their way. They appear by themselves as soon as they are ready.

## Bug fixes

- **Subtitle background (Windows and Linux):** the Background setting had no visible effect. Semi and Opaque now draw a box behind the text; choose None if you do not want one.
- **Mac:** the music could go silent while the seek bar went on, until the app was restarted. Fixed.
- **Black picture with VP9 videos (macOS only):** videos in the VP9 format, such as some music videos, played with sound but without a picture.
- **Section buttons:** clicking Movies, TV Shows or another section no longer makes the whole row of buttons blink, and you can already click the next one while a section is loading. The same goes for the sort menu, the hearts in Internet TV and the rating stars.
- **Separate player window (Linux with Wayland, such as KDE Plasma on Debian 13 and newer):** movies and Internet TV could open in a window of their own that did not close properly, and songs in what looked like another music player. Everything now plays inside NexusM.
- **Installing on Debian 14 (Linux):** the .deb package now accepts the newer ICU library (libicu78).
- **Keep me signed in (Linux with KDE):** the login is now kept in KWallet, which is already open when you sign in to KDE. Other desktops and logins that are already saved work as before. To check a computer: `/opt/nexusm-desktop/NexusM.Desktop.App --test-login-storage`.
- **Sound but no picture (Linux without graphics acceleration, such as virtual machines):** videos now have a picture there too.
- **Keep me signed in:** when the computer cannot save your login, the app now says so and why, instead of only asking for your PIN again the next time.
- **Casting a song that is over:** it now starts from the beginning on the TV instead of at its last second, and the play button starts it again after the end, on the TV and in the app.
- **TVs that ask before casting, such as LG:** the app now leaves you a minute to accept on the TV, and shows a message when the TV cannot play something.
- **French:** eBooks are now called Livres.
- **Romanian sound and subtitles:** in some files they were taken for Russian.


# NexusM Desktop 0.95

Release date: 28 December 2026 for Windows, Linux and macOS.

## New features

- **RTX Video Super Resolution (Windows only, needs an NVIDIA RTX graphics card):** a new switch in Settings, under Video Playback, makes low-resolution videos sharper on large screens. It is off by default. Super Resolution must also be turned on in the NVIDIA app or NVIDIA Control Panel. It works best on clean, low-resolution video and does little for old or grainy films. The Video Details panel (the i button in the player) shows whether it is active and the size the video is enlarged to.
- **New login pictures:** the login page now has the same seven background pictures as the web page and the Android app, with a different one each time you return to it.
- **Skip Intro and Skip Recap:** a button appears while the intro or recap of an episode plays, when the video file marks them.
- **Chapters:** a new menu in the video player lists the chapters of the video and jumps to the one you pick.
- **Preview pictures on the seek bar:** pointing at the seek bar shows the time and a small picture of that moment, for movies, TV shows and music videos. The server makes the pictures the first time a video is played, so they can take a while to appear.
- **Audio sync (Windows and Linux):** plays the sound up to 2 seconds later or earlier when it does not match the picture. In the audio menu of the video player, and also for music videos and downloads.
- **Online subtitle search:** find and download subtitles from the subtitle menu of the video player. Your server needs an OpenSubtitles or SubDL key in its settings.
- **More ways to sort music:** the Sort menu of the Music tab now also has Hi-Res / Lossless (best sound quality first), Title (A – Z) and Playlists, like the Android app. The first two list your songs, Playlists shows your own and the automatic playlists.
- **Record Internet TV:** a Record button in the TV player saves what you watch as a video file, in the quality of the broadcast. The button shows the recording time. Click it again to stop, then choose where to save. It starts in your Downloads folder, with the channel, date and time as the file name. Changing the channel or closing the player also stops the recording and asks. If you close the app, the clip goes to Downloads by itself. Windows and Linux save MKV files, macOS saves MP4.
- **New icons:** the Music menu has a clearer shuffle icon and the music video icon of the web page.

## UI changes

- **Home page:** the size buttons next to the logo no longer have the "UI size" text. The percentage stays.
- **Small windows:** the buttons of the video player get smaller instead of being cut off.

## Bug fixes

- **Google Cast:** the TV now shows NexusM instead of "Default Media Receiver" when you cast from the app.


# NexusM Desktop 0.94

Release date: 26 December 2026 for Windows, Linux and macOS.

## New features

- **Open files with NexusM:** video and music files can be opened from the file manager with "Open with", or by double-click when NexusM is chosen as the default app. Several songs play as a queue. When NexusM is already open, it plays them in the same window.
- **Artist pages:** each artist on your server now has a page with a photo, biography, social media links, albums and all songs, like in the Android app.
- **Artist details on album pages:** albums show the artist's photo, biography and links. Click the name to open the artist's page.
- **Artist photos from the internet:** artists without a photo on the server now get one, also in the artists list and in search.

## UI changes

- **Artist details:** the switch in the offline settings is gone. The app always looks for artist pictures and details, and shows nothing when there are none.
- **Subtitle names:** the subtitle menu shows the language first. A title is added only when it says something useful.
- **Unwanted subtitles (Windows and Linux):** a movie without subtitles in your preferred language no longer starts with subtitles in another language, unless subtitles are set to Always.

## Fixes

- **Video size with display scaling:** on Linux with display scaling (for example 200%), the picture fills the player again instead of its top left corner.
- **Picture fills the player:** the video now uses the whole window and sits in the middle, in all players. The controls cover part of it only while they show, and subtitles move above them. In Internet TV the controls now also go away after 5 seconds.
- **Larger subtitles:** the sizes L and XL are much larger.
- **Equalizer on macOS:** the equalizer now works for songs. It is no longer shown for videos on the Mac, where it had no effect.
- **Equalizer on Windows and Linux:** switching it off, or choosing Flat, now works right away while something is playing.
- **Music sorted by artist:** Artist (A - Z) in the Music section now lists the artists. It showed albums before.
- **Small screens:** the window always fits the screen, also on small laptops and with display scaling. In the music player, the cover gets smaller on low windows, so the buttons stay visible.

# NexusM Desktop 0.93

Release date: 25 December 2026.

## New features

- **Favourites:** mark movies and shows with a heart and find them all in Browse.
- **Ratings:** give movies, shows and episodes 1 to 5 stars.
- **Seasons:** each season of a show has its own tab. Mark a season or the whole show as watched, or download a season, with one click.
- **Anime:** its own section next to TV Shows.
- **Metadata editor:** edit a whole show at once, see wrong values before saving, and open "Find the right title" from the three-dot menu.
- **Downloads page:** see what is downloading and everything already on this computer, with sizes. Play, delete or retry from there.
- **One download folder:** downloads are sorted by type in a NexusM folder, or in another folder you choose, and appear in the offline library right away.
- **TV shows offline:** downloaded episodes are arranged by show and season.
- **Audiobooks offline:** books made of several files play as one book.
- **Offline settings:** theme, language, sound, subtitles, artist details and a sleep timer, without a server.
- **Artist and actor links:** offline artist pages link to Facebook, Instagram, X, TikTok, YouTube and the artist's website. Actor pages now also link to Facebook and X.

## UI changes

- **Top bar:** sections are plain text on a second row under the logo, with simple icons for Search, Browse, Music, Settings and Switch user, as in the other NexusM apps.
- **Movie and show pages:** new icons for download, watchlist, favourite, rating and watched.
- **Internet TV:** a page of its own, with larger search and filters, channel logos, picture quality and favourites. Your country, language and place in the list are remembered.
- **Offline mode:** new layout with tabs for Music, Videos and Books, and Library, Favourites, Playlists, Downloads and Folders at the side. The newest items come first, as pictures or as a list.
- **Sound and picture labels:** Dolby formats are shown by name.
- **Settings:** links to nexusm.org and the app privacy policy. Languages are listed by their own names, in alphabetical order.
- **Translations:** all new texts are available in the app's 19 languages.

## macOS

- **Signed and notarized by Apple:** the app opens without security warnings.
- **New installer:** the app now comes as a .dmg. Open it and drag NexusM onto Applications.

## Security and privacy

- **Sign-in:** it is only ever sent to your own server, never to Internet TV broadcasters.
- **Server certificate:** the app remembers your server's certificate and asks before connecting if it changes.
- **Licences:** the list names every component included in the app.

-----------------------------------

# NexusM Desktop 0.92 (In progress)

Release date: (In progress) Windows, Linux and macOS.

## New features

- **Audiobooks:** browse, search and listen to your audiobooks. The home page has an Audiobooks section, sorted by recent, title, author or category, and a Continue Listening row that resumes where you stopped.
- **Music Videos section:** the home page has a Music Videos button after Music. It shows all your music videos in a grid, sorted by recent, title, artist or year, with a shuffle button. A click plays the video and then the next ones in the order shown.
- **Audiobook pages:** cover, author, narrator, series, description, progress, bookmarks and chapters, with Play or Resume, Start over, favourite and download.
- **Audiobook player:** skip back and forward, previous and next chapter, speed from 0.5x to 3x, sleep timer (minutes or end of chapter), bookmarks with titles and notes, and the next book in the series when one ends. Books made of several files play as one book. Your place and speed are saved on the server.
- **Completely new offline section:** offline mode has been rebuilt from the ground up, with a new design that matches the rest of the app. Instead of browsing folder by folder, you get a real media library that works without a server.
- **Offline media folders:** choose one or more folders on your computer or a network share. The app searches them, subfolders included, and shows each folder with its number of files. Add or remove folders at any time. Your files stay where they are.
- **Offline library:** your media is arranged for you into Albums, Songs, Artists, Videos, Audiobooks, eBooks, Playlists, Favourites and Folders, with covers and video pictures. The home page shows your newest media and what you have not finished. Search, sort, shuffle and mark favourites. New and changed files are found each time you open it.
- **Offline playlists:** make your own playlists in offline mode. Create, rename and delete them, pick songs from your library, add whole albums, and change the order. They stay on your computer and are separate from the playlists on the server.
- **Artist portraits and details:** the offline Artists section shows real pictures of the artists, and the page of an artist has a short description and a biography in your language. They come from Deezer and Wikipedia and are saved on your computer, so they also show without internet. You can switch this off in Folders.
- **Offline players:** songs play in the full music player with queue, shuffle, repeat, lyrics and equalizer. Audiobooks play with chapters, speed, sleep timer and bookmarks, and books made of several files play as one. Videos and audiobooks continue where you stopped.
- **Offline video player:** choose the sound track and the subtitles of a downloaded video, also from subtitle files beside it. The controls fade out when the mouse rests, and a double click switches full screen.
- **MKV, AVI and more on macOS:** MKV, AVI, WebM, WMV, MPEG-TS and other videos now play in offline mode. macOS cannot open these files by itself, so the app now includes its own custom, compact build of FFmpeg 8.1.3, made for Apple silicon and using the hardware video decoding and encoding of the Mac. Nothing needs to be installed.
- **Subtitle timing:** move the subtitles up to 10 seconds earlier or later when they do not match the voices, in steps of 0.1 or 1 second. You find it in the subtitle menu, online and offline.
- **Original surround sound:** Dolby Digital, Dolby Digital Plus, Dolby Atmos and, on Windows and Linux, DTS and Dolby TrueHD tracks are now played from the original sound instead of being converted to stereo. With two speakers the app mixes the sound down itself.
- **Dolby Vision:** Dolby Vision videos keep their Dolby Vision data when the computer can play it.
- **Picture and styled subtitles:** PGS, VobSub, DVB and styled ASS subtitles now work. Windows and Linux draw them directly when the original file is played. Otherwise, and on macOS, the server burns them into the picture.
- **Google Cast:** send movies, episodes, music videos, songs and audiobooks to Google Cast TVs and speakers from Windows, Linux and macOS, and control them from the app. While casting, the volume slider and mute button change the volume of the device.
- **AirPlay on macOS:** play on an Apple TV or AirPlay speaker from the video, music and audiobook players. The title, artist, cover and file details show on the Apple TV.
- **macOS media controls:** songs and audiobooks show in the macOS Now Playing controls, with play, pause, skip and jump.
- **Picture size:** new button in the video players to fit, zoom, stretch or show the original size. Your choice is remembered.
- **Video Details:** new information button in all video players. It shows the file details next to live playback details such as resolution, codec, bitrate and buffer.

## UI changes

- **Home page:** the section buttons (Home, Movies, TV Shows, Music, Music Videos, eBooks, Audiobooks, Internet TV) now have coloured icons matching the web UI and the mobile apps. In a narrow window they continue on a second line.
- **Offline mode:** new layout with a button for each type of media, album, video and book covers in a grid, song lists with artist, album and length, a page for each album, artist and playlist, and a search box in the top bar.
- **Song lists:** new layout, online and offline. Every song shows its cover, artist, file type (FLAC, MP3, AAC...), frequency, bitrate and length. Give a rating by clicking one of the five stars, now also offline.
- **Menu Components:** a media type that is switched off on the server, or that the server has nothing of, no longer shows a button or a row on the home page. A change on the server shows the next time you open Home.
- **Music player:** the file type, frequency and bitrate of the song now show in the player.
- **Top bar:** new line icon for Music.
- **Settings:** the page now names your system: NexusM Desktop Client for Windows, Linux or macOS.
- **Translations:** all new texts are available in the app's 19 languages.

## Optimisations

- **Music videos start much faster:** videos with Opus sound now play directly instead of waiting 3 to 8 seconds for a sound conversion.
- **Less work for the server:** the app now tells the server which video and sound formats the computer can play, so fewer files are converted.
- **Conversions stop sooner:** changing the audio track or a burned in subtitle now stops the previous conversion on the server.

## Bug fixes

- **Screen saver during playback:** the screen no longer turns off, locks or shows the screen saver while a video, music video or song plays. When playback is paused, and with audiobooks, your normal screen settings apply.
- **Linux:** videos could play with sound but without a picture.
- **Full screen:** opening a video while the app was full screen dropped the app back to a window.
- **macOS:** a video that had to be started a second time began from the start instead of your saved position.
- **Song ratings:** only two of the five stars were visible in album and playlist pages.
- **Offline artists:** AC/DC was listed as "AC" when the file had older MP3 tags.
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
