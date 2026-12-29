# v1.0.0 · 2026-12-03

First release. Draws a rule under every text line of reflowable books (EPUB, FB2), like the "Ruled line" option in CrossInk.

## Features

- Dotted, dashed or solid rules, across the full content width.
- Thickness from 1 to 4 px, and a vertical offset from -10 to +10 px.
- Each book keeps its own settings. "Use these settings for new books" sets the default, and "Reset this book to the default" drops a book's own settings.
- A "Toggle ruled lines" gesture action.
- Works in page mode, scroll mode and two-page mode. Drop caps and floats don't break the line detection, and search highlights are left alone.

## Install

1. Download `ruledlines.koplugin-v1.0.0.zip` below and unzip it.
2. Copy the `ruledlines.koplugin` folder to `koreader/plugins/` on your device.
3. Restart KOReader, open a book, and go to Typeset → Ruled lines.

Tested on a Kindle Paperwhite. PDF and other fixed-layout documents are not supported.
