# Kazakh support for KOReader

Dictionary lookup for inflected Kazakh words.

Kazakh is agglutinative, so `мектептерімізде` is `мектеп` ("school") plus
plural, possessive and locative endings. Dictionaries are keyed on the lemma,
so tapping the word finds nothing, and fuzzy search does not help — it measures
spelling distance, not morphology.

This plugin hands the dictionary every morphologically legal analysis of the
tapped word and lets it decide which ones exist:

```
мектептерімізде  →  мектептеріміз, мектептері, мектептер, мектеп
кітабы           →  кітаб, кітап          (undoes б→п devoicing)
орны             →  орын                  (restores the elided vowel)
```

No lexicon is shipped or loaded.

## Requirements

- KOReader v2025.08 or newer (tested on v2026.07.2)
- A Kazakh StarDict dictionary in `koreader/data/dict/`

## Installation

```sh
git clone https://github.com/iDynbek/kazakh.koplugin
```

Copy the `kazakh.koplugin` directory into KOReader's `plugins` directory:

- Kindle — `/mnt/us/koreader/plugins/`
- Kobo — `/mnt/onboard/.adds/koreader/plugins/`
- Desktop — `koreader/plugins/`

Restart KOReader. On Kindle, exit and relaunch from KUAL.

## Usage

Tap and hold a word as usual; the plugin adds its analyses to the lookup.

**Set the book's language to `kk`** in *Book information → Language*. Kazakh
shares its alphabet with Russian and Ukrainian, so in an unmarked book the
plugin only claims words containing ә ғ қ ң ө ұ ү һ і — about a quarter of
inflected words are skipped.

Maximum candidates per lookup is configurable under *Search → Language
support → Kazakh*; lower it if lookups feel slow. Disable the plugin in
*Tools → Plugin management*.

## Licence

AGPL-3.0-or-later.

The stemmer is ported from [kazsearch-py](https://github.com/iDynbek/kazsearch-py),
itself a port of the Rust core of
[pg-kazsearch](https://github.com/darkhanakh/pg-kazsearch), LGPL-3.0-or-later.
