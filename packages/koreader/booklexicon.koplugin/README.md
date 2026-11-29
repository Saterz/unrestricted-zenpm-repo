# 📖 Book Lexicon for KOReader

One lexicon per book: people, objects, groups, places and other entries, with pictures, facts, notes, quotes and relations between the cards.

> **Test version.** This plugin is a test version of a feature I'd like to propose to [ZenOS](https://github.com/xZenLabs/zen-os) as a pull request. It's published here so people can try it and give feedback first. It also works in plain KOReader without ZenOS (see below).

<p>
<img src="screenshots/01_status_bar.png" width="240" alt="Status bar with the lexicon box">
<img src="screenshots/02_pins_and_lexicon.png" width="240" alt="Pins & Lexicon window">
<img src="screenshots/05_card.png" width="240" alt="A lexicon card">
</p>

## Features

- **A lexicon for each book.** Cards for people, objects, groups, places and other entries.
- **Cards** with a picture, facts ("Rank: Sergeant"), other names, notes and quotes from the book with their page.
- **Relations** between cards: Family, Friend, Enemy, Partner, Member of / Has member. A relation is set on both cards at once. You can rename the types, change their order or add your own.
- **Long-press a name** that has a card to open the card. Words without a card open the dictionary as usual.
- **"Lexicon" in the highlight menu** creates a card for the selected name. If you select a longer passage, it's added to a card as a quote.
- **A box in the status bar** ("📖 12") shows the number of cards. Tap it to open the "Pins & Lexicon" window, which lists the cards on this page first, then all cards of the book by kind.
- **Plain Markdown files.** Each lexicon is a `lexicon.md` file you can read and edit on a PC.

## With and without ZenOS

| | With ZenOS stable 4.3.2 | Plain KOReader |
|---|---|---|
| Lexicon, cards, relations | ✓ | ✓ |
| Box in the status bar | ✓ right of ZenOS's pin box | ✓ |
| Pins in the "Pins & Lexicon" window | ✓ (ZenOS pins) | – (no pins in KOReader) |
| "Lexicon" in the highlight menu | under ⋮, once *Show other items* is on in ZenOS (Reader › Highlight / Lookup) | ✓ directly |

## Installation

1. Download `booklexicon.koplugin.zip` from the [releases page](../../releases).
2. Unzip it and copy the folder `booklexicon.koplugin` into `koreader/plugins/` on your e-reader.
3. Restart KOReader and open a book.

The menu is under **Tools › Lexicon**.

## Usage

<p>
<img src="screenshots/03_small_card.png" width="200" alt="Small card">
<img src="screenshots/04_all_cards.png" width="200" alt="All cards of the book">
<img src="screenshots/06_choose_card.png" width="200" alt="Choosing a card for a relation">
<img src="screenshots/07_new_card.png" width="200" alt="New card with Save & next">
</p>

- **New cards:** open the list with "Lexicon" in the window, then tap "+ New card". "Save & next" lets you enter several names one after another. You can also select a name in the book and choose "Lexicon".
- **Relations:** on a card, tap "+ Relation" and choose the type, then the card. Fitting kinds come first (people for "Friend", groups for "Member of"). If the card doesn't exist yet, "+ New card …" creates it.
- **Settings** (Tools › Lexicon): switch the lexicon on or off, show the box *Always*, *Only with cards* or *Never*, and edit the relation types.
- **Dispatcher actions** for gestures: "Lexicon: Pins & Lexicon window" and "Lexicon: all cards of the book".

## Where the data is stored

```
koreader/lexicon/Books/<Author - Title>/lexicon.md
koreader/lexicon/Books/<Author - Title>/<pictures>
```

(The folder is called `Bücher` instead of `Books` when KOReader runs in German.)

A card in `lexicon.md` looks like this:

```markdown
## Jurgen
Kind: Person
Also: Ferik Jurgen
Picture: Jurgen.jpg
Rank: Gefreiter
→ Friend: Ciaphas Cain
→ Member of: Imperiale Garde

- Riecht furchtbar, verfehlt aber nie. — *p. 12*
- > »Mit Verlaub, Sir, das ist ein Ork.« — *p. 27*
```

The previous version of the file is kept as `lexicon.md.bak` every time it's saved.
If the file was changed on a PC while the book was open, the lexicon doesn't overwrite it; open the lexicon again to see the new version.
The lexicon remembers its folder for each book, so it stays with the book if you change the book's title or author later.

**→ [Filling the lexicon on a PC](GUIDE.md):** the file format, pictures, copying and sharing lexicons.

## Status

- Version 0.1.2, a test version.
- Tested in the KOReader emulator (KOReader 2026.07) with ZenOS stable 4.3.2, and without ZenOS. Not yet tested on a device.
- Interface languages: English and German (follows KOReader's language).

Feedback and bug reports are welcome under [Issues](../../issues).

## License

GPL-3.0, like ZenOS. The pin icons come from ZenOS.
