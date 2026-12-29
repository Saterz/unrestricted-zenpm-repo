# bigepub

Opens large, many-file EPUBs quickly by extracting them once to a
`.<name>.bigepub/` directory (hidden, dot-prefixed) next to the source file, then reading chapters
directly with KOReader's plain-HTML rendering path — skipping the slow
epub-wide spine parsing and pagination that crengine normally performs on
open.

## How it works

- `epubextract.lua` unpacks the epub archive (via `ffi/archiver`) into a
  sibling `.<name>.bigepub/` directory (hidden) the first time the file is opened, and
  reuses that directory on subsequent opens as long as the source epub file
  has not changed (detected via mtime/size).
- `spineparser.lua` reads the epub's OPF manifest/spine so the plugin knows
  the ordered list of chapter (XHTML) files, without needing crengine to
  parse the whole book up front.
- `main.lua` opens the first spine file directly with `ReaderUI`/
  `DocumentRegistry`, wires up "next chapter" / "previous chapter" navigation
  (`chapternav.lua`) driven by that spine order, and exposes them through the
  reader menu.
- `tocparser.lua` reads the epub's `toc.ncx` and builds a table of contents
  that can jump across chapter files (not just within the currently open
  file), including to a specific in-page anchor when the ToC entry targets
  one.
- `historybridge.lua` patches `ReadHistory` so that opening any extracted
  chapter file records/updates a single history entry for the original
  `.epub` file, instead of one entry per chapter file.
- `bookmarkaggregator.lua` builds a read-only, book-wide bookmark/highlight
  list by reading each already-visited chapter's own sidecar (`.sdr`)
  annotations and merging them in spine order — bookmarks and highlights are
  still created/edited/deleted per chapter through KOReader's native
  "Signets" menu (untouched), exactly as for any normal epub.
- `booksettings.lua` makes reader settings (font size, columns, margins…)
  book-wide instead of per-chapter: each change is recorded in a
  `bigepub_settings.lua` file inside the book's own extraction directory,
  immediately applied to every already-visited chapter of that book, and
  seeded into any chapter's sidecar the next time it's opened. It never
  touches anything outside the current book's extraction directory.
- `main.lua` also patches `ReaderLink:openFileFromLink` so that a link to
  another chapter of the same book opens directly, without KOReader's usual
  "Would you like to read this local document?" confirmation — that prompt
  exists for links to genuinely unrelated files, and a cross-chapter link
  isn't that from the reader's point of view. Links resolving outside the
  book's own extraction directory still get the normal confirmation.
- Resuming a book (from history or the file browser) reopens the last
  chapter actually read, not always the first spine file — remembered
  alongside the reader-setting overrides in `bigepub_settings.lua`.

## Usage

Long-press an `.epub` file in the file manager, choose "Open with" → "Big
EPUB opener". First open extracts the epub (a few seconds for a typical
book); subsequent opens reuse the extracted copy unless the source epub file
changes. Use the reader menu's "Big EPUB navigation" entry, or the table of
contents (built from the epub's `toc.ncx`), to move between chapters. The
"Big EPUB bookmarks" menu entry lists every bookmark/highlight made anywhere
in the book and jumps straight to it, cross-chapter; it only appears while
reading a book opened through bigepub.

Changing a reader setting (font size, columns, margins…) while reading
applies it to every chapter of the current book, not just the one currently
open.

## Known limitations (not goals for v1)

- **No single page count for the whole book.** Each chapter file paginates
  on its own; there is no epub-wide page/progress number.
- **No aggregated reading statistics.** Reading time and progress stats are
  tracked per chapter file, not summed across the whole book.
