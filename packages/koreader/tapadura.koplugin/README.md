# Tapadura

**English** · [Español](README.es.md)

**Your books by universe and series, with the volumes you are missing.** Tapadura is a home screen, library and reading tracker for [KOReader](https://github.com/koreader/koreader). It uses [Hardcover](https://hardcover.app) to know what exists, and keeps working offline.

<p align="center">
  <img src="docs/en/home.png" width="19%" alt="Home: the book being read, what is next on your path and suggestions">
  <img src="docs/en/path.png" width="19%" alt="My path: the books to read next, in your order">
  <img src="docs/en/library.png" width="19%" alt="Library by title, with the alphabet down the side">
  <img src="docs/en/book.png" width="19%" alt="The sheet of a missing book, with a button to copy its title and author">
  <img src="docs/en/progress.png" width="19%" alt="Progress: today, your goals and the month">
</p>

<details>
<summary>See it move</summary>
<p align="center"><img src="docs/en/tour.gif" width="370" alt="From the home to your path, the Cosmere reading order, the library, a book you do not have, your goals and one of them in detail"></p>
</details>

## What makes it different

- **Universes, not just series.** Mistborn, Stormlight and Elantris sit together under Cosmere, each with its own order inside.
- **See the gaps.** Books you do not have appear in their place with a dashed border: *3 · Missing*. Add them to your Hardcover list, or link a file once you get it.
- **Local first.** The screen never waits for the network. What Hardcover said last stays on the device, and your progress is sent when you are back online.

It also has:

- **Home:** keep reading, what is next on your path, and suggestions that say why they are there.
- **My path:** what you want to read next, in your order, mixing series and books you do not have yet. Follow a series or a universe by publication, or write down your own reading order.
- **Discover:** books similar to what you read, and what would complete your series.
- **Progress:** goals for a book by a date, for the books of a year and for each day. It tells you how many pages a day they take and adjusts as you read, or as you do not. Statistics by week, month and year.
- **Reading look:** the same font, size, line spacing and margins in every book.

> **Early version, looking for testers.** I have only tried it on one e-reader, a Kindle Paperwhite 5. If you have a Kobo, a PocketBook or an Android device, [tell me how it goes](https://github.com/sandyeveliz/tapadura.koplugin/issues). This is not an official Hardcover or KOReader plugin.

<sub>The screenshots are from desktop KOReader with a sample library: the covers were drawn for this page and the reading data is made up.</sub>

## Compatibility

| | Status |
|---|---|
| Kindle Paperwhite 5 | Used on the device, KOReader v2026.07.1 |
| Desktop Linux | Tested with KOReader v2026.07.1 at 600x800, 1236x1648, 1080x2340 and 1872x1404 |
| Kobo, PocketBook, Android, other Kindles | Not tried on a device yet |

- **KOReader:** v2026.07.1 is the only version tested.
- **Input:** made for touch screens. Buttons and arrow keys also work, tested on the desktop only.
- **Other plugins:** Cover browser and Reading statistics, both included in KOReader. Covers and titles come from the first, and the Progress screen from the second.
- **Language:** English and Spanish. It follows KOReader's language, or choose one in *Tools → Tapadura → Language*.
- **Network:** optional. A Hardcover account is needed for missing books, suggestions, lists and progress sync.

## Install

You need [KOReader](https://github.com/koreader/koreader) already installed, and a free [Hardcover](https://hardcover.app) account if you want suggestions, your lists and progress sync. Without an account, your library and progress still work.

1. Download **`tapadura.koplugin.zip`** from the [latest release](https://github.com/sandyeveliz/tapadura.koplugin/releases/latest) and unzip it. You get a folder called `tapadura.koplugin`.
2. Connect your e-reader to the computer and copy that whole folder into KOReader's `plugins` folder:

   | Device | Folder |
   |---|---|
   | Kindle | `koreader/plugins/` |
   | Kobo | `.adds/koreader/plugins/` (hidden folder) |
   | PocketBook | `applications/koreader/plugins/` |
   | Android | `koreader/plugins/` |

   It should end up as `koreader/plugins/tapadura.koplugin/main.lua`.
3. Add your Hardcover key, as explained below.
4. Eject the device and restart KOReader. Tapadura opens by itself.
5. In Discover, tap **Link my library**. It takes about two seconds a book, and you can keep reading meanwhile.

### Your Hardcover key

Each person uses their own key. Get yours at [hardcover.app/account/api](https://hardcover.app/account/api). It needs to read the catalog and your library, and to write to your library. Do not use one with the `all` permission: that one can delete your account.

Then choose one way:

- **From the computer (easier, nothing to type on the device).** Inside `tapadura.koplugin`, rename `tapadura_config.example.lua` to `tapadura_config.lua`, open it with any text editor and put the key between the quotes:

  ```lua
  return {
      token = "your key here",
  }
  ```

  On Windows, turn on *View → File name extensions* first, so the file does not end up as `.lua.txt`.
- **On the device.** Open **Discover → Connect my account** and type or paste the key.

If you do both, the one typed on the device is used.

The key is stored as plain text on your device and is only sent to Hardcover. Never share `tapadura_config.lua` or `koreader/settings/tapadura.lua`. If it ever leaks, delete it on that same Hardcover page and create another.

### Update

Copy the new `tapadura.koplugin` folder over the old one and accept replacing files. Do not delete the old folder first if your key is in `tapadura_config.lua`. Your links, path, reading orders and goals are kept elsewhere.

Keep CoverBrowser on (it comes with KOReader): covers and titles come from it.

## Getting around

- Tap a book to open it. Press and hold for its sheet: where you are, how long is left, why it is suggested and what you can do. For a book you do not have, it copies the title and author, to paste in any KOReader text field.
- The library goes from A to Z by universe, series, author or title. Tap a letter on the right to jump to it, and use the filter for unread books, series with volumes missing or favorites.
- To go home from a book: KOReader's menu → **☰** → **Back to home**, or the file cabinet icon.
- From the file browser, the house icon brings you back.
- To go home with a gesture: in KOReader, *Settings → Taps and gestures → Gesture manager*, choose one and pick *General → Show Tapadura*. It works while reading too.

## Offline

Library, path, goals, progress and reading never use the network. Hardcover data is shown as it was last saved, and is requested in a separate process that does not hold up the screen. Tapadura never turns Wi-Fi on by itself.

Your progress is noted when you close or finish a book and when the device sleeps. Without a connection it waits in `settings/tapadura_queue.lua` and is sent later.

If Tapadura ever fails to open, the next time it stays closed and leaves you in the file browser. You can also turn it off in *Tools → Tapadura → Open Tapadura at startup*.

## Contributing

[Issues](https://github.com/sandyeveliz/tapadura.koplugin/issues) are open to everyone: bugs, ideas and device reports. Code changes come as pull requests from a fork; only the maintainer pushes to `main`. **Remove your Hardcover key from any log or file you attach.**

| File | What it does |
|---|---|
| `main.lua` | startup, safe mode, noting what was read |
| `tapadura/home.lua` | home, library, discover and moving between screens |
| `tapadura/screens_book.lua`, `screens_path.lua`, `screens_progress.lua`, `sheet.lua` | the sheet of a book, my path, progress and goals |
| `tapadura/path.lua`, `goals.lua`, `plan.lua`, `stats.lua` | path and reading orders, goals, pages a day, KOReader's statistics |
| `tapadura/kit.lua`, `covers.lua` | visual pieces and covers |
| `tapadura/library.lua`, `groups.lua`, `universes.lua` | local library, series and universes |
| `tapadura/look.lua` | the shared reading look |
| `tapadura/hc.lua`, `data.lua`, `match.lua`, `sync.lua` | Hardcover: requests, saved data, matching, sending |
| `tapadura/i18n.lua` | Spanish texts (English lives in the code) |

Before opening a pull request, on Linux, macOS or WSL with `luajit` and `python3`:

```bash
bash dev/check.sh
```

## License

[Apache 2.0](LICENSE). Copyright 2026 Sandy Veliz · [sandyveliz.vercel.app](https://sandyveliz.vercel.app)
