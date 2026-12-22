# Lerio: free Spotify alternative for Windows, macOS, Linux, Android & the web

![Lerio music player for Windows, macOS, Linux, Android and the web — home feed with Jump back in, library sidebar, now-playing panel and player bar](docs/screenshots/home.jpg)

**Lerio is a free music player for Windows, macOS, Linux, Android and the web: the YouTube Music catalog and your own files in one app, with no ads, no subscription and word-synced lyrics.** Bring your Spotify playlists over, listen together with friends in Rooms, climb the monthly ranks, talk with friends, and keep your library in sync across your phone, your computer and the web.

**[Download](#installation)** · **[Web player](https://open.lerio.cc.cd)** · **[Releases](https://github.com/Zyfanity/lerio-releases/releases)** · **[Patch notes](#whats-new-in-v123)**

[![Latest release](https://img.shields.io/github/v/release/Zyfanity/lerio-releases?label=release&color=74ff9e)](https://github.com/Zyfanity/lerio-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Zyfanity/lerio-releases/total?label=downloads&color=74ff9e)](https://github.com/Zyfanity/lerio-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20·%20macOS%20·%20Linux%20·%20Android%20·%20Web-74ff9e)](#installation)

---

## What's new in v1.2.3

- **Lerio on Android** — new app for Android 7.0 and later. Music keeps playing in the background, with the song on the lock screen and in the notification shade. Download songs for offline listening, sign in with Google, connect Spotify, and use Rooms, messages, the leaderboard and ranks on your phone.
- **Lerio Web** — open [open.lerio.cc.cd](https://open.lerio.cc.cd) in a PC or Mac browser. Sign in with Google, connect Spotify, and sync your account with the desktop and Android apps. Phone browsers show "Mobile is not allowed".
- **Linux packages** — AppImage, deb and rpm for x64 and ARM64, with an app menu entry, icon, link support, and an AppArmor profile so Chromium's sandbox works on Ubuntu 24.04 and later.
- **Monthly ranks and leaderboard** — eight ranks from Bronze to Archnemesis, based on the time you listen each month. Ranks reset on the 1st. New accounts start at Bronze.
- **Fixes** — phone downloads keep their real format and extension; listening time counts by your local date; opening a chat marks its messages as read and unread counts are correct; the Android Back button closes panels first; offline seeking on Android is fixed; Spotify stays connected on the web after you sign out; Google sign-in works for accounts that already exist; large profile photos are resized before upload.

[Release notes](https://github.com/Zyfanity/lerio-releases/releases/tag/v1.2.3) · [Download v1.2.3](#download-the-app)

## What is Lerio?

Lerio is a music player for Windows, macOS, Linux, Android and the web, built with Electron, React and TypeScript. It streams YouTube Music's public catalog without a YouTube Music sign-in, plays your own files (MP3, M4A/AAC, FLAC, WAV, OGG and Opus) in the same library, and wraps both in a proper player: one queue, word-synced lyrics, playlists, a mini player, listening stats and keyboard shortcuts. On a phone, the Android app brings the same library and account with you. In a PC or Mac browser, the web player needs no install.

It ships natively on Windows, macOS and Linux from one codebase, plus the Android app and the web player.

**Highlights**

- **YouTube Music everywhere** — a home feed that learns from the songs you finish and skip, Explore with moods, genres and podcasts, and search across songs / videos / albums / artists / playlists, all without an account
- **Word-synced lyrics** — the current line (and word) highlighted in time with the music, auto-scrolling, click any line to jump; 13 lyric sources, including LRCLIB and Musixmatch, with timing you can nudge per song
- **Rooms** — listen together with up to 10 people, you included, everyone hearing the same song at the same moment on their own device
- **Spotify playlists** — connect Spotify to see your playlists and Liked Songs, or paste a public playlist link or a list of songs, and Lerio finds each one on YouTube Music
- **Endless AutoPlay** — when the queue runs out, songs that fit keep the music going
- **Fullscreen Now Playing** — big artwork, queue and lyrics in one view, with optional moving covers (PC, Mac and web)
- **Mini player (picture-in-picture)** — a compact always-on-top window that stays out of the way, and folds into a slim bar
- **Local music library** — import folders, get albums/artists/sorting, with non-music audio (voice notes, clips) filtered out
- **Downloads** — save songs to play offline, with live progress and your choice of folder and quality on desktop
- **Replay** — your listening counted by week, month, year or all time: top artists and songs, minutes, your streak and the hour you listen most
- **Monthly ranks and leaderboard** — Bronze, Silver, Gold, Platinum, Diamond, Onyx, Nemesis and Archnemesis, plus a leaderboard for music heard, streaks and invites
- **Friends and messages** — profiles, friend requests and direct messages, with unread counts and read marks
- **Sound** — a 10-band equalizer, volume leveling, crossfade up to 12 seconds with beat-aware Automix, skip silence, pitch-preserving playback speed, a sleep timer and an output device picker
- **Updates in the app** — Lerio tells you when a new version is out; on Windows it installs from inside the app
- **Windows integration** — media keys and the SMTC media overlay, close to the tray (the music pauses), custom title bar, right-click context menus
- **macOS integration** — native traffic lights, a real app menu with playback controls, close-to-hide playback, Keychain-backed secrets
- **Linux integration** — an AppImage, a deb and an rpm for x64 and ARM64, with an app menu entry, icon and link support, and Chromium's sandbox kept on under Ubuntu 24.04's restrictions
- **Android app** — background playback with lock screen and notification controls, offline downloads, Google sign-in, Spotify connect, Rooms, messages and ranks
- **Web player** — the full player in a PC or Mac browser, at [open.lerio.cc.cd](https://open.lerio.cc.cd)

## A free Spotify alternative

Lerio is for people who want a full music player without ads or a subscription. Everything in it is free: streaming from the YouTube Music catalog, your own files, word-synced lyrics, playlists, Replay, ranks and Rooms. There is no paid tier.

- **Bring your playlists.** Paste a public Spotify playlist link, or a list of songs one per line as `Artist - Title`, and Lerio finds each song on YouTube Music. CSV exports from Exportify or TuneMyMusic work too, and any song it can't find is listed as *Not on YouTube Music*. You can also connect Spotify to read your playlists and Liked Songs directly.
- **Not a Spotify player.** Lerio doesn't play Spotify's catalog, and importing a public link needs no Spotify sign-in. Reading Spotify's pages and the Spotify connect feature are not official Spotify features, so they may stop working, and Spotify's terms do not allow them.

## Listen together in Rooms

A Room lets up to 10 people, host included, hear the same song at the same moment, each on their own device. One person starts a Room and shares its six-character code or an invite link; the others join from Lerio. Anyone can play, pause, skip or change the shared queue of up to 100 songs, unless the host turns on **Only the host controls the music**. Each device checks its place every few seconds and corrects itself when it drifts more than about a second.

Everyone needs a free Lerio account. Songs from your own music folders can't play in a Room, and there's no chat in Rooms, so talk over a call while you listen. Rooms work on Windows, macOS, Linux, Android and the web.

## Screenshots

Captured on the Windows edition — the macOS edition shares this same interface behind native Mac chrome (traffic lights, app menu bar), and the Linux edition looks like the Windows one.

### The player

![Lerio artist page with top songs, play controls and the persistent player bar](docs/screenshots/artist.jpg)

Album pages, artist pages and the persistent player bar: every view keeps playback, the queue and lyrics one click away.

### Fullscreen

![Lerio fullscreen now-playing view with album artwork, audio visualizer and word-synced lyrics](docs/screenshots/fullscreen.jpg)

Click the artwork in the player bar (or press <kbd>N</kbd>) for a cinematic view: large artwork, a live visualizer, the queue and word-synced lyrics — all tinted by the colors of the current track.

### Mini player

![Lerio mini player picture-in-picture window floating over the desktop, playing Self Aware by Temper City](docs/screenshots/miniplayer.jpg)

The mini player is a real picture-in-picture window: always on top, resizable, with playback controls on hover. A button at the top folds it into a slim bar with the cover, the song, like, previous, play and next. Work in something else and keep the music one glance away.

### Lyrics

![Lerio synchronized lyrics interface with the current word highlighted](docs/screenshots/lyrics.jpg)

Lyrics open in the main view or the fullscreen player, highlight the current word, auto-scroll, and let you click any line to seek there. Lerio asks 13 lyric sources, including LRCLIB and Musixmatch, and prefers word timing, then line timing, then plain text. You can nudge the timing per song, and the app always shows which source it used.

### Search

![Lerio music search interface with songs, artists and albums results](docs/screenshots/search.jpg)

Search songs, videos, albums, artists and playlists from YouTube Music, with live suggestions as you type. Press <kbd>/</kbd> to jump to the search bar from anywhere.

### Queue & playlists

![Lerio queue panel showing now playing and next up tracks](docs/screenshots/queue.jpg)

A proper queue: see what's playing and what's next, reorder by drag, add with "Play next" or "Add to queue" from any track's right-click menu, and keep the music going with endless AutoPlay when the queue ends. Shuffle, repeat (off / all / one) and crossfade are one click away.

### Your library

![Lerio Liked Songs page under a wall of its covers, with play and shuffle](docs/screenshots/library.jpg)

Your library persists on disk and restores on launch: liked songs, your own playlists, downloads and listening history. If you sign in with a free Lerio account, it syncs between your phone, your computers and the web, and stays safe even if this device's app data is wiped.

### Local music

![Lerio Local Music page with imported folders under a wall of their covers](docs/screenshots/local-music.jpg)

Import folders from your PC and they sit beside your streaming library — full track lists, album and artist browsing, embedded artwork, and a filter that hides short recordings and voice notes.

### Downloads

![Lerio Downloads page with saved songs under a wall of their covers](docs/screenshots/downloads.jpg)

Save songs for offline listening, with live progress, an "Open folder" shortcut, a configurable download location and a choice of quality. Downloaded songs play from the file, with their title, artist and cover. On Android they are saved in `Downloads/Lerio`. On the web they go to your browser's Downloads folder.

### Replay

![Lerio Replay page for this month: minutes listened, plays, top artist and the hour you listen most](docs/screenshots/replay.jpg)

<p align="center"><img src="docs/screenshots/replay-card.jpg" alt="Lerio Replay story card with minutes listened, top songs and top artists" width="300"></p>

Replay counts your listening, and follows your Lerio account: minutes, plays, your top songs, artists and albums, your streak and the hour you listen most, by week, month, year or all time. **Share** turns it into a 1080 × 1920 card sized for a story.

### Settings

![Lerio settings, Sound section with streaming quality, volume leveling, output device and equalizer](docs/screenshots/settings.jpg)

Streaming and download quality, a 10-band equalizer, volume leveling and the output device, crossfade and Automix, skip silence, AutoPlay, pitch-preserving playback speed, lyric behavior, appearance (liquid glass, reduced motion) and local-music management — all in one settings page.

## Feature overview

| Feature | Lerio |
|---|---|
| Free: no ads, no subscription, no paid tier | ✅ |
| Streaming from YouTube Music (no YouTube Music sign-in) | ✅ |
| Search (songs / videos / albums / artists / playlists) | ✅ |
| Artist pages with top songs, recent releases and artist artwork | ✅ |
| Word- or line-synced lyrics from 13 sources, with click-to-seek | ✅ |
| Rooms: listen together with up to 10 people, you included | ✅ (free account) |
| Spotify connect and playlist import (public link or a list of songs) | ✅ |
| Monthly ranks (Bronze to Archnemesis) and leaderboard | ✅ |
| Friends, profiles and direct messages | ✅ (free account) |
| Fullscreen Now Playing view | ✅ PC, Mac, Web |
| Mini player (picture-in-picture) with a compact bar | ✅ Desktop |
| Queue with reorder, play next and endless AutoPlay | ✅ |
| Playlists, liked songs, listening history | ✅ |
| Playlist export and import (.m3u8, JSON) | ✅ |
| Local music library (MP3, M4A/AAC, FLAC, WAV, OGG, Opus) | ✅ Desktop |
| Downloads for offline listening | ✅ |
| Listening statistics (Replay) | ✅ |
| 10-band equalizer, volume leveling, output device picker | ✅ |
| Crossfade, Automix, skip silence, playback speed, sleep timer | ✅ |
| Update notices in the app | ✅ |
| Optional account: sync between phone, web, PC, Mac and Linux | ✅ |
| Windows media keys + SMTC overlay, close to tray (music pauses) | ✅ Windows |
| Native traffic lights & hidden-inset title bar | ✅ macOS |
| macOS menu bar with playback controls | ✅ macOS |
| Close-to-hide: music keeps playing, Dock restores | ✅ macOS |
| Keychain-backed secret storage | ✅ macOS |
| Apple Silicon + Intel builds | ✅ macOS |
| AppImage, deb and rpm packages, x64 + ARM64 | ✅ Linux |
| Background playback, lock screen controls and offline downloads | ✅ Android |
| Works in a PC or Mac browser with no install | ✅ Web |
| Keyboard shortcuts | ✅ Desktop |
| Artwork-driven ambient theming (dark) | ✅ |
| Lossless streaming | ❌ (streams play at the best quality YouTube Music offers Lerio; your own FLAC and WAV files play lossless) |
| Last.fm scrobbling | ❌ |
| iOS app | ❌ (Android only) |
| Light theme | ❌ (dark only, by design) |

## Why Lerio?

- **No ads, no subscription.** Everything is free — no paid tier, no locked features, no dark patterns.
- **One account, every device.** Start a song on your phone, open your library on your PC, or use the web player on any PC or Mac. Your library, playlists, settings, stats and profile stay in sync.
- **Two libraries, one player.** Streaming from YouTube Music and your own files, side by side, with the same queue, lyrics and downloads.
- **Listen together.** Rooms keep friends on the same song at the same moment, each on their own device.
- **No login required.** Guest mode keeps your data on this device; an account is optional, and only Rooms, friends and messages need one.
- **No telemetry.** Lerio has no analytics: your listening stats stay on your device, or in your own account if you sign in.

Lerio is not affiliated with or endorsed by YouTube, Google or Spotify.

## The macOS experience

On a Mac, Lerio behaves like a Mac app:

- **Native traffic lights.** The window uses the real macOS close/minimize/fullscreen buttons in their standard place; the UI leaves room for them instead of drawing fake ones.
- **A real menu bar.** Lerio · File · Edit · View · Playback · Window — with live playback checkmarks (Play↔Pause, Shuffle, Repeat), Settings… **⌘,**, backup import/export **⌘O**/**⌘S**, and Find **⌘F**.
- **Closing the window keeps the music playing.** Like Apple Music or Spotify: the red button (or **⌘W**) hides the window and playback continues; click the Dock icon to bring it back. **⌘Q** is the real quit.
- **Media keys and Now Playing.** Play/pause, next and previous respond to the keyboard's media keys, and the current track is published to the system Now Playing info.
- **Keychain-backed secrets.** Sign-in tokens are sealed with the macOS Keychain via Electron's safeStorage, not written as plain text.
- **Retina and Apple Silicon.** The UI is HiDPI-sharp, and native ARM64 and Intel builds ship together.

## Lerio on Android

Lerio for Android (Android 7.0 or later) brings the player to your phone:

- **Background playback.** Music keeps playing when the app is not in front, with the song on the lock screen and in the notification shade.
- **Offline downloads.** Saved songs are stored in `Downloads/Lerio` and play from the file.
- **The same account.** Sign in with Google to sync your library, playlists, settings, stats and profile with your computer and the web. Your profile shows on friends' lists and the leaderboard.
- **Everything else.** Rooms, friends and messages, ranks and the leaderboard, Spotify connect, synced lyrics and Replay work on the phone too.
- **Easy back navigation.** The Back button closes open panels and dialogs first, then goes back, then minimizes the app.
- **Updates in the app.** Lerio tells you when a new version is out and opens the APK download.

## Lerio Web

Open **[open.lerio.cc.cd](https://open.lerio.cc.cd)** in a browser on a PC or Mac. No install is needed.

- Sign in with Google, connect Spotify, and your library, playlists, settings, stats and profile sync with the desktop and Android apps.
- Downloads are saved to your browser's Downloads folder.
- The web player is for PC and Mac browsers only. Phone browsers show "Mobile is not allowed" — use the Android app on a phone.
- Spotify connect opens Spotify's sign-in page in a small window. If you prefer, use "Use a sign-in cookie instead" and paste the `sp_dc` cookie from `open.spotify.com`.

## Keyboard shortcuts

| Action | Windows & Linux | macOS |
|---|---|---|
| Play / pause | <kbd>Space</kbd> · media keys | <kbd>Space</kbd> · media keys |
| Seek ±5 s | <kbd>←</kbd> / <kbd>→</kbd> | <kbd>←</kbd> / <kbd>→</kbd> |
| Previous / next track | <kbd>Shift</kbd>+<kbd>←</kbd> / <kbd>Shift</kbd>+<kbd>→</kbd> | <kbd>Shift</kbd>+<kbd>←</kbd> / <kbd>Shift</kbd>+<kbd>→</kbd> |
| Volume · mute | <kbd>↑</kbd> / <kbd>↓</kbd> · <kbd>M</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> · <kbd>M</kbd> |
| Shuffle · Repeat | <kbd>S</kbd> · <kbd>R</kbd> | <kbd>S</kbd> · <kbd>R</kbd> |
| Queue · Lyrics · Now Playing | <kbd>Q</kbd> · <kbd>L</kbd> · <kbd>N</kbd> | <kbd>Q</kbd> · <kbd>L</kbd> · <kbd>N</kbd> |
| Focus search | <kbd>Ctrl</kbd>+<kbd>F</kbd> or <kbd>/</kbd> | <kbd>⌘</kbd>+<kbd>F</kbd> or <kbd>/</kbd> |
| Fullscreen Now Playing | <kbd>N</kbd> | <kbd>Ctrl</kbd>+<kbd>⌘</kbd>+<kbd>F</kbd> |
| Settings… | — | <kbd>⌘</kbd>+<kbd>,</kbd> |
| Import / export backup | — | <kbd>⌘</kbd>+<kbd>O</kbd> / <kbd>⌘</kbd>+<kbd>S</kbd> |
| Close window (keeps playing) | — | <kbd>⌘</kbd>+<kbd>W</kbd> |
| Quit | — | <kbd>⌘</kbd>+<kbd>Q</kbd> |

Shortcuts never hijack typing — they only fire when a text field isn't focused. On macOS, menu accelerators are deliberately transport-free so they can't steal keystrokes from the app.

## FAQ

**Is Lerio free?**

Yes. It's free, with no ads, no subscription and nothing behind a paywall. Accounts are free too, and only Rooms, friends and messages need one.

**Is Lerio a good Spotify alternative?**

If you want a free music player without ads, that's what it's built for: the YouTube Music catalog and your own files in one library, word-synced lyrics, playlists and Rooms for listening together, on Windows, macOS, Linux, Android and the web. It doesn't play Spotify's own catalog; your Spotify playlists come over from a connected account, a public link or a list of songs, and Lerio finds each song on YouTube Music.

**Is Lerio safe?**

Lerio has no telemetry or analytics: your listening stats stay on your device, or in your own account if you sign in. Every release lists SHA-256 checksums on GitHub, so you can confirm your download is the one this project built. The installers aren't code-signed yet, which is why Windows SmartScreen or macOS asks once before the first launch. Get Lerio only from this repository's [Releases page](https://github.com/Zyfanity/lerio-releases/releases) and the web player at [open.lerio.cc.cd](https://open.lerio.cc.cd).

**Does it need a YouTube Music Premium or Google account?**

No. Lerio streams YouTube Music's public catalog without a YouTube Music sign-in. A free Lerio account is optional: it keeps your library, playlists, settings, stats and profile in sync between your phone, computer and the web, and it's needed for Rooms, friends and messages. You can sign in with Google or with a username and password.

**Is this the official YouTube Music or Spotify app?**

No. Lerio is an independent player that uses YouTube Music as a streaming source. It is not affiliated with or endorsed by YouTube, Google or Spotify.

**Which platforms does it run on?**

Windows 10 and 11 (64-bit), macOS 13 Ventura or later on Apple Silicon and Intel, 64-bit Linux (x64 and ARM64) as an AppImage, a deb or an rpm, Android 7.0 or later (APK), and PC and Mac browsers at [open.lerio.cc.cd](https://open.lerio.cc.cd). There is no iPhone or iPad app.

**Can I listen to music together with friends?**

Yes, in a Room: up to 10 people, you included, hear the same song at the same moment, each on their own device. Share the six-character code or an invite link, and play from a shared queue of up to 100 songs. Everyone needs a free Lerio account, and songs from your own files stay out of Rooms.

**Can I connect or import my Spotify playlists?**

Yes. Connect Spotify to see your playlists and Liked Songs, or paste a public Spotify playlist link or a list of songs one per line as `Artist - Title`, and Lerio finds each song on YouTube Music. Any song it can't find is listed as *Not on YouTube Music*. Spotify connect and public page reading are not official Spotify features, so they may stop working.

**Can I play my own music files?**

Yes. Import up to 200 folders on desktop and Lerio plays MP3, M4A/AAC, FLAC, WAV, OGG and Opus files with their tags and cover art, in the same library as streaming. A non-music filter, on by default, keeps voice notes and recordings out.

**Can I save songs for offline listening?**

Yes. Downloaded songs play offline from the file. On desktop you choose the folder and quality. On Android they are saved in `Downloads/Lerio`. On the web they go to your browser's Downloads folder.

**Where do I download Lerio?**

From this repository's [Releases page](https://github.com/Zyfanity/lerio-releases/releases). The steps are under [Installation](#installation).

## Built with

**Application** — Electron · React 18 · TypeScript · Tailwind CSS · Zustand · Capacitor (Android)

**Streaming & audio** — youtubei.js (YouTube Music / InnerTube) · bgutils-js (BotGuard PO tokens) · music-metadata (local files)

**Accounts, sync and Rooms (optional)** — Supabase (sign-in, library sync, Rooms, friends and messages)

**Build & tooling** — Vite · esbuild · electron-builder (NSIS installer on Windows · DMG/ZIP for Apple Silicon and Intel on macOS · AppImage, deb and rpm for x64 and ARM64 on Linux) · Gradle (Android APK) · Cloudflare Workers (web player)

## Installation

### Download the app

Choose a package from [Lerio v1.2.3](https://github.com/Zyfanity/lerio-releases/releases/tag/v1.2.3).

| Platform | Download |
|---|---|
| Windows 10/11, x64 | [Installer](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio-Setup.exe) |
| macOS 13+, Apple Silicon | [DMG](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio-arm64.dmg) · [ZIP](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio-arm64.zip) |
| macOS 13+, Intel | [DMG](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio-x64.dmg) · [ZIP](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio-x64.zip) |
| Linux, x64 | [AppImage](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio-x86_64.AppImage) · [DEB](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/lerio_1.2.3_amd64.deb) · [RPM](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/lerio-1.2.3.x86_64.rpm) |
| Linux, ARM64 | [AppImage](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio-arm64.AppImage) · [DEB](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/lerio_1.2.3_arm64.deb) · [RPM](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/lerio-1.2.3.aarch64.rpm) |
| Android 7.0+ | [APK](https://github.com/Zyfanity/lerio-releases/releases/download/v1.2.3/Lerio.apk) |
| Web (PC and Mac browsers) | <https://open.lerio.cc.cd> |

On **Windows**, run `Lerio-Setup.exe` and follow the steps. If SmartScreen warns on the first run, choose **More info**, then **Run anyway**.

On **macOS**, check **Apple menu → About This Mac**. An Apple **Chip** means you need the Apple Silicon build. An Intel **Processor** means you need the Intel build. Open the DMG or extract the ZIP, then drag **Lerio** into **Applications**.

The app isn't notarized by Apple yet, so macOS blocks the first launch once:

- **macOS 15 Sequoia and later:** open Lerio, click **Done** on the warning, then go to **System Settings → Privacy & Security**, scroll down to "Lerio was blocked…" and click **Open Anyway**.
- **macOS 13–14:** right-click (Control-click) Lerio in Applications, choose **Open**, then **Open** again.

If macOS instead says **"Lerio is damaged and can't be opened"**, the download is fine — the builds aren't notarized. Run this once in Terminal, then open Lerio normally:

```bash
xattr -cr /Applications/Lerio.app
```

On **Linux**, pick the format for your distribution. Use `amd64` or `x86_64` on x64 computers, and `arm64` or `aarch64` on ARM computers.

- **Debian, Ubuntu, Linux Mint, Pop!_OS:** the `.deb`, then `sudo apt install ./lerio_<version>_amd64.deb`
- **Fedora, RHEL, openSUSE:** the `.rpm`, then `sudo dnf install ./lerio-<version>.x86_64.rpm` (openSUSE: `sudo zypper install …`)
- **Any distribution:** the AppImage, which needs no install: `chmod +x Lerio-x86_64.AppImage`, then run it

The deb and rpm put Lerio in your app menu with a `lerio` command, and on Ubuntu 24.04 and newer they add an AppArmor profile so Chromium's sandbox can run there.

On **Android**, open `Lerio.apk`. If Android asks, allow installs from this source.

Run Lerio, then pick **Continue with Google**, sign in with a username and password, or choose **Continue as guest** (data stays on this device).

Updates: Lerio tells you when a new version is out. On Windows, it downloads, checks and installs the update in the app. On other systems, **Download** opens the download page. On Android, it opens the APK download.

### Verify your download

Each release lists SHA-256 checksums on its release page. Compare your file with that list.

```powershell
# Windows (PowerShell)
Get-FileHash .\Lerio-Setup.exe -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 Lerio-arm64.dmg
# Linux
sha256sum Lerio-x86_64.AppImage
```

The installers aren't signed with a code-signing certificate yet, so Windows SmartScreen and macOS Gatekeeper ask for confirmation on first run (steps above) — the checksum list on the release page is the way to confirm the file you downloaded is the one this project built.

## Links

- Releases: <https://github.com/Zyfanity/lerio-releases/releases>
- Web player: <https://open.lerio.cc.cd>
- Latest Windows installer: <https://github.com/Zyfanity/lerio-releases/releases/latest/download/Lerio-Setup.exe>
- Latest macOS (Apple Silicon): <https://github.com/Zyfanity/lerio-releases/releases/latest/download/Lerio-arm64.dmg>
- Latest macOS (Intel): <https://github.com/Zyfanity/lerio-releases/releases/latest/download/Lerio-x64.dmg>
- Latest Linux AppImage: <https://github.com/Zyfanity/lerio-releases/releases/latest/download/Lerio-x86_64.AppImage>
- Latest Android APK: <https://github.com/Zyfanity/lerio-releases/releases/latest/download/Lerio.apk>

## Credits

Lerio is made by Armaan.

Lerio is not affiliated with or endorsed by YouTube, Google or Spotify.

Please use Lerio responsibly and in accordance with the terms of the services it accesses.
