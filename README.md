# Slidown

<img alt="macOS" src="https://img.shields.io/badge/macOS-14%2B%20%7C%20Tahoe-blue">
<img alt="Version" src="https://img.shields.io/badge/version-5.0.1-brightgreen">
<img alt="No ads" src="https://img.shields.io/badge/ads-none-brightgreen">
<img alt="Powered by" src="https://img.shields.io/badge/powered%20by-yt--dlp-red">

<p align="center">
  <img src="screenshots/main.png" width="760" alt="Slidown 5.0">
</p>

**Slidown** is a native macOS app for downloading video, audio, and subtitles with zero friction — paste a link, pick what you need, done. Built from the ground up in SwiftUI with a clean native macOS interface, automatic light/dark appearance, and no terminal commands required.

Under the hood, Slidown wraps **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**, **FFmpeg**, and **Deno**, handling binaries, updates, queue management, audio tracks, and subtitles automatically.

### What's new in 5.0.1
- **Critical audio fix:** fixed format-selector precedence so every video with audio always downloads and merges its real audio track (never mute video-only files)
- **Real audio track identification:** detects which audio tracks actually exist per video (separate tracks, embedded muxed audio, or silent video), accurately separates original vs. YouTube AI-dubbed tracks, prefers clean non-DRC AAC, and never invents missing tracks or languages
- **Verified & lossless multi-audio:** probes downloaded files with FFmpeg to verify audio presence, tags only real streams losslessly (`-c:a copy`), fixes QuickTime/Final Cut multi-track playback disposition, and fixes clip trimming SSL on macOS

See full history in [CHANGELOG.md](CHANGELOG.md).

### Highlights from 5.0.0
- **Complete native redesign:** open canvas without sidebar clutter, floating paste capsule, direct Format / Audio / Subtitles recipe bar, real video thumbnails with integrated progress, and native macOS Settings (`⌘,`)
- **Unified macOS app icon:** redesigned icon matching across Dock, Finder, and in-app views
- **Flexible subtitles:** download video with embedded subtitles, separate `.srt` files, both, or **subtitles only** (skip video download), with language selection and auto-generated captions support
- **Multi-language audio channels:** choose Automatic (system language), Original audio (avoids AI auto-dub), **Multi-audio PT + EN + ES**, or pick exact tracks per video before downloading
- **Synced multi-track export:** embeds ISO language-tagged audio tracks (`por`, `eng`, `spa`) inside the video and optionally saves synced sibling audio files (`.pt.m4a`, `.en.m4a`, `.es.m4a`) alongside it
- **Clip trimming & queue controls:** download specific time ranges, pause/resume items, drag completed files directly to Finder or Final Cut Pro, and search the persistent queue
- **Upgraded Wi-Fi Remote Access:** send links from any phone or browser on the same network, pick audio/subtitle options remotely, and track live Mac download progress

### Screenshots

<table>
<tr><td align="center"><b>Downloads & Recipe Bar</b></td><td align="center"><b>Audio Channels & Subtitles</b></td></tr>
<tr>
<td><img src="screenshots/1.png" width="380"></td>
<td><img src="screenshots/2.png" width="380"></td>
</tr>
<tr><td align="center"><b>General Settings</b></td><td align="center"><b>Updates & Internal Tools</b></td></tr>
<tr>
<td><img src="screenshots/3.png" width="380"></td>
<td><img src="screenshots/4.png" width="380"></td>
</tr>
<tr><td align="center"><b>Remote Access (Wi-Fi)</b></td><td align="center"><b>Interface Settings</b></td></tr>
<tr>
<td><img src="screenshots/5.png" width="380"></td>
<td><img src="screenshots/6.png" width="380"></td>
</tr>
<tr><td align="center" colspan="2"><b>Mobile page (opened from a phone on the same Wi-Fi network)</b></td></tr>
<tr><td colspan="2" align="center"><img src="screenshots/7.png" width="280"></td></tr>
</table>

<details>
<summary>Dark mode</summary>
<table>
<tr><td align="center"><b>Downloads & Recipe Bar</b></td><td align="center"><b>Audio Channels & Subtitles</b></td></tr>
<tr>
<td><img src="screenshots/1b.png" width="380"></td>
<td><img src="screenshots/2b.png" width="380"></td>
</tr>
<tr><td align="center"><b>General Settings</b></td><td align="center"><b>Updates & Internal Tools</b></td></tr>
<tr>
<td><img src="screenshots/3b.png" width="380"></td>
<td><img src="screenshots/4b.png" width="380"></td>
</tr>
<tr><td align="center"><b>Remote Access (Wi-Fi)</b></td><td align="center"><b>Interface Settings</b></td></tr>
<tr>
<td><img src="screenshots/5b.png" width="380"></td>
<td><img src="screenshots/6b.png" width="380"></td>
</tr>
<tr><td align="center" colspan="2"><b>Mobile page (opened from a phone on the same Wi-Fi network)</b></td></tr>
<tr><td colspan="2" align="center"><img src="screenshots/7b.png" width="280"></td></tr>
</table>
</details>

### Installation
1. Download `Slidown.zip` from the latest [Release](../../releases/latest)
2. Unzip and drag `Slidown.app` into your Applications folder
3. Future updates can be installed directly from **Settings → Updates** inside the app

### Requirements
- macOS 14 or later (Apple Silicon)
- Internet connection for fetching internal tools and media

### No ads, ever
Slidown shows no ads, collects no data, and includes no tracking. It is a personal utility built for everyday use.

### Disclaimer
Slidown is a technical convenience tool. Responsible use — respecting copyright and each site's terms of service — is solely the responsibility of the user.
