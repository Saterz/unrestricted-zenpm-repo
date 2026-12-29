# Opening message for KOReader

Replace KOReader's `Opening file '/mnt/us/documents/Books/Vor Game, The - Lois McMaster Bujold (47).epub'.` popup with something nicer — or hide it.

| KOReader default | Opening message |
|---|---|
| ⓘ Opening file 'Vor Game, The - Lois McMaster Bujold (47).epub'. | Opening The Vor Game… |

<!-- Add screenshots here: docs/before.png, docs/after.png -->

## Features

- **Styles:** title, title and author, just "Opening…", your own template, hidden, or KOReader's default
- **Real book titles:** reads the title, author and series from the book's metadata (CoverBrowser's cache or the book's settings), and only falls back to a cleaned-up file name (`Vor Game, The - Author (47).epub` → `The Vor Game`)
- **Custom templates** with tokens: `%title`, `%author`, `%series`, `%file`. Type `\n` for a new line. A line whose tokens are all empty is skipped, so `by %author` disappears when the author is unknown
- **Book cover** next to the text (uses CoverBrowser's cached covers)
- **Info icon** on or off, **centered** text, **text size** small / default / large
- **Preview** with the last book you opened
- Language-independent: it hooks the moment a book opens, not the English text

## Install

**From Storefront:** search for `openingmessage` and install.

**Manually:**

1. Download `openingmessage.koplugin.zip` from the [latest release](../../releases/latest) and unzip it.
2. Copy the `openingmessage.koplugin` folder into KOReader's `plugins` folder:
   - Kindle: `/mnt/us/koreader/plugins/`
   - Kobo: `/mnt/onboard/.adds/koreader/plugins/`
   - Android: `koreader/plugins/` in internal storage
   - Over SSH: `scp -r openingmessage.koplugin root@<device-ip>:/mnt/us/koreader/plugins/`
3. Restart KOReader.

## Settings

**Tools (wrench) → More tools → Opening message**

| Option | What it does |
|---|---|
| Style | Title · Title and author · Just "Opening…" · Custom template · Hidden · KOReader default |
| Edit custom template… | Set your own text; switches the style to Custom |
| Show book cover | Shows the cover next to the text (needs CoverBrowser enabled) |
| Show info icon | The ⓘ icon, when the cover is off |
| Center text | Center or left-align |
| Text size | Small · Default · Large |
| Preview with last book | Shows the message for the last book you opened |

### Template examples

```
Opening %title…
📖 %title\n%author
%title\n%series
Loading…
```

## How it works

KOReader shows the "Opening file" message first thing in `ReaderUI:showReaderCoroutine`. The plugin wraps that function to remember which file is opening, and adjusts the options of the next `InfoMessage` before it's built: text, icon, cover image, alignment, font size, or `invisible` (the same flag KOReader uses for seamless opens). Nothing else is changed, and any error falls back to KOReader's default message.

## Compatibility

Developed on a jailbroken Kindle Paperwhite 5 with KOReader 2025+. It only touches the opening popup, so it's designed to sit alongside home-screen plugins like Bookshelf, Simple UI and Project: Title.

If you used a user patch to change this message before, remove it from `koreader/patches/` so the two don't both apply.

## License

MIT
