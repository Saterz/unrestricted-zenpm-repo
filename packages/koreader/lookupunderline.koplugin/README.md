# lookupunderline.koplugin

A [KOReader](https://github.com/koreader/koreader) plugin that underlines every occurrence of the words you have looked up in the dictionary. Tap an underlined word to see its definition again.

![Looked up word underlined across a page](preview.png)

## Features

- Looked up words are underlined throughout the book, ignoring upper/lower case
- Tap an underlined word to open the dictionary (links and your own highlights keep priority)
- Works with phrases and hyphenated words
- Words are kept per book, or can be shared across all books
- Solid, dashed or dotted line
- Works with EPUB and other reflowable formats, and with PDFs that have a text layer

## Installation

1. On this page, choose **Code → Download ZIP** and unzip it.
2. Rename the folder from `lookupunderline.koplugin-main` to `lookupunderline.koplugin`. KOReader only loads folders whose name ends in `.koplugin`
3. Copy the folder into `koreader/plugins/` on your device.
4. Restart KOReader and open a book.

## Usage

Look up a word as usual, and it gets underlined. Settings are under **Tools → More tools → Lookup underline**.

To remove a word, tap it and choose **Stop underlining this word**, or use **Underlined words** in the plugin's menu.

## Limitations

- Only the exact word is matched: "wonderful" does not underline "wonderfully".
- Underlines are not shown in PDF reflow mode, or in scanned PDFs without a text layer.

## Compatibility

Confirmed working by the author on KOReader 2026.07.1. Also tested with the Linux desktop builds of 2025.10 and 2026.07. Reports from other devices and versions are welcome.

## License

[AGPL-3.0](LICENSE), the same license as KOReader.
