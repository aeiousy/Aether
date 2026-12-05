# AETHER Privacy Policy

Last updated: 2026-12-02

This policy explains what AETHER sends over the internet, when, and to whom, and what we keep when
you buy AETHER Plus. "We" means Aeiousy, who makes and sells AETHER.

## The short version

- AETHER runs on your PC. There is no account, no telemetry, no advertising and no crash
  reporting. **AETHER sends nothing to us**, ever.
- Your music, your library, your settings and your listening history stay on your PC.
- Online features are **off until you switch them on**, except online lyrics and music videos,
  which are on from the start and can be switched off. Each one says in its setting what it sends.
  This page lists them all in one place.
- When you buy Plus, we keep a short record of the sale so we can make and replace your key (see
  "Buying AETHER Plus").

## What stays on your PC

Your library database, settings, play counts, playlists, lyrics you have saved, covers, logs and
backups are kept in AETHER's folders on your PC. Sign-in tokens and keys (ListenBrainz, Last.fm,
your music server, a language model key, your Plus key) are kept in Windows Credential Manager.
AETHER keeps a log of errors on your PC; it is never sent anywhere. "Copy a report" puts a summary
on your clipboard, with file paths, device names, web addresses and tokens left out, for you to
paste where you ask for help.

History you bring in from elsewhere (a ListenBrainz export, a Spotify data export, or your Last.fm
scrobbles) is read on your PC and kept in your library. Plays of songs you don't have are kept too,
apart, so Recap and (if you turn it on) the statistics can count them. The export files are never
uploaded.

## Online features, and what each one sends

Each of these is off until you turn it on, except online lyrics and music videos, which are on from
the start. The first screen says that lyrics are looked up, and the lyrics tip that follows the
first song has the switch; music videos are asked about once, with the first song, and none plays
before you answer. Settings → Lyrics → Online lyrics and Settings → Wallpapers turn them off.

| Feature | Sent to | What is sent, and when |
|---|---|---|
| Online lyrics | lrclib.net, music.youtube.com, music.163.com (NetEase), y.qq.com (QQ Music) and kugou.com: all five are on from the start, and each can be switched off in Settings → Lyrics | For a song with no timed lyrics of its own (no timed `.lrc` file beside it and no timed lyrics inside it), when it plays or when you look up the whole library, to each source switched on: its title, artist, album and length, then the id of the matching song on that service. A song is asked about at most once a month unless you search again. The sources other than LRCLIB are unofficial routes those services do not publish for other apps. |
| Album lookup and credits | musicbrainz.org | When you ask: the album's name and artist, or a recording's MusicBrainz id. |
| Album covers | coverartarchive.org (served from archive.org) | When you ask: the release's MusicBrainz id. |
| Identify by sound | AcoustID (acoustid.org) | When you ask: a fingerprint of a few songs' sound and their lengths, never the audio itself. |
| ListenBrainz | listenbrainz.org | After you connect: for each song you play at least half of (or four minutes), its artist, title, album, length and the time you played it. |
| Last.fm | last.fm | After you connect: the same as ListenBrainz, and the song playing now. You sign in on last.fm itself; AETHER never sees your password. |
| Bringing in Last.fm history | last.fm | When you ask, after you connect: your Last.fm user name and which page of your scrobbles to send back. The plays come into your library on your PC. |
| Discord Rich Presence | The Discord program on your PC | While on: the playing song's title, artist and album and when it started. Discord shows them on your profile under its own privacy policy. |
| YouTube Music | YouTube (Google) | While on: what you type into its search and the songs you play. No account and no cookies. |
| Music videos (on from the start) | YouTube (Google): youtube.com through yt-dlp, and its video servers (googlevideo.com) | When a song plays (after the one-time question), when you search for a video yourself, and about 30 seconds before the next song in the queue: the song's artist and title as search words and the video's ID. While a video plays, AETHER fetches its picture (and, in Music video, its sound) from googlevideo.com in pieces and hands them to the window, so YouTube sees your IP address, which video and how much of it. Nothing is saved unless you download a video. No account or cookies. |
| Helper programs | GitHub | When a feature needs them (yt-dlp and QuickJS; FFmpeg, which joins a downloaded music video's picture and sound): yt-dlp with music videos on, shortly after AETHER starts if it is not there yet; FFmpeg the first time you download a video for offline. Each program is downloaded from its own GitHub releases and checked against its published checksum. |
| AutoEq headphone catalogue | github.com, raw.githubusercontent.com | When you press Download or Check for updates (or weekly, if you switch that on). Nothing about you or your music. |
| Downloads | The download address you enter | Your searches and the songs you choose, to the server whose address you typed. |
| Get any song | musicbrainz.org, acoustid.org, coverartarchive.org, and the download sources you have on | When you search in Get or press Get, and for songs on the wish list. MusicBrainz receives the search text, so it can name the exact recording. Each download source that's on receives that recording's artist and title. AcoustID receives a fingerprint of the downloaded file's sound and its length (never the audio), to check it is that recording. The Cover Art Archive receives the album's MusicBrainz id. When no source has a lossless copy and YouTube Music is on, YouTube Music receives the artist and title too, and its helper fetches the song's audio (no account, no cookies). Songs on the wish list are tried again in the background, which sends the same things (no new search text) at most 30 times a day and never while your own downloads run; empty the wish list to stop it. |
| Soulseek (off by default) | the Soulseek server and other Soulseek users; github.com once each, for slskd and sockseek | Only after you turn Soulseek on and continue past its notice, then when a Get, a "Get album" or a wish list try looks for music. The Soulseek server and the users who answer receive the song's artist and title as search words, or the album's artist and title for "Get album". The people you download from can see your IP address while you download. Your Soulseek name signs in; its password stays in Windows Credential Manager. For "Get album" it is handed to sockseek in a settings file made for that run, inside AETHER's data folder, deleted when the run ends. Nothing is shared unless you choose one folder. The first time each is needed, slskd (the Soulseek program for single songs, about 56 MB) and sockseek (the Soulseek program for whole albums, formerly sldl) are downloaded from their official GitHub releases (github.com/slskd/slskd and github.com/fiso64/sockseek), each checked against a pinned SHA-256 before it runs. They run on this PC only while Get needs them, one at a time. |
| Your own music server | Your Subsonic, Jellyfin or Plex server | Browsing, searching and the songs you play or keep. If you allow it, plays of kept songs are reported to your server by song id. Plex sign-in happens on plex.tv. |
| Playlists from a sentence (language model) | The model provider you choose, with your own key | When you ask: your sentence, the search help, your genre names and the decades. Never your songs, playlists or listening history. |
| Casting to a speaker or TV | Devices on your home network | The queue's files, to the speaker or TV you pick. Nothing leaves your home network. |
| Second screen | Devices on your home network | The cover, lyrics and progress, only to devices on your home network that enter the code shown. |

The services above have their own privacy policies, which apply to what they receive. We do not
receive copies of anything sent to them.

## Buying AETHER Plus

Plus is sold in the AETHER Discord server. To make your key we keep a record of each sale (the
"order ledger") with:

- the licence id;
- the PC codes the key was made for (a code AETHER shows you, made from a Windows setting through
  a one-way hash; it identifies the PC's Windows installation, not you);
- the date of the sale, and how payment was received and its payment reference;
- your Discord name, so we can reply to you about your key.

We use the ledger only to make keys, replace a key for a second or reinstalled PC, handle refunds
and stop a key that has been refunded or shared. We keep it for as long as your licence exists and
as long as United States tax and accounting rules require. We never sell it or share it, except where
the law requires. Your conversation with us in Discord is also covered by Discord's privacy policy.

Your Plus key is checked on your PC; AETHER never contacts us or anyone else to check it.

Where AETHER offers to buy Plus from inside the app, it contacts our key service only during a
purchase you started: it opens our buy page in your browser with your PC code and a one-time code,
then, while the upgrade screen is open (for up to 30 minutes, or until you press Cancel), asks every
few seconds whether that purchase is paid, sending only the one-time code, so your key arrives in
AETHER by itself. We keep only a one-way hash of the one-time code, with the checkout it started,
and clear it within two days. We also count, per day, how many people open the buy page and start a
checkout: only the numbers, never an IP address, PC code or anything else about the visit.

## The AETHER website

The website (aeiousy.github.io/Aether) has no account, no forms and no cookies. It counts visits
with GoatCounter, which sets no cookies and keeps no personal data: it records the page visited,
the site that linked to it, the browser and screen size, and the country worked out from the IP
address, which is not stored. Clicks on the Download, Discord, GitHub and Plus buttons are counted
the same way. Nothing is counted when the counter is blocked. The site is hosted on GitHub Pages,
so GitHub receives the usual request details (such as your IP address) when you open a page. Links
to the Discord server and to GitHub leave the site, and those sites' own privacy policies apply.

## Children

AETHER is not directed at children under 13. We do not knowingly collect anything about them.

## Your rights

You can ask us what we hold about you (normally only the order ledger entry above), ask for a
copy, or ask us to correct or delete it where the law allows, by messaging us on the AETHER Discord server
(https://discord.gg/pSZSHMmQxJ). You
can delete everything AETHER keeps on your PC by uninstalling it and deleting its folders.

## Changes

If this policy changes, the new version comes with the next release of AETHER and is posted with
the release notes.

## Contact

- Support, privacy and legal requests: the AETHER Discord server, https://discord.gg/pSZSHMmQxJ
