# v1.1.0 · 2026-09-21

## Boldonic v1.1.0 — First Public Release

### Features
- **Smart bolding engine** — Configurable ratio (10–90%, default 40%) controls how many leading characters of each word get bolded
- **Two conversion modes:**
  - **Copy original** (default) — Creates `<book>_boldonic.epub` next to the original or in a chosen folder
  - **Replace original** — Overwrites the original file in place, preserving reading position & annotations
- **Flexible output** — Save copies next to the original or browse to any folder on the device
- **Full-screen dashboard** with three tabs:
  - **Convert A File** — Device-wide EPUB picker with search, multi-select, real titles
  - **Settings** — Ratio presets (Light/Medium/Strong/Custom), copy/replace mode, destination folder
  - **About** — Version & how-it-works guide
- **Persistent conversion log** — Tracks converted books by source path, survives plugin updates, works across destination folders
- **Duplicate protection** — Flags already-converted books, shows "Convert again" confirmation before overwriting
- **Duplicate detection across folders** — Log tracks by source book, not output path
- **Auto-scan on open** — Picker populates automatically on first open
- **Offline & private** — No network access, all processing on-device

### Installation
1. Download `boldonic.koplugin-1.1.0.zip`
2. Unzip into `koreader/plugins/` → `koreader/plugins/boldonic.koplugin/`
3. Restart KOReader

### Compatibility
- KOReader with `ffi/archiver` support (standard on recent builds)
- EPUB files only (no PDF, MOBI, etc.)
- Tested on Kindle Paperwhite 5 (KOReader nightly)
