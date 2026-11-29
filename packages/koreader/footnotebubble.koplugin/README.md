# FootnoteBubble

A [KOReader](https://github.com/koreader/koreader) plugin that shows a
footnote popup for internal links that KOReader's own footnote detection
misses — so tapping them shows the note content instead of jumping you
to another page in the book.

KOReader already has excellent native support for footnote popups
(**Settings → Links → "Show footnotes in popup"**), but its detection
doesn't catch every book's link structure. FootnoteBubble adds a second,
looser detection pass on top, so links that still fall through — often
because a book uses less common id/class naming for its endnotes — get
the same popup treatment instead of a jarring full-page jump.

## What it does

- Detects likely footnote/endnote links by their **visible marker text**
  (`12`, `[12]`, `*`, Arabic-Indic numerals like `١٢`, etc.) or their
  **target anchor's id/class** (`fn`, `ftn`, `note`, `endnote`, and
  similar common conventions).
- On a match, extracts the note's content and shows it in a popup
  instead of navigating away.
- Leaves every other link untouched — if a tap doesn't look like a
  footnote, it navigates exactly as KOReader would without this plugin.
- Skips the popup (and navigates normally) when the *tap itself*
  originates from inside a footnote/endnote block — e.g. a "back to
  text" backlink at the note's own location — so you're not shown a
  popup when you're already reading the note.
- Truncates long notes to a safe length rather than risking KOReader's
  overflow/scroll handling, which is unstable on some devices.

## How it works

FootnoteBubble hooks `ReaderLink:onGotoLink` — KOReader's entry point
for "user tapped an internal link" — and, for links it classifies as
footnote-style, intercepts the tap before normal navigation happens.

Note content is extracted with `document:getHTMLFromXPointer(...,
from_parent_final_node = true)`, a crengine binding that walks up to the
containing paragraph, giving properly rendered HTML (so RTL/Arabic text,
inline styling, etc. all display correctly). The popup itself delegates
to KOReader's own `FootnoteWidget` — the same widget the native feature
uses — rather than a custom UI, so it matches your reader's font,
margins, and interaction conventions automatically (tap outside or
swipe down to close, swipe left to jump to the note's real location in
the book).

## Scope

- **Formats:** EPUB and FB2 (reflowable, anchor-based documents) only.
  Fixed-layout formats (PDF/DjVu) have no comparable anchor structure to
  detect footnotes from, so the plugin is inactive for those.
- **Extraction granularity:** captures the single paragraph/block
  containing the note. Endnotes that span multiple paragraphs will show
  only the first block for now — true multi-paragraph extraction is a
  planned improvement (see below).

## Installation

1. Download this repository as a `.koplugin` folder named
   `footnotebubble.koplugin`.
2. Copy it into KOReader's `plugins/` directory (e.g.
   `/mnt/us/koreader/plugins/` on Kindle).
3. Fully restart KOReader.
4. Open a supported book (EPUB/FB2) — the plugin activates
   automatically, no configuration needed.

## Known limitations

- Detection is heuristic. Uncommon id/class naming or unusual marker
  styles may still slip through to normal navigation — if that happens
  in your book, [open an issue](../../issues) with the link's structure
  if you can find it.
- Extraction currently returns the single containing paragraph rather
  than a full run of paragraphs up to the next endnote anchor. Planned
  upgrade: real next-anchor walking plus
  `document:getHTMLFromXPointers(xp0, xp1)` for the full range.
- Long notes are truncated to a fixed character budget rather than
  paginated, to avoid a KOReader overflow-handling crash observed on
  some devices/versions.

## License

Same license as your KOReader install (AGPLv3), consistent with the
rest of the KOReader plugin ecosystem.
