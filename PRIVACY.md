# OrkaPlayer privacy policy

Last updated: 1 January 2027

OrkaPlayer is a media player made by one person, cyz-yt. It has no account, no ads and no tracking, and I don't collect anything about you to sell or to look at. But a few features do talk to the internet, so here is exactly what goes where, and how to switch each one off.

## What stays on your computer

Everything OrkaPlayer keeps is in `%APPDATA%\OrkaPlayer` (or in the `Data` folder next to `OrkaPlayer.exe` in the portable version):

- your settings, playlists, radio stations and equalizer presets,
- lyrics found online, so a song is never looked up twice,
- the list in What Was Playing: up to about a thousand songs from the radio stations you listened to, with the time and the station,
- a log of what the program did, used for finding problems.

None of this is sent anywhere by itself. The list of songs can be emptied with **Clear List** in What Was Playing (Ctrl+H), and switched off with the tick box **Write down songs from the radio** in the same window. To delete it, uninstall OrkaPlayer and answer **Yes** when it asks about removing the settings, or just delete that folder.

## What goes online, and why

**Lyrics (LRCLIB).** When a song has no `.lrc` file and no lyrics inside it, OrkaPlayer asks [LRCLIB](https://lrclib.net) for them. It sends the song's title, artist, album and length - nothing else. Turn it off: Settings > Library > **Find lyrics online**.

**Radio station search (radio-browser.info).** When you search for a station, your search words (name, genre or country) go to [radio-browser.info](https://www.radio-browser.info). OrkaPlayer also asks its servers for their list, so it can pick one that works.

**Radio covers (Apple iTunes Search).** While a station plays, the radio panel looks up a cover for the song it is playing. The artist and title the station sends go to the iTunes Search API.

**Find on YouTube.** In What Was Playing, this button opens a YouTube search for the song you picked in your own browser. Nothing goes to YouTube until you click it.

**TV channels (iptv-org).** Find TV Channels downloads the public channel list from [iptv-org](https://github.com/iptv-org/iptv) on GitHub. Your search stays on your computer - the list is searched locally.

**Streams and podcasts.** A radio station, TV channel, podcast or any link you open is played straight from its own server, like in any other player. That server sees your IP address, as it would in a browser. OrkaPlayer only downloads a podcast's RSS feed when you open it.

**Update checks.** When OrkaPlayer starts, it reads a small version file from my website (cyzs-retroweb.rf.gd) to see if there is a new version. If you choose to update, the installer is downloaded from this GitHub page and checked against its SHA-256 sum. Nothing about you is sent, apart from what any web request carries (your IP address and the program's name and version). Turn it off: Settings > Online > **Check on startup**.

**Checking for internet.** Before going online, OrkaPlayer may look up `www.msftconnecttest.com` or `one.one.one.one`, only to see whether there is a connection at all.

**Discord Rich Presence.** If the Discord app is running on your computer, OrkaPlayer shows what you are listening to in your Discord status, so your Discord friends can see it. This happens between OrkaPlayer and the Discord app on your computer. It is on by default. You can hide the song title and keep just "OrkaPlayer" (Settings > Online > **Hide the track title**), or turn it off completely (**Show OrkaPlayer on my profile**).

## Problem reports

When OrkaPlayer crashes or freezes, it can offer to send me a report. **Nothing is sent unless you click Send**, and you can read the whole report before you do. You can also send one yourself from Settings > General > **Report a Problem**.

A report contains:

- what went wrong (the error and where in the program it happened),
- the OrkaPlayer and VLC versions, the Windows version, 32 or 64-bit, screen size and whether it is the portable version,
- a few settings that matter for problems (for example the visualisation, equalizer on or off, whether Discord or update checks are on),
- the last part of the log, with file and folder paths, your Windows user name and the extra parts of web addresses removed,
- anything you type in the comment box.

Reports go to a private channel on my Discord server through a Discord webhook, so Discord stores them. Only I can read them, and I use them only to find and fix bugs. They stay in that channel's history. If there is no internet, the report is put on your clipboard instead and nothing is sent.

Don't want to be asked? Settings > Online > **Ask to send a report when something breaks**.

## Other services

The services above (LRCLIB, radio-browser.info, Apple, YouTube, iptv-org on GitHub, Discord, GitHub and my website host) have their own privacy policies, and what they do with a request is up to them. OrkaPlayer only sends them what is listed here.

## Children

OrkaPlayer does not ask for anyone's age, name, e-mail or any other personal details.

## Changes

If OrkaPlayer starts sending anything new, this page gets updated before that version is released, and the date at the top changes.

## Questions

Open an issue in this repository, or use the contact on my website: [cyzs-retroweb.rf.gd](https://cyzs-retroweb.rf.gd/). If you sent a problem report and want it gone, tell me roughly when you sent it and I'll delete it.
