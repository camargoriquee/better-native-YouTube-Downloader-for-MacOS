# Changelog

All notable changes to **Slidown** are documented in this file.

## [5.0.2] - 2026-12-17

### Improved & Fixed
- Visual polish and layout fixes across app windows and the mobile page
- One-click Copy buttons for the Remote Access link and code
- Editing for custom site profiles in Advanced settings
- Cleaner defaults (Original audio, subtitles off), general stability, and fixed an internal file permission that could stall macOS Time Machine backups

## [5.0.1] - 2026-12-10

### Fixed
- **Mute downloads across YouTube and other sites:** fixed `yt-dlp` format-selector precedence (`(video)+(audio)` grouping with resolution-aware muxed fallback) so video-only streams are never downloaded without audio
- **Nonexistent / invented audio tracks:** Slidown now inspects every single-video link to identify only the real audio tracks that exist (separate tracks, embedded muxed audio, or genuinely silent videos), without forcing unavailable languages or displaying fake badges
- **Original vs. YouTube AI-dub detection:** properly classifies original tracks vs. dubbed tracks across multi-language YouTube videos and prefers clean non-DRC AAC streams
- **Shifting YouTube format IDs & cookies:** guards detected format IDs by language (`[format_id=...][language=...]`) with same-language fallbacks and reuses inspection cookie state
- **Playlist format pinning:** stops applying the first video's `format_id` to every video in a playlist
- **Post-download audio verification:** probes downloaded media with FFmpeg to guarantee audio streams are present (and automatically replaces previously downloaded mute files)
- **Multi-audio post-processing:** probes real stream count before tagging, uses lossless `-c:a copy` when already AAC, sets single default audio disposition for QuickTime / Final Cut Pro, and only exports synced sibling `.m4a` files when 2+ real audio tracks exist
- **Clip trimming SSL error on macOS:** passes `/etc/ssl/cert.pem` via `SSL_CERT_FILE` to bundled FFmpeg
- **Final path race condition:** drains remaining `yt-dlp` pipe output before post-processing

## [5.0.0] - 2026-12-08

### Added
- Complete native macOS SwiftUI redesign with open canvas, floating paste capsule, Format / Audio / Subtitles recipe bar, and native Settings (`⌘,`)
- Unified macOS app icon
- Flexible subtitles: separate `.srt`, embedded, both, or subtitles-only
- Multi-language audio channels (Automatic, Original, Multi PT + EN + ES, Choose on paste) with ISO language tagging and synced sibling audio export
- Clip trimming, queue search (`⌘F`), pause/resume, drag-to-Finder/Final Cut Pro
- Upgraded Wi-Fi Remote Access page with live Mac queue progress

## [4.27.0] - 2026-07-17

### Added & Fixed
- Apple signed and notarized app bundle
- Improved startup reliability and Apple Silicon binary verification
- One-click update check for the app and internal tools
- Refreshed download list spacing and layout
