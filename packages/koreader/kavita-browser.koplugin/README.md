<p align="center"><img src="assets/kavita-browser-icon-128.png" width="96" alt=""></p>

# Kavita Browser for KOReader

[Français](README.fr.md)

Browse, download and read your [Kavita](https://www.kavitareader.com) library on an e-reader. Kavita Browser is a [KOReader](https://koreader.rocks) plugin that turns your Kavita server into a touch-friendly comic and ebook library, with a reader tuned for E Ink, offline reading, and reading progress synced both ways with Kavita.

It was built for a child reading comics on a colour E Ink reader, so it also has an optional child mode protected by a parent PIN and a bedtime timer.

<!-- Screenshots: add device captures to assets/screenshots/ and list them here. -->

## Features

**Your Kavita library on the reader**
- Explore Kavita libraries, series and volumes with large covers, series details and search.
- Keep favourite series in *My library*, sorted by last read, with a “Read” mark on finished series.
- Reading direction taken from your Kavita reading profile, and changeable per series.

**Read right away, or offline**
- Open a volume that is not downloaded yet: pages stream from Kavita while the full CBZ downloads in the background.
- Download one volume or a whole series; the next volume is prepared while you read.
- Downloads are checked before use, survive interruptions, and stay readable without Wi-Fi.
- See free space at a glance and free it up (read volumes, series no longer in the library).

**Synced with Kavita**
- Pages read, finished volumes and read / unread marks are sent to Kavita, like its web reader. Offline progress is sent when Wi-Fi comes back.
- Progress made elsewhere (the Kavita website, another device) comes back to the reader.

**A reader made for E Ink comics**
- Full-page display with the next page prepared in advance and adjustable screen cleaning against ghosting.
- Smart crop of white margins and lone page numbers, per series.
- Page, strip-by-strip or panel-by-panel reading; long-press a panel to zoom; pinch to zoom.
- Landscape double pages rotated to fill the screen; contrast and colour boost.
- EPUB books with adjustable text size and table of contents.
- Prefer KOReader’s own reader? Choose it in the settings.

**For children and parents**
- Child mode: KOReader’s menus and the app settings are locked behind a parent PIN; reading stays one tap away.
- Bedtime timer with an optional automatic start every evening, a gentle warning, and a “Good night!” screen until a wake-up time you set for each day of the week.
- A *Games* tab for KOReader game plugins, such as [Chess for KOReader](https://github.com/yannickglt/koreader-chess).

**Device controls in one place**
- Wi-Fi, battery, frontlight and storage panels in the header, without digging into KOReader’s menus.

## Requirements

- **A Kavita server** reachable from the reader, and a Kavita account allowed to download. The plugin uses Kavita’s REST API (the OPDS URL is only used to sign in). It was developed against the Kavita 0.9 API; older servers may lack some endpoints.
- **A reader running KOReader.** Tested on a Tolino Vision Color (Kobo-based) with KOReader v2026.07.1. Other KOReader devices should work; see [Known limitations](#known-limitations).

## Installation

### 1. Install KOReader

If KOReader is not on your reader yet, follow the official guide for your device:

- [Kobo](https://github.com/koreader/koreader/wiki/Installation-on-Kobo-devices) (also recent Tolino models such as Vision Color and Shine Color, which run Kobo firmware)
- [Kindle](https://github.com/koreader/koreader/wiki/Installation-on-Kindle-devices)
- [PocketBook](https://github.com/koreader/koreader/wiki/Installation-on-PocketBook-devices)
- [Android](https://github.com/koreader/koreader/wiki/Installation-on-Android-devices)
- Other devices: see the [KOReader wiki](https://github.com/koreader/koreader/wiki).

### 2. Install the plugin

1. Download `kavitabrowser-<version>.zip` from the [latest release](https://github.com/yannickglt/kavita-browser/releases/latest).
2. Quit KOReader and connect the reader to your computer over USB.
3. Unzip the archive and copy the `kavitabrowser.koplugin` folder into KOReader’s `plugins` folder:

   | Device | Plugins folder (from the USB root) |
   |---|---|
   | Kobo, Tolino | `.adds/koreader/plugins/` (`.adds` is hidden on macOS: press <kbd>⌘</kbd><kbd>⇧</kbd><kbd>.</kbd> in Finder) |
   | Kindle | `koreader/plugins/` |
   | PocketBook | `applications/koreader/plugins/` |
   | Android | `koreader/plugins/` in internal storage |

4. Eject the reader safely and start KOReader.

### 3. First launch

1. Open **Kavita Browser** from KOReader’s top menu (you can also bind it to a gesture: action “Kavita Browser”).
2. Create the parent PIN (four digits).
3. Open **Connection** and choose one of:
   - **Kavita OPDS URL**: paste the OPDS URL shown in Kavita under *User Settings › 3rd Party Clients* (it looks like `https://your-server/api/opds/<key>`). See [Kavita’s OPDS guide](https://wiki.kavitareader.com/guides/features/opds/).
   - **Kavita account**: server address, username and password.
4. Browse **Explore**, add series to **My library** with the heart, and start reading.

The interface starts in French: switch it to English in **Parent settings › Language**. Typing a long URL on an E Ink keyboard is tedious, so you can also store it from your computer while the reader is connected:

```sh
python3 tools/set_connection.py --reader-root /path/to/reader   # Kobo/Tolino layout; asks for the URL without echoing it
```

Use a dedicated Kavita account for the reader, limited to the libraries it should see: the plugin never goes beyond that account’s permissions. To open Kavita Browser automatically when KOReader starts, turn on **Open at startup** in the parent settings.

## Privacy and security

- Like KOReader’s own OPDS catalogue, the plugin stores the OPDS URL (which contains a personal key), or the account password, **in plain text** in KOReader’s data folder (`kavitabrowser/settings.json`). Anyone with USB access to the reader can read it. Never share that file.
- Credentials are never shown on screen, written to logs or included in error messages. The parent PIN is stored as a salted SHA-256 hash.
- Redirects are refused and TLS verification is left to KOReader.
- Child mode locks KOReader’s usual menus and the app settings. It is not a lock of the device firmware: check other plugins’ gestures on your device.

## Known limitations

- The default download folder is `/mnt/onboard/Books/Kavita` (Kobo/Tolino). On other devices, change it in **Parent settings › Album folder** before downloading.
- Each Kavita volume must be a single CBZ or EPUB file (non-ZIP64, up to 4 GiB). PDFs are not supported.
- A server that only allows OPDS, without REST API access, is not enough: there is no pure-OPDS browser.
- For EPUBs, Kavita counts sections, so only the end of a book syncs back; the reading position stays the reader’s.
- KOReader’s reading statistics only see books opened in KOReader’s own reader.

## Documentation

- [Configuration and data](docs/configuration.md): connection modes, local files, downloads, reading profiles, PIN recovery.
- [Testing on a device](docs/device-testing.md): manual checklist for a real reader.

## Development

Tests run on a computer with the Lua 5.1 engine of [Lupa](https://github.com/scoder/lupa); they mock KOReader and Kavita. Gestures, rendering, Wi-Fi and device processes still need a real reader.

```sh
uv venv .venv
uv pip install --python .venv/bin/python -r requirements-dev.txt
.venv/bin/python tests/run.py       # test suite
.venv/bin/python tools/check.py     # Lua syntax and shipped files
python3 tools/package.py            # builds dist/kavitabrowser-<version>.zip
```

To install the working copy on a Kobo/Tolino mounted over USB (a dated backup of the previous version is kept in `.adds/koreader/kavitabrowser-backups/`):

```sh
python3 tools/deploy.py --reader-root /path/to/reader           # preview
python3 tools/deploy.py --reader-root /path/to/reader --apply   # write
```

Code layout, in `kavitabrowser.koplugin/kavitabrowser/`:

| Module | Role |
|---|---|
| `main.lua` (plugin root) | KOReader menu, startup, reader events, menu protection |
| `runtime`, `platform` | Wiring, files, network workers, KOReader bindings |
| `api`, `transport` | Kavita REST API, authentication, timeouts, errors |
| `model`, `controller` | Library, progress, download queue, navigation, sync |
| `view`, `layout`, `dialogs`, `panel`, `panels`, `ring` | Screens, settings sheets, header panels |
| `viewer`, `crop`, `reader` | Built-in reader, smart crop, KOReader reader integration |
| `timelimit`, `lockscreen` | Bedtime timer and “Good night!” screen |
| `games` | KOReader plugins shown in the *Games* tab |
| `store`, `cache`, `publication`, `auth`, `hash`, `i18n` | Storage, cache, download recovery, PIN, SHA-256, translations |

## Contributing

Bug reports and pull requests are welcome. Before opening a pull request, run the tests and `tools/check.py`, and say which reader and KOReader version you tried the change on. Keep any OPDS URL, API key or password out of issues, logs and screenshots.

## License

[MIT](LICENSE). Kavita Browser is an independent project, not affiliated with Kavita or KOReader.
