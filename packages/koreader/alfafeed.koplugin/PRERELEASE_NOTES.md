# v0.1.0-beta.2 · 2026-12-16

AlfaFeed: RSS reading on KOReader.

## Install
Unzip `alfafeed.koplugin-v0.1.0-beta.2.zip` so the `alfafeed.koplugin` folder sits directly in KOReader's plugins folder, restart KOReader, open **AlfaFeed**, tap Sync.

Single plugin now: reader and sync in one folder (beta.1 shipped as two plugins).

## Known issues
- #31: closing the AlfaFeed screen with the close glyph can exit KOReader instead of returning to the file manager - under investigation.

# nightly · 2026-12-16

Rolling nightly build from main (assets rebuilt on every push; version stamped 0.0.0-nightly inside the zips). Testers only, not a stable release.

# v0.1.0-beta.1 · 2026-12-16

AlfaFeed: RSS reading on KOReader, in two plugins:

- `news-hub.koplugin-v0.1.0.zip` - **AlfaFeed Sync**: fetches RSS/Atom sources from `feeds.opml`, exports articles as EPUBs (with FreshRSS category feed support and offline queue).
- `newsreader.koplugin-v0.1.0.zip` - **AlfaFeed**: browse/downloaded-article list and reader entry point; Sync button runs the sync plugin.

## Install
Copy both `.koplugin` folders (after unzipping) into your KOReader `plugins/` folder and restart KOReader. On Kindle: `koreader/plugins/`; Kobo: `.adds/koreader/plugins/`; desktop: `~/.config/koreader/plugins/`.

## Highlights
- End-of-article dialog (View & filters pane): Previous/Next article, Back to AlfaFeed - with upstream and ZenOS end-of-book screens suppressed for news articles.
- Plain-HTTP feeds sync correctly; failures are counted and reported instead of silently importing nothing.
- Discoverable via Storefront/AppStore (topics `koreader-plugin`, `koplugin`).

## Known issues
- #31: closing the AlfaFeed screen with ✕ can exit KOReader instead of returning to the file manager - under investigation.
