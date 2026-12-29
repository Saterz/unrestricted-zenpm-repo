# v0.1.0 · 2026-12-17

First public release of Language Exposure for KOReader.

**Install:** download `languageexposure.koplugin-v0.1.0.zip`, unzip it, and copy the `languageexposure.koplugin` folder into KOReader's `plugins/` directory. Restart KOReader and open **Tools → Language exposure**. Paths for each device are in [docs/INSTALL.md](docs/INSTALL.md).

- Weaves French, Mandarin (with pinyin), German and Spanish words into reflowable books, in the book's own font
- Tap a word for its meaning; mark it known, save it for review, or keep it in English
- Offline autopilot adjusts words per page; FSRS review cards at chapter breaks
- Built-in starter vocabulary works on any English book; `python3 -m preparation.cli` builds context-aware packs for a book with your own OpenAI key
- No network requests unless you add `settings/languageexposure-relay.json`

SHA-256 (zip): `630abf698beb15850daf1a23d8b862e8b76d03afa1d5fe86830d32c205bd04e6`

License: AGPL-3.0-or-later.
