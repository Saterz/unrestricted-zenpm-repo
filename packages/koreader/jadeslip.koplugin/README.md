# JadeSlip

A small KOReader plugin to keep track of characters when reading webnovels (especially Chinese xianxia where names pile up fast).

Named after the jade slips in cultivation novels that hold notes on people and sects.

## What it does

- Underlines known character names with a subtle dotted line (no colors, works well on B&W e-ink).
- Tap a name to open its sheet with a short note.
- If another character's name shows up inside a note, you can tap it to jump straight to their sheet (with a Back button).
- Notes can evolve by chapter using the book's table of contents, so you only see the note for where you are in the story. If a character dies later, it just says `(deceased)` / `(décédé)` without spoiling how.
- Glossaries are saved per series in `.adds/koreader/settings/jadeslip/` so splitting a long novel into `ch1-50.epub`, `ch51-100.epub`, etc. keeps the same characters.
- Works from the KOReader home screen too (and can be pinned to the ZenOS favorites bar) to browse or edit glossaries without opening a book.
- Follows KOReader's language automatically (French and English).

## Optional Gemini AI analysis

You can use the plugin 100% offline and add characters by hand.

If you want to fill glossaries automatically, you can run a Gemini analysis on a range of chapters from the table of contents. It turns on Wi-Fi only when needed, shows you the list before saving, and falls back across models if one is overloaded (`gemini-3.5-flash-lite` -> `gemini-3.1-flash-lite` -> `gemini-3.6-flash` -> `gemini-3.8-flash`).

Add your API key either in **Tools > JadeSlip > AI Settings (Gemini)** or by copying `.env.example` to `.env` inside `jadeslip.koplugin/`. Don't commit your `.env`.

## Install

1. Download `jadeslip.koplugin.zip` from the [Releases](https://github.com/Nayash03/jadeslip.koplugin/releases) page (or clone this repo).
2. Put the `jadeslip.koplugin` folder inside:
   ```text
   .adds/koreader/plugins/jadeslip.koplugin/
   ```
3. Restart KOReader.

```bash
git clone https://github.com/Nayash03/jadeslip.koplugin.git
```

## License

AGPL-3.0, see [LICENSE](LICENSE).
