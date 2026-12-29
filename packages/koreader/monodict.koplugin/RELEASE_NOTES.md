# Improvment · 2026-12-29

## What's new
- **Fix a wrong word by hand.** Long-press **▶** to make the highlighted word one character longer, or **◀** to make it one character shorter. It works in books, in PDFs and in the dictionary window.
  - In vertical books, the button that steps forward is the one that lengthens the word.
  - A word can't be lengthened across punctuation, and it can't be shortened below one character.
  - The characters you cut off become the next word, and 辞書 looks up the word as you fixed it.
  - In a book, the fix is remembered until you close it.
- The README now has a picture, a demo video, and credits.

## Update
1. Download `monodict.koplugin.zip` below and unzip it.
2. Replace the old `monodict.koplugin` folder in `koreader/plugins/` with the new one.
3. Restart KOReader. Your dictionary choices and settings are kept.

## Good to know
- Same limits as v1.0: StarDict dictionaries only, Japanese books only, and no scanned PDFs.
- The new hold-to-adjust feature has been tested on desktop KOReader (2026.07.1 and 2026.03), but not yet on an e-reader.

# First-Release · 2026-12-22

First release of monodict, a KOReader plugin for reading Japanese.

## What it does
- **JP-JP lookups from the book.** Tap a word and it searches your monolingual dictionaries.
- **Word bar.** A bottom bar replaces the status bar in Japanese books. ◀ and ▶ highlight the page word by word, and 辞書 looks up the highlighted word.
- **Arrows inside the dictionary window.** Use ◀ and ▶ to step through the words in a definition. Press 辞書 on one to open it in your JP-EN dictionaries. The JP-JP window stays open underneath until you close it.
- **Horizontal and vertical text.** Both work in EPUBs, and horizontal works in text-based PDFs.

## Install
1. Download `monodict.koplugin.zip` below and unzip it.
2. Copy the `monodict.koplugin` folder into `koreader/plugins/` on your device.
3. Restart KOReader.
4. Open the Search menu, then Monolingual dictionary, and tick your JP-JP and JP-EN dictionaries.

## Good to know
- Dictionaries must be in StarDict format. Yomitan zips need to be converted first.
- The word bar only appears in books detected as Japanese.
- Scanned PDFs and manga are not supported.
- Tested on desktop KOReader 2026.07.1 and 2026.03. It has been tested on an e-reader with the tategumi fork, so vertical text there is suported.
