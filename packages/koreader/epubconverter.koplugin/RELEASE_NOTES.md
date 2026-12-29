# v2.3 · 2026-12-21

### New
- **Updates itself.** Once a day, when Wi-Fi is on, the plugin checks for a new version and asks before installing it. Tools → EPUB converter → Updates.
- **Markdown.** `.md` notes and documents become books with headings, lists, quotes, tables and code.
- **Delete originals from Backup.** Frees the space taken by originals of converted books. Only files whose EPUB is still next to the Backup folder are deleted.

### Install
Download `epubconverter.koplugin.zip`, unzip it and copy the `epubconverter.koplugin` folder into KOReader's `plugins` folder, replacing the old one. Restart KOReader. From this version on, updates install from the plugin menu.

# v2.2 · 2026-12-21

**Install / update:** download `epubconverter.koplugin.zip`, unzip, and copy the `epubconverter.koplugin` folder into KOReader's `plugins` folder, replacing the old one. Then restart KOReader.

### New
- **Finds books to convert.** When KOReader starts, the plugin checks your home folder and lists the books it can convert, all ticked. Untick what you don't want, or tap **Don't convert** to leave everything as is. It won't ask about those books again.
- **Settings menu** in **Tools → EPUB converter**:
  - Convert all found books
  - Find books to convert
  - Startup check on or off
  - Folder to search
  - Formats to look for
  - Ask again about declined books
  - Backup and "open after" options
- **Stop a batch** by tapping the progress message.

# v2.1 · 2026-12-21

First public release.

**Install:** download `epubconverter.koplugin.zip`, unzip, copy the `epubconverter.koplugin` folder into KOReader's `plugins` folder (Kindle: `koreader/plugins/`, Kobo: `.adds/koreader/plugins/`), restart KOReader. Then long-press a book → **To EPUB**.

- TXT, FB2, FB2.ZIP, DOC (Word 97–2003, 6/95), DOCX, ODT, RTF, HTML → EPUB 2 with chapters and a nested table of contents
- FB2 covers, images and footnotes; DOCX/ODT pictures, bold and italic
- Automatic encoding detection (UTF-8, UTF-16, Windows-1251, KOI8, Windows-1252)
- Format detected by content; images, PDFs and saved error pages are refused with a clear message
- Batch conversion in selection mode; never overwrites; originals optionally moved to `Backup/`
- Interface in 22 languages
- Output passes epubcheck; 63 edge-case tests
