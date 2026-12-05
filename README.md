# AETHER

A music player for Windows that turns your own music into something to watch. It plays the files
on your PC, and your own music server, through a sound engine built for listening, and fills the
window with the cover: covers to swipe through in nine different ways, large lyrics timed to the
singing, and a background that moves with the music.

- **Your music, played properly**: FLAC and the other common formats, gapless albums, Sound Check
  (the same loudness for every song), an equalizer with AutoEq headphone presets, and a bit-perfect
  Pure mode for your DAC.
- **Lyrics** that fill word by word as they are sung, from your files or found online, with
  translations, furigana and lines in Latin letters for Japanese, Korean and Chinese songs, and a
  karaoke mode that turns the singer down.
- **A library that looks after itself**: playlists and smart playlists, history and statistics, an
  Organizer that tidies tags and covers, and backups every day.
- **Yours to shape**: lyric styles, scenes, glass and color, and pages you can rearrange.

No account, no ads and no tracking. Music videos for the wallpaper are on from the start (one
switch turns them off); every other online feature is off until you switch it on, and each one
says what it sends: see `PRIVACY.md`.

## Install

1. Open **Releases** on this page and download `AETHER_<version>_x64-setup.exe` from the newest
   release.
2. Run it. AETHER installs for your Windows user only; it doesn't need administrator rights.
3. The installer is not signed yet, so Windows may show **"Windows protected your PC"**. Click
   **More info**, then **Run anyway**.

Windows 10 or 11, 64-bit. AETHER uses Microsoft's WebView2, which Windows 11 includes and most
Windows 10 PCs already have.

**Checking the download (optional).** Each release lists the installer's SHA-256 and has it in a
`.sha256` file. In PowerShell, in the folder you downloaded to:

```powershell
(Get-FileHash -Algorithm SHA256 .\AETHER_<version>_x64-setup.exe).Hash.ToLower()
```

The line it prints should match the release's.

To uninstall: Windows Settings → Apps → AETHER → Uninstall. Unless you choose to delete the
application data there, your library and settings stay on your PC in case you come back.

## AETHER Plus

AETHER is free and complete. **Plus** adds extras, such as song analysis and AutoMix, more cover
styles, a second room, a second screen, party mode and your own music server, for **one payment,
for good**: every later version is included.

Plus is sold in the AETHER Discord server: https://discord.gg/pSZSHMmQxJ. Copy **Your PC code** from
Settings → Plus, privacy & about and give it with your purchase; you get a key made for that PC. One purchase
covers **two PCs**, there is no account, and the key works offline. Refunds within 14 days, no
reason needed: see `TERMS_OF_SALE.md`.

## Help

Ask in the AETHER Discord server: https://discord.gg/pSZSHMmQxJ. If something goes wrong,
**Copy a report** in Settings copies a report to paste there, with file paths, device names and
tokens left out; AETHER never sends it anywhere by itself. Each release's notes list what is new
and what is known not to work yet.

## The fine print

- Licence agreement: `EULA.md` (the installer shows it too).
- Privacy policy: `PRIVACY.md`. Terms of sale for Plus: `TERMS_OF_SALE.md`. All three are also in
  AETHER, under Settings → Plus, privacy & about.
- AETHER uses open-source software; the notices are installed with it (`THIRD_PARTY_NOTICES.txt`).
