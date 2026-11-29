# Readwise Reader for Kindle (KOReader plugin)

Read your [Readwise Reader](https://readwise.io/read) library on a jailbroken Kindle, laid out like a bookshelf.
Documents download as clean EPUBs (or PDFs). Your highlights, notes, reading progress and "finished" status go
back to Reader. You can browse, search, tag and triage your whole library on the device, and it works offline.

> Unofficial. Not affiliated with or endorsed by Readwise.

<p align="center">
  <img src="docs/images/home.png" width="270" alt="Home: continue-reading shelf and library tiles">
  <img src="docs/images/inbox-shelf.png" width="270" alt="Inbox as a bookshelf">
  <img src="docs/images/reading-toolbar.png" width="270" alt="Reading toolbar">
</p>

## Features

**A library that feels like one**
- Every saved document is a book on a shelf: type, length, title, author/site, reading progress, and NEW / ✓ Finished badges. Books (EPUBs) get dark covers.
- The home screen has a *Continue reading* shelf, plus tiles for Inbox, Later, Shortlist, Archive, Feed, On Kindle, Library (by type), Tags, Highlights, Search, Add link and Daily Review.
- When you close a document you land back on the **same page of the list**, with the book you just read outlined. No more paging forward again.
- Want more per page? Switch to *Cards* or *Compact* in ☰ → View.

**Lists**
- Instant sort (newest/oldest saved, published, recently opened, most read, shortest, longest, title, author, site) and filters (type, reading status, length, tag, find-in-list). All of it works offline from a local index.
- Swipe left/right (or ‹ ›) to turn pages. Tap "Page x of y" to jump to a page. ↶ goes back, ⌂ goes home, and swiping down also goes back.
- **Tap** a book to open it (it downloads on demand). **Long-press** for its details and actions: open / download / remove from Kindle, move to Inbox / Later / Shortlist / Archive, tags, document note, mark seen, its highlights, delete.

**While reading**: tap the bottom of the page for the reading toolbar:
- `‹ Library` · `Contents` · `Highlights` · `Bookmark`
- `Aa Text` (KOReader's font & layout menu) · `Skim` · `Search` · `Menu`
- `✓ Archive` · `Move…` · `Tags…` · `Note…`

The toolbar shows the title, current chapter, % read, minutes left and which list the document is in.
KOReader's own bottom menu is still there: use `Aa Text`, or swipe up from the bottom edge.

**Sync**
- Downloads documents from Shortlist / Later / Inbox (and optionally Feed). Articles become EPUBs with their images; PDFs stay PDFs.
- Sends highlights and notes you make on the Kindle to Reader.
- Sends reading progress, and moves, tags and notes you make on the Kindle (queued while offline).
- When you mark a document *Finished*, it's archived in Reader and removed from the Kindle.
- Documents you archived elsewhere (phone, web) are removed from the Kindle.
- Auto-sync when Wi-Fi connects or the Kindle wakes: sends your changes and picks up changes made elsewhere. It doesn't download new documents.
- The first time you open a document, it jumps to where you got to in Reader on your other devices.

**More**
- **Search**: titles & authors (instant, offline) or full text inside your documents (online).
- **Highlights**: semantic "search by meaning" across all your Readwise highlights, plus recent highlights.
- **Daily Review**: today's Readwise review as a small book.
- **Links inside documents**: *Read here* opens the linked page as a clean EPUB (or the Reader document it points to); *Save to Reader* adds it to your library.
- **Add a link** to Reader from the Kindle.
- KOReader gesture actions: *Readwise: sync*, *Readwise: open Reader*, *Readwise: daily review*.
- Optional KUAL button that starts KOReader straight into the Readwise screen.

<p align="center">
  <img src="docs/images/document-actions.png" width="270" alt="Long-press actions">
  <img src="docs/images/list-options.png" width="270" alt="Sort and filter options">
  <img src="docs/images/back-to-library.png" width="270" alt="Back on the shelf, last book outlined">
</p>

## Requirements

- A **jailbroken Kindle** running **[KOReader](https://github.com/koreader/koreader)**. Developed and tested on a 6" 600×800 touch Kindle with KOReader v2026.07.
- A **Readwise Reader** account and your **access token** from <https://readwise.io/access_token>.
- Optional: **[KUAL](https://www.mobileread.com/forums/showthread.php?t=203326)** for the launcher button.

## Installation

### Option A: over USB (easiest)

1. Download this repository (green **Code** button → *Download ZIP*) and unzip it.
2. Plug the Kindle into your computer.
3. Copy the `readwise.koplugin` folder into `koreader/plugins/` on the Kindle drive, so you have
   `koreader/plugins/readwise.koplugin/main.lua`.
4. *(Optional, KUAL launcher)* Copy `kual/readwise` into `extensions/` on the Kindle drive, so you have
   `extensions/readwise/menu.json`.
5. Eject the Kindle and start (or restart) KOReader.

### Option B: over SSH (if you run an SSH server on the Kindle)

```sh
git clone https://github.com/englishcompiler/readwise_kindle_plugin.git
cd readwise_kindle_plugin
KINDLE_HOST=root@192.168.1.50 ./tools/deploy.sh   # your Kindle's address
```

Restart KOReader afterwards so it loads the plugin.

## Setup

1. In KOReader, open the top menu → **Tools** (🛠) → **Readwise** → **Settings** → **Access token**, and paste your token.
2. Pick what to download under **Settings → Download from** (Shortlist, Later, Inbox, Feed).
3. Connect to Wi-Fi and choose **Readwise → Open Reader**. The first time, it downloads your library index (metadata only, about 20 s).
4. Tap any book to read it, or use **Readwise → Sync now** to download everything in the selected locations at once.

That's it. From now on, closing a document sends its highlights and progress (when online), and auto-sync keeps the library current.

## Settings

All under **Tools → Readwise → Settings**:

| Setting | Default | What it does |
|---|---|---|
| Access token | (none) | Your Readwise token. It's stored on the Kindle only. |
| Download from | Shortlist, Later, Inbox | Which Reader locations *Sync now* downloads (Feed is optional). |
| Max documents on Kindle | 40 | Upper limit for downloaded documents. |
| Skip articles under N words | 50 | Ignore tiny items. |
| Include tweet threads | on | Only long threads / X articles (300+ words). |
| Include PDFs | on | |
| Download images | on | Embed article images in the EPUB. |
| Archive in Reader when finished | on | Marking a book *Finished* archives it in Reader and removes it from the Kindle. |
| Remove docs archived elsewhere | on | Remove local copies of documents no longer in the synced locations. |
| Send highlights when closing a document | on | |
| Auto-sync changes when Wi-Fi connects / on wake | on | Sends changes and fetches library updates. No downloads. |
| Show documents as | Bookshelf | Bookshelf (covers), Cards (title + details) or Compact (one line). |
| Reading toolbar on bottom tap | on | Off = bottom tap opens KOReader's own menu as before. |
| Open documents at your Reader position | on | Jump to your progress from other devices on first open. |

## Where things are stored

| Path on the Kindle | Contents |
|---|---|
| `/mnt/us/readwise/` | Downloaded documents (EPUB/PDF), Daily Review, pages opened with *Read here* |
| `koreader/settings/readwise.lua` | Your token, settings and the document ↔ file map |
| `koreader/settings/readwise_library.json` | Offline index of your Reader library (metadata) + queued changes |

Your token is only sent to `readwise.io` (Reader API v3, Readwise API v2 and Readwise's MCP endpoint for search, highlights and Daily Review).

## Troubleshooting

- **"Set your Readwise access token first"**: see *Setup* step 1.
- **Nothing downloads**: check Wi-Fi, and that the locations you want are ticked under *Download from*. Items with no readable text (e.g. DRM-protected books) are skipped and counted in the sync summary.
- **Library looks out of date**: open Reader → ☰ → *Check Reader for changes*, or *Rebuild library index*.
- **Rate limited**: the plugin waits and retries by itself. Big first syncs can take a few minutes.
- **Something crashed**: look in `koreader/crash.log` for lines mentioning `readwise`.

## Development

The plugin is plain Lua running on KOReader's LuaJIT. No build step.

| File | Purpose |
|---|---|
| `main.lua` | Plugin entry point: menu, settings, sync triggers, reading-toolbar hook |
| `rwreader.lua` | The Readwise screen: home, lists, filters, search, document actions |
| `rwlist.lua` | E-ink list widget: bookshelf covers, cards, compact rows, tiles, paging |
| `rwbar.lua` | Reading toolbar shown on bottom tap |
| `rwlib.lua` | Offline library index + outbox of pending changes |
| `rwsync.lua` | Downloading, highlight/progress sync, archiving, Daily Review |
| `rwepub.lua` | Builds EPUBs from Reader's HTML |
| `rwlinks.lua` | *Read here* / *Save to Reader* for links inside documents |
| `rwapi.lua` | Readwise / Reader / MCP HTTP client |

Helpers in `tools/` (set `KINDLE_HOST=root@<kindle-ip>`):

- `deploy.sh`: copy the plugin and KUAL launcher to the Kindle.
- `kshot.py out.png`: screenshot the Kindle screen (600×800 framebuffer; adjust for other models).
- `ktap tap X Y` / `hold X Y` / `swipe X1 Y1 X2 Y2`: send touches to the Kindle to test the UI remotely.

Syntax-check before deploying with `luajit -bl file.lua > /dev/null`.

Screenshots in this README use a made-up demo library.

## License

[MIT](LICENSE)
