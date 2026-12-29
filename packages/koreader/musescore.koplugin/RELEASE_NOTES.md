# v1.1.1 · 2026-12-09

- **Clef and octave are separate choices.** The clef row lists clefs only (Auto, Treble, Bass, Alto, Tenor, Soprano), and the octave row moves the notes from two octaves down to two up (−2 … +2). Scores set to Treble 8vb open as Treble, octave +1, which looks the same.
- **Fixed: clef buttons on the second row picked the wrong clef** (tapping Tenor chose Soprano, Soprano did nothing).

**Install:** download `musescore.koplugin.zip`, unzip it, and copy the `musescore.koplugin` folder into KOReader's `plugins/` directory. Or install it from the AppStore / Storefront plugin.

# v1.1.0 · 2026-12-08

- **Settings panel at the bottom, as in the PDF reader.** Tap the bottom of the screen (or swipe up from it) to open a panel with tabs: Rotation, Layout (pages, go to section), Transposition (instrument, concert key, chord symbols), Staff (clef, octave) and Settings (defaults, layout cache, about). The current choices are highlighted, and after a change the panel comes back on the same tab. A long press on the score, or a tap on the transposition label, still opens it.
- **Hold a choice to make it the default** for new scores (pages, instrument, chords, clef, octave).

**Install:** download `musescore.koplugin.zip`, unzip it, and copy the `musescore.koplugin` folder into KOReader's `plugins/` directory. Or install it from the AppStore / Storefront plugin.

# v1.0.3 · 2026-12-06

- **No double sharps or flats when transposing.** Transposed notes and chord symbols are spelled with one accidental or none (F𝄪 → G, B𝄫 → A). Notes that aren't moved keep the spelling written in the score.
- **Simpler key change menu.** It lists the concert keys only, under "Select the new concert key".

**Install:** download `musescore.koplugin.zip`, unzip it, and copy the `musescore.koplugin` folder into KOReader's `plugins/` directory. Or install it from the AppStore / Storefront plugin.

# v1.0.2 · 2026-12-06

Credit lines in the composer text, such as "(versão: Jacob)" or "Transcrição e Edição: …", are no longer shown as part of the author's name in KOReader's book info, history and file browser.

**Install:** download `musescore.koplugin.zip`, unzip it, and copy the `musescore.koplugin` folder into KOReader's `plugins/` directory. Or install it from the AppStore / Storefront plugin.

# v1.0.1 · 2026-12-06

The plugin folder is now called `musescore.koplugin` (it was `mscz.koplugin`), matching the repository name.

**Upgrading from 1.0.0:** delete `koreader/plugins/mscz.koplugin` on your device after installing this version, or KOReader will load two copies. Your settings are kept.

**Install:** download `musescore.koplugin.zip`, unzip it, and copy the `musescore.koplugin` folder into KOReader's `plugins/` directory. Or install it from the AppStore / Storefront plugin.
