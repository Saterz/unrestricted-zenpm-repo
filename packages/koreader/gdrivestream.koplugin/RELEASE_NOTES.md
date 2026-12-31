# v1.20.0 · 2026-12-31

## What's New in v1.20.0

### Mochy-Inspired Motion Physics
- **Interactive Now Playing Sheet:** 1:1 vertical drag dismissal driven by `Animatable` + velocity tracking, bending `SheetGrabber` curve during drag, and gentle depth scaling of the workspace beneath.
- **Breathing Cover & Squircle Play Control:** Cover art scales calmly between `0.89x` (paused) and `1.0x` (playing) over a slow-drifting dual radial `AmbientBackdropWash`; the center Play/Pause button morphs organically between circle and squircle (`22 dp` radius); skipping tracks slides artwork directionally; subtle GPU-only `pressDetent` feedback on interactive controls.
- **Animated Equalizer & Floating Mini-Player:** Live animated equalizer bars on playing tracks and the elevated Floating Pill Mini-Player with spring-backed horizontal/vertical swipe gestures.

### Anti-AI Tonal UI Rewrite (Android App & Phone PWA)
- **Borderless Tonal Elevation:** Replaced nested card-on-card outlines and heavy `1 dp` strokes with pure Material 3 surface contrast (`0.75 dp` hairlines retained only for true-black `AMOLED`).
- **Real Book Proportions & Typography:** Portrait `2:3` book cover art on synced ebooks and library document items alongside `1:1` covers for audiobooks, plus `tabular-nums` clocks so playback timestamps never jitter.
- **System-Native Grouped Controls:** Left-aligned editorial Welcome screen, subtle dot-separated single-line list metadata without badge stacks, plain slash-separated `/` Library breadcrumbs, borderless pill search bars, unified segmented tabs, and Pixel-style grouped Settings panels.

> **Note:** GitHub Actions is building and attaching `GDriveStream-Audio.apk`, `gdrivestream.koplugin.zip`, and `GDriveStream-release.zip` to this release automatically.

# v1.19.0 · 2026-12-31

## What's New in v1.19.0

### Android App (`GDriveStream-Audio.apk`, v18)
- **Adaptive Themes & Cover Ambient Glow:** Choose **System**, **Dark**, **AMOLED** (true black), or **Light** under Settings → Appearance, paired with cover-extracted ambient color washes and dynamic edge-to-edge system bar icons.
- **Minimal Top Bar, 3 Bottom Tabs & Floating Pill Mini-Player:** Dedicated **Home**, **Library**, and **Books** tabs with a compact connection status dot, plus a hover-style **Floating Pill Mini-Player** supporting tap-to-open, horizontal swipe to skip tracks, and swipe-down to pause & dismiss.
- **Full-Screen Now Playing Sheet:** Centered `232 dp` hero artwork with ambient gradient backdrop, double-tap left/right edges to skip, large centered transport controls, modal drawers for **Tracks / Chapters / Notes**, and a **Sleep Timer sheet** with `+5 min` extend & optional accelerometer **Shake-to-Extend**.
- **Home *Jump Back In* Hero & Library Upgrades:** Unified hero resume card on Home; `PullToRefreshBox`, **List / 2-column Cover Grid** toggle, clickable multi-level breadcrumb chips, filter/sort pills, and accessible 48 dp controls in Library.
- **Books & Notes Tab + Quote Cards:** Dedicated top-level **Books** workspace with **Read Queue / All / With Notes** filters and full-screen `HighlightsSheet` supporting chapter grouping, search, `.md` export, and **Share Quote Card PNG** generation.
- **Streamlined Welcome Screen:** Crisp vector brand logos for Google, Dropbox, OneDrive, and WebDAV alongside a prominent **Scan Kindle QR Code** pairing card.

### Phone PWA (`docs/index.html` & Kindle `phone_player.html`)
- Matching **System / Dark / AMOLED / Light** theme switcher, cover ambient color extraction, 184 px hero art with double-tap side skipping, Floating Pill Mini-Player above bottom navigation, modal Sleep Timer (`+5 min` extend), Home **Jump Back In** hero card, Library **2-column Cover Grid**, Sort toggle, clickable breadcrumbs, Refresh, and Quote Card copy/share buttons.

# v1.18.0 · 2026-12-22

## What's New in v1.18.0

### KOReader Plugin (`gdrivestream.koplugin/`)
- **On-Device Self-Diagnostics (Tier 1):** New `gds_diagnostics.lua` checks `/tmp` `tmpfs` status, cloud auth & sync config, Wi-Fi state, KinAMP / CLI audio player, LIPC Bluetooth telemetry, and bundled icons/PWA assets, exporting a redacted Markdown report to `koreader/settings/gdrivestream_diagnostics.md`.
- **Shared E-Ink Tokens & 3-Tier Grayscale Type Ramp:** New `gds_theme.lua` centralizes spacing, 44 px scaled touch targets, and grayscale type tiers across `gds_now_playing.lua`, `gds_sleep_screen.lua`, `gds_volume_slider.lua`, and `gds_browser.lua`.
- **Cross-Device Listening Stats & Gestures:** Accumulates listening seconds per day (`days`, `longest_streak`, `daily_goal_minutes`) synced via LAN `/api/state` & `/api/sync`, plus new Dispatcher gesture actions (`Cycle Sleep Timer`, `Reading Queue`).
- **WebDAV 1-Tap Presets:** Added quick presets for `Nextcloud`, `Synology NAS`, `Koofr`, `pCloud`, and `Custom / rclone` across `gds_web_setup.lua` and `gds_browser.lua`.

### Hosted & LAN PWA (`docs/index.html`, `docs/sw.js`)
- **Offline Audiobook Caching:** Service Worker `CACHE_OFFLINE` stores tracks for offline playback with HTTP `206 Partial Content` byte-range slicing (`Save Offline` button on Player + `Clear Cache` in Settings).
- **Shelf Filters, Synced Reading Queue & Highlights Viewer:** Filter books by **All**, **Reading**, **Queue**, **Completed**, and **Notes**, toggle synced queue stars (`★`/`☆`), and search or export KOReader highlights/notes to `.md`.
- **7-Day Listening Stats & Streak Card:** Tracks listening time, merges stats across Kindle/Android/PWA, and displays a 7-day chart modal.
- **Local / Apple Files Picker & WebDAV Presets:** Open local or iCloud-synced Files directly via `Open Local / iCloud`, plus 1-tap WebDAV presets.
- **Accessibility & Inline Form Validation:** Replaced interactive `<div onclick>` list rows with keyboard-accessible delegated handlers (`Enter`/`Space`) and added inline field validation (`.field-error`, `aria-invalid`, `aria-describedby`).

### Android App (`android/`, `versionCode = 17`)
- **Material 3 Color & Accessibility Polish:** Consolidated remaining color literals into `GdsColors`, enforced 48 dp touch targets, audited `contentDescription`s, and improved compact layout spacing down to 320 dp.
- **WebDAV 1-Tap Presets & Tier 1 Self-Diagnostics:** Added quick WebDAV preset chips and a redacted `On-Device Self-Diagnostics` check card in `SettingsScreen`.

### Verification
- LuaJIT Tests 1–43, bytecode compilation (all 24 Lua modules), Python OAuth helper tests, ZIP packaging, Node PWA script & SW checks, Android unit tests (`testDebugUnitTest`), lint (`lintDebug`), and `assembleRelease` all pass.

# v1.17.0 · 2026-12-21

### What's New in v1.17.0

Built on top of upstream v1.16.0 (`foliate` browser reader, Material 3 tokens, `gds_icons` SVG icons, `FolderCache`, `PlaylistOrder`, and `endOfChapter` sleep timer):

1. **Offline Audiobook Downloads (Android):**
   - Sequential download manager (`OfflineDownloadManager`) saving audiobooks locally under `filesDir/offline_audiobooks` with live download progress, queue state, manual removal/clearing, Wi-Fi-only toggle, and optional auto-delete when marked Done.
   - Seamless local-URI playback when offline files are available.

2. **Cloud-Direct Chapters, Folder Covers & Free External Cover Lookup:**
   - Range-based metadata reader (`AudioTagReader`) parsing ID3v2 (`APIC`, `CHAP`, `TIT2`) and MP4/M4B (`chpl`, `covr`) atoms directly over local files or HTTP Byte-Range requests (`HttpRangeFetcher`).
   - Layered disk-cached cover pipeline (`CoverArtManager`): offline local file -> folder image (`cover.*` / `folder.*`) -> Kindle LAN `/api/cover` -> cloud Range embedded artwork -> free zero-key **iTunes Audiobook Search API** & **Open Library Covers API** fallback.
   - Real book cover art displayed in Continue cards, Live Kindle card, MiniPlayerBar, Player Hero, Ebooks/Queue, Android notification artwork (`MediaMetadata`), Home-Screen Widget, and the Phone Companion PWA (`index.html` / `phone_player.html`).

3. **Audio FX & Home-Screen Mini-Player Widget (Android):**
   - **Voice Boost** (`LoudnessEnhancer`, 0 / +3 / +6 / +9 / +12 dB) and **Skip Silence** (`exoPlayer.skipSilenceEnabled`) controls in Player Speed/Audio drawer and Settings.
   - **Home-Screen Widget** (`PlayerWidgetProvider`) showing cover art/monogram, clock & playback speed, Rewind, Play/Pause, and Forward controls (with cold-start resume support).

4. **Synced Ebook Highlights & Reading Queue (Kindle + Android):**
   - Kindle plugin syncs `gdrivestream_reading_index.json` (highlights, notes, reading progress, and Reading Queue) via cloud AppData and exposes `reading_books`, `reading_queue`, and `/api/cover` via the Kindle Companion Server.
   - Android `Continue` screen adds Shelf Filters (`All`, `Offline`, `Kindle Books`, `Queue`) and a searchable **Ebook Highlights Viewer** with Markdown `.md` export.

> Release assets (`GDriveStream-Audio.apk`, `gdrivestream.koplugin.zip`, and `GDriveStream-release.zip`) are built and attached automatically by GitHub Actions.

# v1.15.0 · 2026-12-07

## GDriveStream v1.15.0 (Final Release)

### Summary of Release Train (v1.15.0)
- **Android UI & M3 Standards:** M3 Snackbars, 48 dp interactive touch targets, clean Compose layout across phones and tablets.
- **Folder Caching & Prefetch:** Intelligent folder cache, next-track RAM prefetch, and richer recent/history across Kindle, Android, and Web PWA.
- **Queue Management & Speed:** Playlist queue reordering (`PlaylistOrder` + `Audio:moveTrack`), speed presets, smart rewind, bookmarks with notes and markdown export.
- **KOReader Polish:** Unified dialogs, menu hold actions, 4-px spacing design tokens, and robust error handling.
- **Automated Testing:** 39 rigorous LuaJIT tests + Android unit tests + Compose emulator smoke test suite.
