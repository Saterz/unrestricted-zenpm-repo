# nextread.koplugin

Offline KOReader book recommender combining KOReader statistics.sqlite3, Goodreads CSV exports, and Hardcover GraphQL shelves with E-Ink QR beaming and a Z-Library clipboard bridge. Built for the universal Kindle compatibility floor (600x800 167 PPI non-touch / 256 MB RAM up to 300 PPI Paperwhite/Scribe).

## Features
- **3-Source History Collector:** Reads statistics.sqlite3 (>= 80% or >= 1h), goodreads_library_export.csv (RFC-4180 parser), and optional Hardcover GraphQL sync (hardcover_token.txt).
- **Offline Backlog Ranker:** Scans your KOReader home directory for unread .epub, .pdf, .mobi, .azw3, and .fb2 files, ranking [On Kindle] and [Wishlist] picks.
- **QR Beam & Clipboard Bridge:** Beams a <= 450-byte reading profile QR or per-book lookup QR, opens [On Kindle] picks in 1 tap, and copies [Wishlist] queries to clipboard.
- **Auto Prompt:** Prompts once per session on onEndOfBook, plus **Tools -> NextRead Recommender** and **Dispatcher** actions.

## Installation
1. Copy _meta.lua and main.lua into koreader/plugins/nextread.koplugin/.
2. Restart KOReader.
3. *(Optional)* Place goodreads_library_export.csv or hardcover_token.txt in koreader/settings/.

Made by **Vijay Prakash** (@thevijayprakash).
