# Underlex – Local Dictionary for KOReader

> Underlex was previously called **WordWise**. Your old settings are picked up
> automatically. Delete the old `wordwise.koplugin` folder when you install this
> one, so the two do not run side by side.

Underlex is a KOReader plugin that explains words while you read, using only
the dictionaries and vocabulary list that are already on your device. There is
no AI agent, no network access, no API key and no model to configure.

- Select a text and open a **bottom panel** with every dictionary entry, or a
  one-line **short meaning**.
- Words on the page are **underlined automatically**: words saved in
  KOReader's VocabBuilder, and (optionally) words that have a dictionary hint.
- **Tap an underlined word** to get a small speech-bubble with its meaning.
- Words you add to VocabBuilder get their underline **immediately**, with no
  need to close and reopen the book.

The panel is modelled on the AI-Dictionary plugin, the page marking follows the
behaviour of inline-hints, and the underline and bubble styling match
foot-cream (see [Acknowledgements](#acknowledgements)).

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Settings](#settings)
- [Appearance](#appearance)
- [How it works](#how-it-works)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [Privacy](#privacy)
- [Acknowledgements](#acknowledgements)

## Requirements

- KOReader (any device that runs it, e.g. Kobo, Kindle, Android, desktop).
- At least one **StarDict** dictionary (`*.ifo`, `*.idx`, `*.dict`) installed
  and enabled in KOReader's dictionary settings.
  Without a dictionary the panel shows "No active dictionary", but the
  VocabBuilder features still work.
- Optional: KOReader's **VocabBuilder** database
  (`vocabulary_builder.sqlite3` in the KOReader settings directory). If it does
  not exist, the vocabulary parts are silently skipped and dictionary lookup
  keeps working.
- Optional: the **foot-cream** plugin, only to share its underline and bubble
  style settings.

## Installation

1. Copy the `underlex.koplugin` folder into the `plugins` directory of your
   KOReader installation, so that the following file exists:

   ```
   koreader/plugins/underlex.koplugin/main.lua
   ```

   On Kobo the directory is usually `.adds/koreader/plugins/`.

   If you use Git, you can also clone the repository directly into that
   directory:

   ```sh
   cd koreader/plugins
   git clone https://gitlab.com/<your-namespace>/underlex.koplugin.git
   ```

2. Restart KOReader.
3. Make sure your StarDict dictionaries are enabled
   (*Top menu → Search → Dictionary settings*).

## Usage

### Highlight menu

Long-press a word (or select a passage). Three new actions appear in the
selection menu:

| Action | What it shows |
| --- | --- |
| **Dictionary (Local)** | The short meaning, your VocabBuilder status for the word, and the full entries from up to five dictionaries. |
| **Short Meaning** | Only the short meaning, the VocabBuilder status and the first line of up to three dictionaries. |
| **★ Vocab** | The VocabBuilder record: word, status, book, date added and the sentence context. If the word is not saved yet, Underlex asks whether to add it. |

Selections of up to six words (120 characters) can be looked up, so short
phrases and idioms work as well.

New VocabBuilder entries created through the **★ Vocab** action become due for
review five minutes after they were added.

### The panel

The panel has a title bar, a scrollable text area and four buttons:

| Button | Action |
| --- | --- |
| **‹** / **›** | Go back / forward in the lookup history. |
| **↻** | Run the lookup again. |
| **✕** | Close the panel. |

The first line of the text shows the book title, the author and the current
chapter. **Tap any word inside the panel** to look it up (recursive lookup).
Swipe horizontally to scroll, and tap outside the panel to close it.

### Underlined words on the page

When auto-marking is on, Underlex underlines words on the current page:

- **Vocab words** (saved in VocabBuilder): a solid line under **every
  occurrence** on the page. Its density and width come from the foot-cream
  settings. Matching ignores case, soft hyphens and zero-width characters, and
  works for hyphenated and accented words too (`well-known`, `café`).
- **Dictionary hints** (words that have a short meaning in your dictionaries):
  the thinnest, lightest solid line, under the **first occurrence** of each
  word on the page.

Tap an underlined word to open the bubble:

- For a **vocab word** the bubble shows the meaning(s) exactly as the
  dictionary writes them, **without shortening**. Pronunciation/IPA, the
  headword and "Pronunciation:"-style lines are removed. If the word itself is
  not in the dictionary, its root is used and shown on the first line
  (`hulking → hulk`, `untrusted → trust`, `children → child`, `went → go`;
  prefix + suffix combinations are handled too).
- For a **dictionary hint** the bubble shows the short meaning.

The bubble closes when you tap anywhere or after a few seconds.

### Menu

*Top menu → More tools → Underlex (local dictionary)*

| Item | Effect |
| --- | --- |
| **Auto-mark words** | Turn all page underlining on or off. |
| **Underline vocab words** | Underline words saved in VocabBuilder. |
| **Underline dictionary hints** | Underline words that have a dictionary hint. |
| **Short meaning length** | Cycle the number of terms in a short meaning (1 → 2 → 3 → 1). |
| **Clear mark cache** | Forget cached meanings and rescan the page. |

## Settings

All settings are stored in KOReader's global settings and persist on the
device.

| Setting key | Default | Description |
| --- | --- | --- |
| `underlex_auto_mark` | `true` | Master switch for page underlining. |
| `underlex_mark_vocab` | `true` | Underline VocabBuilder words. |
| `underlex_mark_dict` | `true` | Underline words with a dictionary hint. |
| `underlex_max_terms` | `2` | Number of terms in a short meaning (1–3). |

## Appearance

The underline is always **solid**. This is intentional: if foot-cream draws
wavy underlines, the two plugins stay visually distinguishable.

Density, width and bubble size are read from foot-cream's *Styling* settings.
If foot-cream is not installed, these defaults apply: 20 % density, thick line,
large bubble.

## How it works

**Short meaning.** Underlex takes the first sense line of a dictionary entry,
strips numbering and part-of-speech markers, splits it at `,`, `;` and `/`, and
keeps the first 1–3 terms (see *Short meaning length*). If the result is too
long it falls back to the first term, and if that is still too long no hint is
shown.

**Finding the root of a word.** When a word is not a dictionary headword,
Underlex generates candidate roots from English word forms and asks the
dictionary about them, cheapest transformation first. Only an entry whose
headword is *exactly* the candidate is accepted; fuzzy matches are never
treated as roots. The candidates cover:

- inflections (`-s`, `-es`, `-ing`, `-ed`, `-er`, `-est`, `-ies`, `-ves`, …),
  contractions (`n't`, `'re`, `'ve`, …) and Latin/Greek plurals
  (`criteria`, `alumni`, `analyses`, …),
- irregular verbs, nouns and adjectives (`went → go`, `better → good`),
- derivational suffixes (`-ly`, `-ness`, `-ment`, `-able`, `-ation`, …),
- prefixes (`un-`, `re-`, `dis-`, `over-`, …), including double prefixes and
  prefix + suffix combinations (`unhappiness → happy`),
- hyphenated words (`co-operating`, `well-known`).

**Keeping underlines in sync with VocabBuilder.** KOReader's own VocabBuilder
does not notify other plugins when a word is added. Underlex therefore takes a
cheap "fingerprint" of the vocabulary database (word count, last row id, last
creation time) and compares it when the selection highlight is cleared (which
happens when the dictionary window closes), when you turn a page and when a
lookup event arrives. If the fingerprint changed, the page is rescanned.

## Limitations

- For words with several senses, the **first** sense is shown. The sense is
  not chosen from the context. This is the same restriction as inline-hints.
- Dictionary hints only appear for words that have an entry in an enabled
  dictionary; words without an entry get no hint.
- Words starting with a capital letter are skipped for **dictionary hints**
  (proper-name filter). Vocab words are not skipped.
- Dictionary hints are only shown for words of at least three plain ASCII
  letters, and root finding is designed for English word forms. Vocab words
  have no such restriction. A VocabBuilder entry that contains several words
  (a phrase) cannot be matched, because the page is matched word by word.
- Per page scan, at most 3,000 words are read and at most 12 words that are
  not yet cached are looked up. Further words are picked up on later visits
  and rescans. Results (including "not found") are cached.
- At most 20,000 VocabBuilder words are used for marking.
- Page underlining needs reflowable (crengine) documents such as EPUB. In
  other formats, such as PDF, only the highlight-menu actions are available.

## Troubleshooting

**The new actions are greyed out in the selection menu.**
They are enabled only on devices that report clipboard support to KOReader.

**The panel says "No active dictionary".**
Install a StarDict dictionary and enable it in KOReader's dictionary settings.

**Nothing is underlined.**
Check *Auto-mark words* in the Underlex menu, and that *Underline vocab words*
and/or *Underline dictionary hints* are enabled. Dictionary hints also need at
least one enabled dictionary.

**An underline looks outdated after changing VocabBuilder.**
Use *Clear mark cache* in the Underlex menu to force a full rescan.

**A word has no bubble content.**
The bubble says "Not found in dictionary" when neither the word nor any
candidate root is a headword in your enabled dictionaries.

## Project structure

| File | Purpose |
| --- | --- |
| `_meta.lua` | Plugin name and description shown in KOReader. |
| `LICENSE` | AGPL-3.0 licence text. |
| `main.lua` | Plugin entry point: settings, menu, lookup flow, history, page events. |
| `actions.lua` | Registers the actions in the highlight (selection) menu. |
| `context.lua` | Book title, author, chapter and the sentence around a selection. |
| `popup_lookup.lua` | Selection cleaning and lookup variants (case handling). |
| `local_lookup.lua` | Dictionary lookup through KOReader's `sdcv` interface, meaning extraction, root fallback. |
| `gloss.lua` | Short-meaning extraction and cleanup of verbatim meanings (IPA removal, etc.). |
| `underlex_morph.lua` | Generates candidate root forms of English words. |
| `vocab_store.lua` | Reads and writes the VocabBuilder SQLite database; change fingerprint. |
| `viewer.lua` | The bottom panel (history, refresh, tap-to-lookup). |
| `word_mark.lua` | Scans the page, draws underlines and handles taps on marked words. |
| `underlex_underline.lua` | Underline drawing and foot-cream style settings. |
| `underlex_tooltip.lua` | The tap-to-view speech bubble. |

## Privacy

Underlex works entirely offline. It contains no network code, and nothing is
sent off the device. It reads your dictionaries and the VocabBuilder database,
and writes to the VocabBuilder database only when you confirm adding a word.

## Acknowledgements

Underlex builds on ideas and styling from other KOReader plugins:

- **AI-Dictionary** – the look and behaviour of the bottom panel and history.
- **inline-hints** – the page-marking behaviour and short-meaning logic.
- **foot-cream** – the underline drawing, the speech-bubble and the style
  settings shared with it.

Details and credit:

- **[AI Dictionary for KOReader](https://github.com/SahandMalaei/ai-dictionary-koreader)**
  by **Sahand Malaei** (GPL-3.0) – the bottom panel with its history buttons
  (‹ ↻ › ✕), the recursive tap-to-look-up behaviour, the selection cleaning and
  the selection-context helpers (`viewer.lua`, `popup_lookup.lua`, `context.lua`)
  follow this plugin. AI Dictionary itself credits
  [AskGPT](https://github.com/drewbaumann/AskGPT) by **Drew Baumann** as its
  foundation.
- **[inline-hints](https://github.com/omer-faruq/inlinehints.koplugin)** by
  **omer-faruq** (AGPL-3.0) – the page scan (DOM walk over visible words), the
  dictionary-hint marking and the short-meaning extraction (`gloss.lua`,
  `word_mark.lua`) are simplified, independent re-implementations of its
  approach. Underlex uses your installed StarDict dictionaries instead of
  inline-hints' bundled language pack.
- **[foot-cream](https://github.com/Fank1/foot-cream)** by **Erik Fanki**
  (AGPL-3.0-or-later, Copyright (C) 2026 Erik Fanki) – Underlex's underline
  drawing (`underlex_underline.lua`) and speech bubble (`underlex_tooltip.lua`)
  are adapted from foot-cream's code, and Underlex reads foot-cream's styling
  settings.
- **[KOReader](https://github.com/koreader/koreader)** (AGPL-3.0) and its
  **VocabBuilder** plugin – the host application, the `sdcv` dictionary interface
  and the vocabulary database that Underlex reads.

## License

Underlex is licensed under the **GNU Affero General Public License v3.0**
(AGPL-3.0); the full text is in [LICENSE](LICENSE). It contains code adapted
from foot-cream (AGPL-3.0-or-later), inline-hints (AGPL-3.0) and AI Dictionary
for KOReader (GPL-3.0), and it runs inside KOReader, which is also AGPL-3.0.
Section 13 of the GPLv3 allows GPL-3.0 code to be combined with AGPL-3.0 work;
the GPL terms continue to apply to the parts adapted from AI Dictionary. If you
distribute a modified version, ship its source under the same terms.

## Word forms in vocab marking

A page word is underlined when it is the saved vocab word **or a form of it**
(plural, -ing/-ed, -ly/-ness/... suffixes, irregular forms, common prefixes):
vocab "grammar" → "grammars" is underlined too; vocab "hulk" → "hulking";
vocab "go" → "went". It also works the other way (vocab "classes" → page "class").
Tapping shows the saved word's meaning, with a `↳ word` line when the page word
is only a form of it. Menu: **Also underline word forms** turns this off if a
false match ever bothers you (e.g. "react" ← "act").
