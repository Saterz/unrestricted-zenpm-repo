# Droogtionary for KOReader

A KOReader plugin for *A Clockwork Orange*. It underlines every Nadsat word in the book; tap one to see what it means and where it comes from.

Current version: 1.0.0 (stable release)
Document format: EPUB
Works offline: no API key, account or internet connection needed.

## Features

- **Underlined Nadsat** — every Nadsat word in the book gets a thin underline, including inflected forms (viddy, viddied, viddying).
- **Tap for the meaning** — tap an underlined word to open a small footnote card with the word, its meaning and its origin (e.g. Russian глаз (glaz) for *glazzy*). Tap anywhere to close it. Taps that miss an underlined word turn the page as normal.
- **Only for this book** — the plugin switches itself on when the book's title or file name contains "Clockwork Orange". Every other book is left alone.
- **Fast after the first open** — the book is scanned once in the background, in small steps so page turns stay responsive, and the results are cached next to the book.
- **About 230 words, 520 spellings** — the word list ships with the plugin (`nadsat_vocab.lua`).

## Compatibility

- Designed for KOReader and EPUB books.
- Version 1.0.0 has been tested by the maintainer on a Kindle running KOReader. Other devices and KOReader versions have not been independently verified.
- Reports from other Kindle models, Kobo and other devices are welcome; see Reporting issues below.

## Installation

### Manual installation

1. Exit KOReader completely.
2. Download the latest plugin ZIP from the project's GitHub Releases page.
3. Extract the ZIP. It should contain a folder named `droogtionary.koplugin`.
4. Copy that complete folder into your KOReader `plugins` directory. The result should be `koreader/plugins/droogtionary.koplugin/`.
5. Restart KOReader.
6. Open *A Clockwork Orange*. After a moment you'll see "Nadsat words found" and the underlines appear.

Do not copy the individual Lua files directly into `koreader/plugins/`; keep them inside the `.koplugin` folder.

### AppStore / Storefront

The project is intended to be discoverable by KOReader community plugin managers through its public GitHub repository, which is tagged with the `koreader-plugin` topic. Availability depends on each manager's repository index and refresh schedule. Until it appears there, use manual installation.

## Menu

**Tools → Droogtionary**

- **Use in this book** — on by default for *A Clockwork Orange*. Tick it by hand if your copy's title doesn't match.
- **Include words that are also normal English** — words like *rabbit* (work), *sharp* (woman) and *rot* (mouth). Off by default so ordinary uses aren't underlined.
- **Rescan book** — runs the scan again.
- A status line shows how many Nadsat words were found.

## Privacy and data handling

Droogtionary makes no network connections. Nothing about you or your book leaves the device.

- The scan results (positions of Nadsat words in the book) are stored in a `droogtionary.cache` file in the book's KOReader metadata (`.sdr`) folder.
- The plugin's two settings are stored in KOReader's normal settings files.

## Word list

The vocabulary was compiled by cross-checking the headwords in several public Nadsat glossaries: the Stanley Edgar Hyman glossary in the 1963 Norton edition, Wiktionary's *A Clockwork Orange* appendix, and other public glossaries. Definitions and origin notes were written fresh for this plugin. A handful of words whose meaning differs between glossaries are flagged `unsure` in `nadsat_vocab.lua`; corrections are welcome.

## Development and AI assistance

This project began as the maintainer's idea for a reading aid for *A Clockwork Orange* in KOReader. The maintainer defined how it should behave, tested it on-device and decided what to keep.

Claude (Anthropic) wrote the Lua implementation and compiled the word list. This is an AI-assisted project. The source is public so that other KOReader users and Lua developers can inspect it, report problems and contribute improvements.

## Reporting issues

When reporting a problem, please include:

- KOReader version and device model.
- Which edition or file of *A Clockwork Orange* you're reading (EPUB or another format).
- What you did and what happened (e.g. no underlines, underline in the wrong place, wrong meaning).
- Relevant lines from KOReader's `crash.log` that start with `Droogtionary:`. **Remove personal file paths before sharing logs.**

## Acknowledgements

- [KOReader](https://github.com/koreader/koreader), the open-source ebook reader this plugin extends.
- [xray.koplugin](https://github.com/ultimatejimmy/xray.koplugin) and its [Entity Footnotes patch](https://github.com/Dukko/xray.koplugin) (MIT), whose scan, underline and popup approach this plugin adapts.

## License

Droogtionary is licensed under the **MIT License**. See [`LICENSE`](LICENSE).
