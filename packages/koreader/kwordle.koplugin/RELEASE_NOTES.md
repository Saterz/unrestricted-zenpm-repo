# 1.0.0 · 2026-12-01

# KWordle.koplugin v1.0.0 - Wordle for KOReader

First release of KWordle as a native KOReader plugin — a port of [KWordle](https://github.com/crizmo/KWordle) by crizmo (kurizu), keeping the original look, style and mechanics.

### Features
- 5-letter words, 6 attempts — same rules as the original KWordle
- Black & white friendly indicators: **■** correct spot, **□** wrong spot, **×** not in word
- Grayscale cells, keyboard and buttons styled after the original Kindle booklet
- 9 languages: English, French, German, Spanish, Portuguese, Swedish (Å Ä Ö keys), Italian, Latin, Polish
- Statistics: played, win %, current / max streak, guess distribution
- Credits dialog

### New in the KOReader version
- Unfinished game is resumed when you reopen KWordle
- Chosen language is remembered
- Physical / Bluetooth keyboard support (letters, Enter, Backspace)
- Can be bound to a gesture (action "KWordle")
- Works in both the File Manager and while reading

## How to Install
1. Download `kwordle.koplugin.zip` and unzip it.
2. Copy the `kwordle.koplugin` folder into KOReader's `plugins` folder:
   - Kindle: `koreader/plugins/`
   - Kobo: `.adds/koreader/plugins/`
   - PocketBook: `applications/koreader/plugins/`
   - Android: `koreader/plugins/`
3. Restart KOReader.
4. Open the top menu → **Tools** (🛠) → **KWordle**.

## Credits
- KOReader plugin port by [Pepe-PL](https://github.com/Pepe-PL)
- Original game by [kurizu](https://kurizu.vercel.app/) — [crizmo/KWordle](https://github.com/crizmo/KWordle)
- Word list authors are listed in the README and in the in-game Credits dialog
