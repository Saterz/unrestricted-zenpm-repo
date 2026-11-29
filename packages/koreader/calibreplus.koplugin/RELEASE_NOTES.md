# v0.0.1 · 2026-06-24

## Calibre+ v0.0.1

First release of Calibre+, a KOReader plugin to browse a calibre library directly from `metadata.db`.

### Features

- Browse entire calibre library without sync
- Filter by title, author, or tag (`tag:fiction`, `tag:mystery alpha`)
- Sort by title, date added, or published date  
- Hold a book to see full metadata and tap tags to filter
- Preferred format setting (ask / EPUB / PDF)
- Fast path entry (type a folder path directly) for slow e-ink folder pickers
- Database cached to fast internal storage so SD-card libraries open quickly
- Dispatcher action (`Browse calibre library`) assignable to a gesture or Quick Menu

### Installation

1. Download `calibreplus.koplugin-v0.0.1.zip` from this release.
2. Extract it into KOReader's `plugins/` directory so the path is `plugins/calibreplus.koplugin/`.
3. Restart KOReader.

The plugin appears under **Tools → More tools → Calibre+**.

### Requirements

KOReader 2023.10 or later.
