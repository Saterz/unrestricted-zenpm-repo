# v0.2.1 · 2026-12-08

- Watched words get a dashed underline, so they never look like a highlight drawn with KOReader's solid underline.

Tested on a Kindle with KOReader v2025.08.

**Install:** unzip `wordwatch.koplugin.zip` into KOReader's `plugins` folder, replacing the old one, and restart KOReader. Your counts are kept. Check the download with `shasum -a 256 -c wordwatch.koplugin.zip.sha256`.

# v0.2.0 · 2026-12-08

- Watched words are underlined on the page. Turn it off in the menu with **Underline watched words**.
- French: the book's language picks the rules. Elided articles and pronouns (`l'`, `d'`, `qu'`, `j'`…) are split off, so watching `homme` also counts `l'homme`.
- **Watch word** is also in the selection menu, for a word selected by dragging.
- A French test book, `wordwatch-quick-test-fr.epub`.

Tested on a Kindle with KOReader v2025.08 using both test books.

**Install:** unzip `wordwatch.koplugin.zip` into KOReader's `plugins` folder, replacing the old one, and restart KOReader. Your counts are kept. Check the download with `shasum -a 256 -c wordwatch.koplugin.zip.sha256`.

# v0.1.0 · 2026-12-08

First prerelease.

- Long-press a word and tap **Watch word**; the visible page is the baseline.
- Counts each new occurrence once, by its position in the book, so revisits, font changes and reopening do not inflate it.
- Watched words list, Mark learned, Stop watching, Delete.
- CSV and JSON export.
- English (Latin script), exact forms. Reflowable EPUB in single-page view.

Tested on a Kindle with KOReader v2025.08 using the test book below. Other devices have not been tested yet: reports are welcome.

**Install:** unzip `wordwatch.koplugin.zip` into KOReader's `plugins` folder and restart KOReader. Check the download with `shasum -a 256 -c wordwatch.koplugin.zip.sha256`. Open `wordwatch-quick-test.epub` to try it.
