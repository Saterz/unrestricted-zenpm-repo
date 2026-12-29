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

# v1.14.0 · 2026-12-07

## KOReader polish: player icons and wallpaper sleep screen

### Now Playing buttons use Material icons
- Every Now Playing button now shows its vendored Material Design icon (the decided icon source in `gdrivestream.koplugin/icons/`) beside its label: skip previous/next, ±skip-seconds, Bluetooth, volume/speed, sleep timer, tracks, chapters, bookmarks, stop and settings.
- Play/Pause uses white glyphs on the inverted black button and swaps with playback state; Volume/Speed likewise swaps between the volume and speed icons.
- If an icon or the SVG renderer is unavailable, buttons fall back to the previous plain-text labels — a button is never blank.

### Audio sleep screen shows the default KOReader wallpaper
- The sleep screen now sits over KOReader's default wallpaper: your configured screensaver image (book cover, custom image, or random/cycled folder), falling back to KOReader's bundled `resources/koreader.png` exactly like upstream.
- All features are retained unchanged: corner unlock sequence (1 → 2 → 3 → 4), Power-button unlock, backlight shutoff/restore, magnetic-cover (hall sensor) pause, keep-awake, swipe to seek ±skip, and two-finger tap to pause/resume — with the status text in a readable white box over the wallpaper.
- Cover art still shows on the Now Playing screen.

### Install
- **KOReader:** download `gdrivestream.koplugin.zip` below (or the full `GDriveStream-release.zip`).
- **Android:** download `GDriveStream-Audio.apk` below (version 1.14.0, rebuilt by CI for this release).

**Full changelog:** https://github.com/vyasvihaanv-cyber/gdrivestream.koplugin/compare/v1.13.0...v1.14.0

# v1.13.0 · 2026-12-07

## Read and listen, on any device

GDriveStream now has a full browser ebook reader alongside the audiobook player. The same PWA works on a desktop browser, phone, tablet, and the Kindle's built-in LAN page — no native reader app required.

### Browser ebook reader
- **Formats:** EPUB, PDF, MOBI/AZW3, FB2 and CBZ via the vendored [Foliate JS](https://github.com/johnfactotum/foliate-js) engine; TXT, Markdown and sanitised HTML via built-in readers.
- **Reading UI:** table of contents, paginated or scrolled flow, dark / light / sepia themes, text size, line spacing and justification.
- **Navigation:** keyboard shortcuts (`←`/`→`, `PageUp`/`PageDown`, `t` for contents, `Esc` to close), draggable progress bar and tap zones.
- **Continue Reading:** the new **Read** tab lists books in progress; the Library gains **All / Books / Audio** filters.
- **CBR:** detected with a clear message to convert to CBZ (browsers cannot unpack RAR).

### Two-way reading-position sync
- Position is written to the same `gdrivestream_progress_<fileId>.json` app-data snapshot the Kindle plugin already uses.
- When the newest snapshot comes from the web reader, KOReader ignores stale crengine xpointers and jumps to that percentage after opening the book.
- Reading on the Kindle keeps its native position authoritative; the browser resumes from it next time.

### Kindle LAN page
- The phone companion server now serves the vendored reader engine, PWA icons, manifest, service worker and privacy page without requiring the PIN, so the LAN and hosted readers share one codebase.

### Material 3 / design polish
- **PWA:** design tokens, larger touch targets, `:focus-visible` rings, motion with `prefers-reduced-motion`, accessible list rows and navigation, live-region toast, loading/empty/error states with retry.
- **Android:** Material 3 typography, shapes and light/dark colour schemes; fixed the Settings "Advanced" panel collapsing while typing.
- **KOReader:** Material SVG icon system with text fallback, restyled sleep screen, version bump to 1.13.0.
- Added `DESIGN.md` as the shared design spec and `docs/vendor/README.md` for asset attribution.

### Install
- **Android:** download `GDriveStream-Audio.apk` below.
- **KOReader:** use `gdrivestream.koplugin.zip` (or the full `GDriveStream-release.zip`).
- **Browser / desktop:** deploy `docs/` to Cloudflare Pages, or open the GitHub Pages site; pair by QR or API key.

**Full changelog:** https://github.com/vyasvihaanv-cyber/gdrivestream.koplugin/compare/v1.11.0...v1.13.0
