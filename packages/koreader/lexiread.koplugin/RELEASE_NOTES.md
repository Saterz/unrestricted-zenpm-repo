# v0.7.5 · 2026-12-10

## Fixed

- Prevent incomplete update packages from being installed when required plugin files are missing.

## Upgrade

Update from LexiRead in KOReader, or download and install the ZIP below. For upgrades from v0.6.0 through v0.7.2, follow the manual upgrade instructions in the README.

**Full changelog:** https://github.com/thaiphucc/lexiread.koplugin/compare/v0.7.4...v0.7.5

# v0.7.4 · 2026-12-10

## Update compatibility

LexiRead's release checks now verify each candidate ZIP with the archive validator shipped in v0.7.3. This helps catch incompatible packaging before publication. The v0.7.3 to v0.7.4 update was tested in KOReader desktop with a real EPUB, including installation, restart and preservation of lookup data and settings. The test used simulated network responses.

If you use v0.6.0 through v0.7.2, install this update once using Storefront or the manual instructions. Those versions require files from an older word index and may reject the in-app update. Keep your KOReader settings directory to preserve vocabulary and review history. [Upgrade instructions](https://github.com/thaiphucc/lexiread.koplugin/blob/v0.7.4/docs/updater.md#upgrading-to-v073)

This release includes the offline short English glossary and the automatic hint word-label index. Physical E Ink devices have not been tested for this update.

# v0.7.3 · 2026-12-10

## One-time upgrade for v0.6.0 through v0.7.2

Install v0.7.3 manually. Older versions can offer this release in the updater and then reject the ZIP because they require the former word index. Exit KOReader, move the old LexiRead plugin folder outside the plugins directory, then extract the new ZIP into the plugins directory. Keep your KOReader settings directory to retain lookups, saved definitions, and review progress. [Upgrade instructions](https://github.com/thaiphucc/lexiread.koplugin/blob/v0.7.3/docs/updater.md#upgrading-to-v073)

## Changes

- **Word Wise works offline out of the box.** This ZIP includes the short English glossary with 53,636 entries and the difficulty index with 55,947 headwords and 88,992 forms. Choose a minimum difficulty, include specialist terms, and adjust hint density and spacing. The glossary supplies inline hints. KOReader uses your enabled dictionaries for full entries.
- **Word hints handle exact case and manually selected phrases.** Short meanings still use the default gloss, so a polysemous word can receive a meaning that differs from its use in the book.
- **Lookups are easier to revisit.** The lists show date and time. Previews center on the looked-up occurrence and prefer its complete sentence, with an ellipsis if the full passage cannot fit. Open a saved passage when its locator remains available.
- **Offline review has more controls.** Configure the daily limit, review order, answer mode, retention, and session size. Review can show the full saved dictionary entry, and FSRS-6 schedules the next review.
- **The ZIP includes the data notices.** See the bundled glossary notice and word-label provenance for source attribution and distribution terms.

## Verification

The package was exercised in clean KOReader 2026.07.1 desktop profiles on Windows/WSL. The release also includes portable regression checks, real EPUB coverage from the stable candidate, and a migration smoke test that retained seeded v0.7.2 lookup and review data. Physical E Ink devices were not tested.

# v0.7.1 · 2026-12-09

LexiRead v0.7.1 for KOReader 2026.07.1.

- Choose “I don't know this word” in the dictionary to request a hint across books without recording another lookup.
- Choose automatic hints by word difficulty using Longman frequency and communication labels. Customize the font, size and visual style in Hint appearance.
- Repeated lookups now refresh Word Wise after the dictionary closes. Underlines follow the letters even when book line spacing is wide.
- Lookups and Lookup history use bold headings, full-width excerpts, and the date and time on each entry. Long previews end after a complete word with an ellipsis. Tap to see the saved passage before opening it, or hold to read the excerpt.
- This book opens separate lists for Lookups and Unique words.

Updating from v0.6.2? Use Check for updates in LexiRead. From v0.6.0 or v0.6.1, install this ZIP manually because those versions can stall during the download. The first launch upgrades the local database and keeps your vocabulary and review data. Keep a backup if you intend to use an older version again.

# v0.6.2 · 2026-12-09

If you use v0.6.0 or v0.6.1, install this update manually. Download lexiread.koplugin.zip, replace the LexiRead folder inside KOReader's plugins folder, then restart KOReader. Your vocabulary and review data are stored separately.

- Word Wise leaves space between a hint and both lines of book text. A small caret points to the matching word.
- Open Word Wise → Definitions on page → Line spacing for this book to give hints more room. This uses KOReader's own setting for the open book.
- Tapping a hint near the top-right corner or footer opens its dictionary entry.
- Wireless updates now complete the download and checksum steps and show feedback on failure or cancellation.
