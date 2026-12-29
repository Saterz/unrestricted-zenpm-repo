# v2.2.0 · 2026-12-03

Adds a series-name search fallback for when a book's embedded title is wrong or missing and the title/author search comes back empty - confirmed live against goodreads.com using the reported Dungeon Crawler Carl case. See [CHANGELOG.md](CHANGELOG.md#220) for details.

# v2.1.0 · 2026-12-03

Metadata-based matching: prefers a Goodreads id or ISBN embedded in the book's own metadata over a free-text title/author search, fixing series books with custom sort-order filenames (e.g. "01 - Title") not matching well. See [CHANGELOG.md](CHANGELOG.md#210) for details.

# v2.0.0 · 2026-12-03

Finalizes the testing cycle tracked as 1.2.0-rc1 through rc4 and 2.0.0-rc1 through rc7. See [CHANGELOG.md](CHANGELOG.md#200) for full details.

**Highlights**: offline queue, settings submenu (push cadence, On-hold shelf mapping, verbose logging), pause switch, per-book exclude, gesture-assignable manual "Sync this book now", on-device sign-in via the stock browser's cookie store, Test connection, and a holistic menu UX pass.

**Assets**: `goodreads_sync.koplugin.zip` (the plugin) and `goodreads-sync-browser-extension.zip` (the companion cookie-sender extension).

# v1.0.0 · 2026-11-24

First release.

**Plugin** (`goodreads_sync.koplugin.zip`): shelves the open book as
Currently reading, pushes reading progress as you turn pages, shelves it
as Read with an optional star rating and back-dated finished date once
you reach the end, and warns before overwriting a shelf Goodreads already
has the book on. Extract and copy `goodreads_sync.koplugin/` into
KOReader's `plugins` folder.

**Browser extension** (`goodreads-sync-browser-extension.zip`): a small
unpublished Chrome/Edge extension that sends your goodreads.com session
cookie to the plugin over your local network, so you don't have to type
one in on an e-ink keyboard. Load it unpacked via
`chrome://extensions` → Developer mode → Load unpacked.

See the README for setup and signing in.
