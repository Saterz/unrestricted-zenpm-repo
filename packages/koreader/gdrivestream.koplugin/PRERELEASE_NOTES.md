# v1.16.0-beta.1 · 2026-12-07

## GDriveStream v1.16.0-beta.1

### Cross-Device Highlights & Annotation Sync
- **Google Drive AppData Sync:** Added encrypted cross-device highlight and position synchronization using Google Drive's private `appDataFolder`.
- **Conflict Resolution Dialogs:** Implemented interactive position conflict resolution prompts allowing users to choose between conflicting device positions.
- **Tagged Highlights & Colors:** Added support for colored highlight tags (`Quote`, `Idea`, `Question`, `Vocabulary`) with global deletion propagation across devices.
- **Export Capabilities:** Added automated weekly export plus manual export to Markdown and CSV/JSON formats.
- **Extras Menu Integration:** Added option in KOReader and Android extras menus to extract and sync native `.sdr` sidecar highlights.
- **PWA Dashboard & Background Sync:** Added a centralized highlights tab in the Web PWA reader and 15-minute background sync with transient M3 snackbars and e-ink status indicators.
- **Version Bump:** Updated plugin metadata to `1.16.0-beta.1` and Android app to version 15 (`1.16.0-beta.1`).

# v1.15.0-beta.5 · 2026-12-07

## GDriveStream v1.15.0-beta.5

### KOReader UI Polish & Design Token Consistency
- **Menus & Dialogs:** Polished main menu, drive browser menu, volume slider, speed presets, and sleep timer dialogs across KOReader.
- **Track & Chapter Lists:** Verified touch targets, typography hierarchy, and shared 4-px spacing token alignment (`space-1` to `space-7`).
- **Lua Testing:** Added TEST 39 covering UI initialization and token consistency.
- **Version Bump:** Updated plugin metadata to `1.15.0-beta.5` and Android app to version 13 (`1.15.0-beta.5`).

# v1.15.0-beta.4 · 2026-12-07

## GDriveStream v1.15.0-beta.4

### New Features & Improvements
- **Queue Reorder (Android):** Added `PlaylistOrder` utility with unit tests and `PlayerControllerViewModel.moveTrack()` supporting real-time Media3 item reordering and optimistic UI updates. Added 48 dp overflow menu button on every track row in the Tracks tab with an interactive dialog (`Play`, `Move Up`, `Move Down`, `Cancel`).
- **Queue Reorder (KOReader):** Added `Audio:moveTrack()` supporting playlist reordering while preserving current track index and progress, plus menu hold (`onMenuHold`) with `ButtonDialog` options (`Play`, `Move up`, `Move down`).
- **Lua Testing:** Added TEST 38 covering `moveTrack` behavior.
- **Version Bump:** Updated plugin metadata to `1.15.0-beta.4` and Android app to version 12 (`1.15.0-beta.4`).

# v1.15.0-beta.3 · 2026-12-07

## GDriveStream v1.15.0-beta.3

Third beta: the audiobook set. Chapter-end sleep and bookmark notes on Kindle and Android.

### Sleep timer
- New **End of chapter** option on Kindle (Now Playing sleep menu) and Android (the Sleep chip cycles through it).
- The engine pauses at the end of the current chapter instead of playing into the next one; the status line shows "Sleep at end of chapter".
- On Android the check runs in the playback service, so it works with the screen off; seeking while armed re-targets the chapter end.
- If the track has no embedded chapters, the timer turns itself off with a message instead of pausing immediately.

### Bookmarks with notes
- **Kindle:** adding a bookmark now opens an optional note prompt. Long-press a bookmark for **Jump / Edit note / Delete** instead of deleting immediately. Notes are saved through a new `Config:updateAudioBookmark` and synced like other bookmark data.
- **Android:** the existing bookmark dialog already accepts a label/note; the bookmark list shows it as the title and still supports jump/delete.

### Chapters
- Kindle already had a chapter list with timestamps, chapter skip and chapter ETA; this beta wires chapter-end sleep into the same chapter data.
- Android's chapter list (from the Kindle LAN endpoint) now drives the chapter-end sleep target.

### Tests
- New Lua TEST 37: chapter sleep flag in status, clearing it, bookmark note update and rejection of a missing bookmark.
- New Kotlin `SleepTimerStateTest` for the sleep-mode labels.

CI is green on the final commit: LuaJIT suite, Android unit tests, and Compose smoke tests on API 29 phone, API 34 phone and API 34 tablet. Beta version: `1.15.0-beta.3` (Android versionCode 11).

# v1.15.0-beta.2 · 2026-12-07

## GDriveStream v1.15.0-beta.2

Second beta of the v1.15 line: faster browsing and a richer Continue/history view on every surface.

### Android
- Folder listings now use an in-memory LRU cache (16 folders, 5-minute freshness) with **stale-while-revalidate**: revisiting a folder shows the previous listing instantly and refreshes in the background.
- The cache is keyed by provider, account, folder and normalised search query, so accounts and searches never collide.
- **Prefetch:** after a listing loads, up to two subfolders are warmed in the background so opening them is instant. Best-effort, bounded, and never written to disk.
- The Refresh button and error Retry now force a fresh network listing.
- If a background refresh fails, the cached list stays on screen with a soft warning instead of an error page.
- **Continue Listening** rows now show a percent badge, time left in the current track, and how long ago you last played the book (in addition to track position, duration, speed, device and Done).

### Kindle (KOReader)
- **Recently Played Audiobooks** now shows progress percent, playback speed, source device, last-played time, and bookmark count.
- Long-press an audiobook in that list to remove it from listening history (with confirmation).
- **Recently Streamed Books** now shows when each book was last opened.

### PWA / phone player
- **Continue Listening** rows now have a progress bar, percentage, time left in track, and last-played time.
- Service-worker shell cache bumped so installed PWAs pick up the new UI.

### Tests
- New Kotlin `FolderCacheTest` (key normalisation, TTL/stale entries, LRU eviction, invalidation).
- New `relativeTime` unit test.
- New Lua TEST 36 (relative-time buckets, recent audiobook metadata, history removal).

CI is green on the final commit: LuaJIT suite, Android unit tests, and Compose smoke tests on API 29 phone, API 34 phone and API 34 tablet. Beta version: `1.15.0-beta.2` (Android versionCode 10).
