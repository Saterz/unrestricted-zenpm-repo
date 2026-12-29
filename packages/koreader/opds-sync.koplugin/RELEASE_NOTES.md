# v2.0.0 · 2026-12-20

V2 improves downloading performace while cleaning up the codebase/features to gear the plugin for a sync/download workflow.

### Added

- Per-catalog *Create collection* toggle that creates a KOReader collection for the synced catalog/manually downloaded books.

### Changed

- Renamed from OPDS Plus to OPDS Sync.
- Sync downloads run in parallel with aggregate progress; batch files are staged until complete.
- Per-catalog book tracking is unified for sync and mirror sync.

### Removed

- Page streaming, in-app updates, authentication discovery, search and facets, default catalogs, appearance settings, the manual download queue, and sync size/file-type/server-filename options.

### Fixed

- Download live indicator not updating on android.

# v1.7.0-t4rra.1 · 2026-11-15

**This is the first release of the t4rra fork** of [greywolf1499/opds_plus.koplugin](https://github.com/greywolf1499/opds_plus.koplugin). 

**Update from within KOReader**: **OPDS Plus Catalog → Settings → Updates → Check for updates**, or install by hand.
Neighboring-cover prefetch and streaming progress writes are both **off by default**.
OAuth login and downloaded-book progress synchronization are not included.

### Added

- **Catalog Metadata Saved with Downloads**: Downloaded books now get the catalog's title, authors, series, series index, language and description written as KOReader custom book metadata — helps formats like comics (CBZ). Preexisting/custom metadata preserved.
- **Live Download Progress**
- **Mirror Sync**: A per-catalog **Mirror Sync** checkbox in the Edit dialog. Books removed from catalog on server are deleted locally on sync. Tracked via a manifest in sync folder (`.opds_plus_mirror.lua`) so it only touches its own files.

### Fixed

- **Book Information Shows Downloaded Metadata**: Downloading a book now drops its stale cover browser book information (SQLite cache), as KOReader does after a metadata edit, so the next view re-extracts it with the saved title, authors, series, series index, language and description instead of showing "N/A" next to the names we wrote.

### Changed

- **One Sync Summary at End of Sync**
- **Compact Sync Summary**
- **Truncated Progress Notice Titles**
- **Sync Queue Cleanup**: Books of catalogs no longer flagged for sync are dropped from the persisted sync queue, duplicate queue entries for the same book are dropped (newest wins), and mirror manifests of catalogs no longer set to Mirror are forgotten (files untouched).
- **Moved Menu to Search Page**

# v1.2.1 · 2026-04-14
