# v1.0.0 · 2026-12-09

## Opening message v1.0.0

Replaces KOReader's `Opening file '/mnt/us/documents/…/Vor Game, The - Author (47).epub'.` popup with something cleaner, or hides it.

### Features
- **Styles:** title, title and author, just "Opening…", custom template, hidden, or KOReader's default
- **Real titles:** uses the book's metadata (CoverBrowser cache or the book's settings), falling back to a cleaned-up file name
- **Custom templates** with `%title`, `%author`, `%series`, `%file`; `\n` for a new line; lines whose tokens are all empty are skipped
- **Book cover** next to the text (uses CoverBrowser's cached covers)
- Info icon on or off, centered text, text size, and a preview with your last book
- Works in any KOReader language

### Install
1. Download `openingmessage.koplugin.zip` below and unzip it.
2. Copy the `openingmessage.koplugin` folder into KOReader's `plugins` folder (Kindle: `/mnt/us/koreader/plugins/`).
3. Restart KOReader. Settings are under **Tools → More tools → Opening message**.


Tested on a Kindle Paperwhite 5 with KOReader 2025+.
