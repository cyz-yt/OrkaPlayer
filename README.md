# OrkaPlayer

A media player for Windows that plays pretty much anything, because the VLC engine sits inside it. No codec packs, no ads, nothing to sign up for. It has a classic, no-nonsense look, and it sings along: song lyrics scroll in time with the music, they can fill the whole screen in karaoke mode, it plays podcasts and finds TV channels, and since 2.5 it has proper tools for films, sound effects and a spectrogram that shows pictures hidden in music.

![OrkaPlayer in karaoke mode](screenshots/karaoke.png)

**[Download the latest version](https://github.com/cyz-yt/OrkaPlayer/releases/latest)** · [Website](https://cyzs-retroweb.rf.gd/orkaplayer.php)

Current version: **2.7 "Hazelnut"**

## What it does

**Playing**
- Audio and video in practically every format VLC handles, plus subtitles, audio track choice and snapshots from videos.
- Playback speed from 0.5x to 2x, a ten-band equalizer with VLC's eighteen presets and room for your own.
- Crossfade between songs, from 2 to 12 seconds, or no gap at all for live albums and mixes.
- A-B loop: mark a start and an end, and that part plays over and over.
- A sleep timer that fades the music out instead of cutting it off.
- Audio CDs straight from the drive, with CD-Text titles when the disc has them. A whole disc rips to a folder in one go.
- Discs full of MP3s play like a folder and their files copy to your computer. Home-made DVD films play too.
- Edit the tags of a song: title, artist, album, year, track number, genre and a cover picture.
- `.cue` files: a whole album in one file plays as separate songs. Long files get bookmarks (Ctrl+B).

**Films**
- Tools > Video: aspect ratio, cropping, rotation and deinterlacing, plus brightness, contrast, saturation, hue and gamma.
- Subtitles or sound out of sync? G and H move the subtitles, J and K move the sound. E and Shift+E step frame by frame.
- File info (Ctrl+I): codecs, resolution, frames, sound and subtitles.

**Sound effects**
- Bass boost, wider stereo or a room, and a compressor for quiet evenings.

**Radio, TV and podcasts**
- Internet radio: your own list of stations, plus a search through tens of thousands of stations on [radio-browser.info](https://www.radio-browser.info) by name, genre or country.
- TV channels: search free channels by name, country or category ([iptv-org](https://github.com/iptv-org/iptv)), or open any stream link - including channels from a satellite or cable box. Channel lists (`.m3u`) keep their names, and teletext is there when the channel carries it.
- Podcasts: paste a podcast's RSS link and play its episodes.
- While a station plays, a radio panel shows the station and the song playing now, with its cover.
- What Was Playing (Ctrl+H): missed the name of a song? A list of what the stations you listened to were playing, with the time and the station. Copy a title or find it on YouTube.
- Record internet radio to MP3 with one click - a new file for every song, named after the artist and title the station sends.

**Lyrics**
- Lyrics are found by themselves, scroll with the song and turn green as they are sung.
- Karaoke mode (F11) puts them on the whole screen.
- A song nobody has lyrics for? Sync your own: paste the words, play the song and tap Space at each line.
- A `.lrc` file next to the track always wins, then lyrics stored inside the file. Otherwise OrkaPlayer looks the song up on [LRCLIB](https://lrclib.net) and keeps what it found, so it never asks twice.

**Looking at it**
- An oscilloscope, a spectrum, mirrored bars, a spectrogram, level meters or the cover art while music plays - pick one in Tools > Visualisation. The oscilloscope works on internet radio too.
- A mini player (Ctrl+M): a small strip that stays on top, with the current line of the lyrics.
- Playlists in tabs, with search, sorting, duplicate removal, drag to reorder and a queue (Play Next / Add to Queue). Files you open and discs get their own tabs.

**Around it**
- Save the sound of a video in its original quality, without re-encoding (.m4a, .mp3, .ogg, or WAV).
- Global media keys and buttons on the taskbar thumbnail.
- Discord Rich Presence, with an option to hide the track title.
- Only one copy runs at a time, so it can be driven from the command line (see below).
- Portable version: a zip without a setup, with the settings kept next to the program (see below).
- Windows in 8 languages: English, Polish, German, Spanish, French, Italian, Portuguese and Ukrainian - Windows language by default - or make your own.
- Updates: OrkaPlayer can check for a new version, download the installer from this GitHub page, check its SHA-256 and install it quietly in the background with your earlier choices.

## Screenshots

| | |
|---|---|
| ![What Was Playing](screenshots/what-was-playing.png) | ![Radio](screenshots/radio-window.png) |
| What Was Playing (Ctrl+H) - new in 2.7 | Your radio stations |
| ![Radio panel](screenshots/radio-panel.png) | ![Tools menu](screenshots/tools-menu-2.7.png) |
| The radio panel: the station, the song and its cover | The Tools menu |
| ![Spectrogram](screenshots/spectrogram.png) | ![Mirrored bars](screenshots/mirror.png) |
| The spectrogram | Mirrored bars |
| ![A film](screenshots/video.png) | ![Picture](screenshots/picture.png) |
| A film | Brightness, contrast, saturation, hue and gamma |
| ![Sound Effects](screenshots/sound-effects.png) | ![File Info](screenshots/file-info.png) |
| Sound effects | File info (Ctrl+I) |
| ![Language Editor](screenshots/language-editor.png) | ![Settings](screenshots/settings-2.6.png) |
| The language editor (2.5.1) | Settings |
| ![Find TV Channels](screenshots/find-tv.png) | ![TV from a link](screenshots/tv-stream.png) |
| Finding TV channels | TV from a link |
| ![Playlist menu](screenshots/playlist-menu.png) | ![Podcasts](screenshots/podcasts.png) |
| Play Next, Add to Queue and Edit Tags right in the playlist | Podcasts |
| ![Spectrum](screenshots/spectrum-switch.png) | ![Mini player](screenshots/mini-player.png) |
| The spectrum, one of four visualisations | The mini player |
| ![Sync Lyrics](screenshots/sync-lyrics.png) | ![Edit Tags](screenshots/edit-tags.png) |
| Syncing your own lyrics | Editing tags |
| ![Find Stations](screenshots/find-stations.png) | ![Karaoke](screenshots/karaoke.png) |
| Finding radio stations | Karaoke mode |
| ![Playlist Manager](screenshots/03-playlist-manager.png) | ![Lyrics in the window](screenshots/01-lyrics.png) |
| Playlist Manager with the cover and track details | Lyrics in the window |
| ![Problem report](screenshots/09-problem-report.png) | |
| When something breaks, you see the whole report before it goes | |

## Installing

1. Download `OrkaPlayer-2.7-setup.exe` from [Releases](https://github.com/cyz-yt/OrkaPlayer/releases/latest).
2. Run it. Windows may show "Windows protected your PC", because the installer is not code-signed. Click **More info**, then **Run anyway**.
3. **Express** installs everything. **Custom** lets you leave out parts you do not need: video playback (with subtitles and teletext), internet radio and streams, links to web pages, taskbar buttons, Discord, Save Audio, audio CDs, Mini Player and window languages. Leaving all of them out gives a lean player for music files.

**Requirements:** Windows 7 SP1 or newer, 64-bit, and .NET Framework 4.7.2 or newer. Windows 10 and 11 already have it. If it is missing, Setup says so and points to the download.

**Quiet install** (for scripts):

```
OrkaPlayer-2.7-setup.exe /SILENT /CURRENTUSER /assoc=no /updates=no
```

`/assoc=no` leaves file associations alone, `/updates=no` turns off the update check, and `/ALLUSERS` installs for everyone on the computer.

Without these switches, an update keeps what is set now.

### Portable version (no setup)

1. Download `OrkaPlayer-2.7-portable.zip` from [Releases](https://github.com/cyz-yt/OrkaPlayer/releases/latest).
2. Unpack it anywhere - a folder on your disk or a pendrive (right click > **Extract All**).
3. Run `OrkaPlayer.exe`. Windows may warn about it the same way as about the installer: **More info**, then **Run anyway**.

Settings, playlists and the log are kept in the `Data` folder next to `OrkaPlayer.exe`, so the whole program goes wherever the folder goes. Nothing goes to AppData.

- **Updating:** when OrkaPlayer finds a new version, **Download the Zip** opens the Releases page. Unpack the new zip over the old folder and replace the files - `Data` stays, and so do your settings.
- **Moving from the installed version:** copy everything from `%APPDATA%\OrkaPlayer` into `Data`.
- **Settings in AppData after all:** delete `portable.txt`, and OrkaPlayer works like the installed version.
- Opening files from Explorer: **Settings > System > Add File Associations** adds OrkaPlayer to the Open With menu.

## Keyboard

| Key | What it does |
|---|---|
| Space | Play or pause |
| Left / Right | 5 seconds back or forward (with Ctrl: previous or next track) |
| Up / Down, M | Volume, mute |
| F11 | Karaoke mode |
| Ctrl+M | Mini player |
| Ctrl+L | Sync Lyrics |
| Ctrl+T | Edit the tags of the song that is playing |
| Ctrl+K | Podcasts |
| Ctrl+I | File info |
| Ctrl+B | Add a bookmark (Ctrl+Shift+B, Ctrl+Alt+B to jump) |
| G / H | Subtitles earlier or later |
| J / K | Sound earlier or later |
| E, Shift+E | Next or previous frame |
| Ctrl+E | Equalizer |
| Ctrl+R | Radio |
| Ctrl+H | What Was Playing |
| Ctrl+U | Open a network stream |
| F, Esc | Full screen for videos, and back |

## Command line

```
OrkaPlayer.exe [switches] [files or folders]

  --play            start playing
  --pause           pause
  --playpause       play or pause, whichever applies
  --stop            stop playback
  --next            next track
  --prev            previous track
  --volume=N        set the volume, 0 to 100
  --seek=N          jump to second N of the current track
  --show            bring the window to the front
  --quit            close the running OrkaPlayer
  --help            show all switches
```

Starting OrkaPlayer again hands the switches and the files to the window that is already open. Files opened this way go to the "Opened Files" playlist.

## What goes online

Nothing goes online without a reason, and each of these can be turned off in Settings:

- **Lyrics:** the artist, title, album and length of the track go to lrclib.net. *Settings > Library*
- **Station search:** only what you type in Find Stations goes to radio-browser.info. *Settings > Online*
- **TV channel search:** the channel list is downloaded from iptv-org (github.io) at most once a day, and the search runs on your computer. *Settings > Online, the same switch as the station search*
- **Podcasts:** only the RSS link you add is asked, and only when you open that podcast.
- **What Was Playing:** the list of songs stays on your computer. Only **Find on YouTube** opens your browser with the title you picked. *The tick box in that window*
- **Update check:** each time OrkaPlayer starts, it reads a small version file from the website in the background. Nothing is downloaded until you say so. *Settings > Online*
- **Problem reports:** sent only when you click **Send Report**. Paths and your Windows user name are removed, and you can read every line first. *Settings > Online*
- **Discord:** talks only to the Discord app on your own computer. *Settings > Online*

## Changes in 2.7 "Hazelnut"

- What Was Playing (Ctrl+H): songs from the radio stations you listened to, with the time and the station.
- After a quiet update the window comes to the front, and the news is a line in its corner instead of a Windows notification.

## Changes in 2.6 "Galão"

- Window languages are no longer experimental: Express installs them, and OrkaPlayer starts in the language of Windows.
- Updates started from OrkaPlayer install quietly in the background with your earlier choices, and OrkaPlayer starts again by itself.
- A radio panel: the station, the song playing now and its cover. The radio no longer ends up in your playlist.
- A shorter Tools menu: parts you did not install are gone from it, and Mini Player is now a part you can leave out in Setup.
- Up time with seconds, a new log window, and File Info and the problem report preview in plain black on white.
- Fixed: crossfade and bass boost were quieter, a song after a crossfade could stay silent, and the window could freeze when there was no taskbar.
- VLC 3.0.24.

## Changes in 2.5.2 "Flat White"

Bug fixes. I am very sorry for putting out such faulty updates - 2.5.1 should not have gone out with these bugs.

- Messages come in a window that looks like the rest of OrkaPlayer, and they are all translated.
- Language Editor: the name field no longer runs into its label, and a new Delete button.
- Settings > Playback: the output device list fits long names.
- `--dev-mode` says so in a message instead of a tray balloon.
- Setup keeps your options on an update.

## Changes in 2.5.1 "Flat White"

- Starts faster: Setup prepares the VLC engine once, instead of OrkaPlayer going through all its plugins every time.
- A language editor in Settings, and every window fully translated - file dialogs and tooltips too.
- File type names in Explorer in the program's language.
- "Up to Date" and "Built-in Checks" keep their lists behind a button.
- The log notes the sound settings at start.

## Changes in 2.5 "Flat White"

- Two new visualisations: mirrored bars and a spectrogram that scrolls like a waterfall.
- Tools > Video: aspect ratio, cropping, rotation, deinterlacing, and the picture (brightness, contrast, saturation, hue, gamma).
- Subtitles and sound can be moved when out of sync (G/H, J/K), frame by frame with E and Shift+E, file info with Ctrl+I.
- Sound effects: bass boost, wider stereo or a room, and a compressor.
- Record internet radio to MP3, a new file for every song.
- `.cue` files play as separate songs, and long files get bookmarks.
- Window languages (experimental), or make your own.
- Report a Problem in Settings, "Up to Date" shows what is new, and covers can be edited in OrkaPaint.
- Fixed: shuffle no longer plays a song twice before the round is over.

## Changes in 2.4.1 "Espresso"

A bugfix release for 2.4.

- The window for adding a radio station (and for naming an equalizer preset) grows with Windows scaling, so Cancel is no longer cut off.
- New versions are looked for every time OrkaPlayer starts, not once a day.
- A click on the oscilloscope no longer switches the visualisation by accident. Pick it in Tools > Visualisation.

## Changes in 2.4 "Espresso"

- Podcasts (Ctrl+K): paste a podcast's RSS link and play its episodes.
- Find TV Channels: search free TV channels by name, country or category and watch them right away.
- Edit tags: title, artist, album, year, track number, genre and a cover picture.
- Lyrics stored inside MP3, FLAC and M4A files are read, synced ones first.
- No gap between songs (gapless).
- Discs full of MP3s play like a folder, Rip Disc copies their files, and home-made DVD films play.
- Files opened with Audio or Video and discs get their own playlists instead of landing in yours.
- Play Next really plays next, Add to Queue puts a song at the end, and >>| says what comes next.
- One click on the oscilloscope switches the visualisation. Volume goes up to 150%.
- Safer updates: only from this GitHub page, only over https, only with a matching checksum.
- Fixed: the oscilloscope on internet radio no longer freezes every few seconds.

Older versions are on the [Releases](https://github.com/cyz-yt/OrkaPlayer/releases) page.

## Privacy

OrkaPlayer has no account, no ads and no tracking. What it sends online, why, and how to switch each thing off is in [PRIVACY.md](PRIVACY.md).

## Built with

- VB.NET and Windows Forms on .NET Framework 4.7.2
- [LibVLCSharp](https://github.com/videolan/libvlcsharp) 3.10.1 and libVLC 3.0.24 from [VideoLAN](https://www.videolan.org/) (LGPL 2.1)
- [Newtonsoft.Json](https://www.newtonsoft.com/json), [DiscordRichPresence](https://github.com/Lachee/discord-rpc-csharp), Windows API Code Pack
- Lyrics from [LRCLIB](https://lrclib.net), radio stations from [radio-browser.info](https://www.radio-browser.info), TV channels from [iptv-org](https://github.com/iptv-org/iptv)

## More from the same author

- [OrkaNote](https://github.com/cyz-yt/OrkaNote): a Notepad for Windows with tabs that come back, colours for code, Run (F9) for scripts and a dark theme.
- [OrkaPaint](https://github.com/cyz-yt/OrkaPaint): a drawing program for Windows - a bit more than plain Paint, with layers, selections and effects.
- [OrkaLinux](https://github.com/cyz-yt/OrkaLinux): a Linux distribution built on Debian 13 with KDE Plasma 6.
- [cyz's ISO Creator](https://github.com/cyz-yt/cyzs-ISO-Creator): makes an ISO file from a folder - for getting documents into a virtual machine without VMware Tools.
- [cyz's LAN Drop](https://github.com/cyz-yt/cyzs-LAN-Drop): sends files, folders and text to another computer on the same network with a 4-digit code, or to a phone with a QR code. Nothing goes through the internet.
