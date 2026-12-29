# Footnotes for KOReader

Shows the notes of a book at the bottom of the page, like in a printed book.

![The same page without and with the plugin](screenshot.png)

KOReader can already do this when the publisher marked the notes in the right way. Many books are not marked. This plugin finds the notes by itself.

## Install

Download `footnotes.koplugin.zip` from the [latest release](https://github.com/peteti-avinash/footnotes.koplugin/releases/latest), unzip it into the `plugins` folder of KOReader and restart.

## Use

New books: nothing to do.

Books you opened before: tap the top of the screen, go to the tab with style tweaks and choose **Footnotes → Show at the bottom of the page**. You can turn it off in the same place. KOReader may ask to reload the book, say yes.

## Good to know

- It works with EPUB books where the note numbers are links. KOReader already does this for FB2, and it can't follow the links in Kindle files.
- If a book is marked in the right way, KOReader shows its notes even when this is off. That is the style tweak "In-page EPUB footnotes".
- When it finds no notes, it changes nothing.
- The number of pages changes when you turn it on or off. Highlights stay where they are.
- In some books only the first paragraph of a long note is shown.
- I tested it with about 50 books on the desktop version, not on an e-reader yet.

If a book looks wrong, please open an issue with its title and where you got it.

## License

MIT
