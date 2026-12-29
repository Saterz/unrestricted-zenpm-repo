# v0.1.0 · 2026-12-18


First release.

### Added

- Search the Internet Archive's openly downloadable texts by title or author
  from KOReader's Search menu or a gesture.
- Search language picker (Arabic by default, ten languages or any), with
  Arabic spelling normalization: diacritics and tatweel ignored, alef and
  final yā' variants matched.
- Format filter (EPUB, PDF, DjVu) and sort order (relevance, most downloaded,
  newest), remembered between sessions.
- Results list with title, publisher/author and download count, loading more
  results page by page; Arabic titles get Arabic labels and a right-to-left row.
- Book details screen: title, author, year and language, scrollable
  description, and one download button per openable file in the Preferred
  format order.
- Downloads with progress, cancel, retry, overwrite confirmation and
  "open it now", written to a `.part` file first so no broken book is left.
- Download history of the last 100 downloads: open, re-download, remove, clear.
- Settings: download folder, Preferred format order, results per page.

### Installation

1. Download `archive.koplugin-0.1.0.zip` below.
2. Unzip it into KOReader's `plugins` folder (Kindle: `koreader/plugins/`; Kobo: `.adds/koreader/plugins/`), so you get `plugins/archive.koplugin/`. When updating, delete the old `archive.koplugin` folder first.
3. Restart KOReader and open **Search ▸ Internet Archive**.

Verify the download with `sha256sum -c SHA256SUMS`.
