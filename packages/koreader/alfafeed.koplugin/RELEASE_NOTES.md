# v1.0.0 · 2026-12-24

AlfaFeed: RSS reading on KOReader. First stable release.

## Install
Unzip `alfafeed.koplugin-v1.0.0.zip` so the `alfafeed.koplugin` folder sits directly in KOReader's plugins folder, restart KOReader, open **AlfaFeed**, tap Sync.

## Highlights
- List and blog-card reading views with minutes-to-read estimates.
- Built-in sync: OPML feeds, per-feed articles-per-sync cap, keyword filtering, image localization into EPUBs, server-account (GReader) transport and read-state sync with offline queue.
- View & filters (view mode, Order by, feed filtering) with paginated option screens, chevron pager and swipe page turns.
- Feed editor with instant-save toggles and advanced per-feed options; storage usage view with clean-source / clean-cache.
- Full monolith split into focused modules (`util/`, `ui/`, `screens/`, `core/`, `sync/`) with no persisted-format changes.

See `CHANGELOG.md` in the repository for the full 1.0.0 notes.

## Special thanks!
- Thanks **@M4aXim** for help with: single-article EPUB titles from article headlines  on PR #50
