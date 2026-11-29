# V1.0 · 2026-11-11

# Full Book Details

A lightweight [KOReader](https://github.com/koreader/koreader) plugin that collects EPUB/KEPUB metadata into a local JSON file.

**Features:** titles, authors, ISBNs, synopses, genres, series and volume numbers, publishers, publication dates and external IDs. Incremental scans on KOReader startup, after USB transfer (on the next startup), and on wake from sleep. Keeps book history and reconciles replaced files.

**Install:** Download `Full_Book_Details_v1.0.zip` from **Releases**, extract `fullbookdetails.koplugin` into `.adds/koreader/plugins/` (Kobo), and restart KOReader.

**Data:** `.adds/koreader/settings/book_details.json`. No online requests, cover extraction, EPUB modifications or changes to reading statistics.

**License:** AGPL-3.0.

**Interface:** A compact library-status summary and a separate **Technical details** submenu for scan history, reconciliation and file locations.
