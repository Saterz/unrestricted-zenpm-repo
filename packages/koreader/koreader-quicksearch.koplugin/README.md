<p align="center">
  <picture>
    <img src="docs/banner.png" alt="Quick Search for KOReader — instant library search and in-place filtering" width="100%">
  </picture>
</p>

# Quick Search for KOReader

Instant library search and in-place filtering for KOReader, built to stay fast on
e-ink hardware.

<p align="center">
  <a href="docs/library-filter.jpg"><img src="docs/library-filter.jpg" alt="Filtering the ZenOS library in place — the matching books stay, everything else is hidden, and the title bar reports the count" width="43%"></a>
  &nbsp;&nbsp;
  <a href="docs/search-dialog.jpg"><img src="docs/search-dialog.jpg" alt="Searching for “tolk” and getting the three Tolkien books, each with author, series and reading percentage" width="43%"></a>
  <br>
  <sub><b>Filter</b> &nbsp;·&nbsp; <b>Search</b> — click either screenshot to open it full size</sub>
</p>

Two ways to find a book, both matching on **title, author, series and filename**
and both **accent-insensitive**:

- **Search** — a dialog that lists matches as you type. Opens the book on tap.
- **Filter** — narrows the library you are already browsing, keeping its covers,
  sort order and collections. Nothing is moved or hidden permanently.

No index to rebuild, no files opened while typing, no background process.

---

## Why another search

KOReader's built-in **File search** matches filenames only and, with metadata
search enabled, opens **every** book to read its title — which is why it needs a
subprocess and a progress dialog, and why it feels slow on a 7" e-ink device.

Quick Search reads the metadata CoverBrowser has already cached, so a keystroke
costs one substring scan per book and nothing else.

| | KOReader File search | Quick Search |
|---|---|---|
| Matches title, author, series | only with metadata search | always |
| Opens the book files while searching | yes | no |
| Results update as you type | no | yes |
| Accent-insensitive (`camara` → `cámara`) | no | yes |
| Filters the library in place | no | yes |
| Works without CoverBrowser | yes | filename only (untested) |

---

## Install

1. Copy the `quicksearch.koplugin` folder into your KOReader plugins directory:

   | Device | Path |
   |---|---|
   | Kobo | `.adds/koreader/plugins/` |
   | Kindle | `koreader/plugins/` |
   | PocketBook | `applications/koreader/plugins/` |
   | Android | `koreader/plugins/` |
   | Desktop | `~/.config/koreader/plugins/` |

   Only the Kobo path is verified — see [Compatibility](#compatibility) before
   installing anywhere else.

2. Restart KOReader. The plugin has no external dependencies and no libraries to
   build.

To remove it, delete the folder and restart. It writes only to
`G_reader_settings` (two numeric preferences) and leaves no other state.

---

## Using it

### Search (dialog)

Open it from any of these:

- **ZenOS**: `Zen Settings → Interface → Navbar (or Controls / Launcher) → Add → Plugin Menu → Quick search`
- **ZenOS / KOReader**: `Add → Action → File browser → Quick search: search the library`
- **KOReader**: `Tools → Quick search`
- **The magnifier**: the plugin replaces the file manager's search entry point,
  so the built-in search button and ZenOS's Search tab open this dialog instead
- **A gesture**: bind the Dispatcher action above

Inside:

| Control | What it does |
|---|---|
| Text field | Results filter on every keystroke (debounced 150 ms) |
| `◀` `▶` | Scroll the result list |
| **Thorough search** | Also match fragments inside words, so `mar` finds `Terramar` |
| **Max _N_** | How many results a query may return (20–2000) |
| **Open** | Open the selected book |
| **Close** | Dismiss |

Each row shows the title, the author and series, and the reading percentage when
the book has been opened.

### Filter (in place)

Open it from `Add → Action → File browser → Quick search: filter this library`,
or from the `Plugin Menu` entry.

Type, and the library behind the dialog narrows immediately; the dialog subtitle
reports how many books match (`Filter "leyes" — 3 books`). **Done** keeps the
filter, **Borrar/Clear** removes it and restores the full library.

The filter applies to the folder you are in, never changes it, and is **not saved
across restarts** — reopening KOReader always shows your complete library.

`Quick search: clear the library filter` is a separate action if you want to
clear it from a gesture or a tab.

---

## Design notes

**Metadata from cache, never from the books.** Titles, authors and series come
from CoverBrowser's `bookinfo_cache.sqlite3` through its own public accessor, so
no EPUB is parsed while you type. The only work per keystroke is a lowercase
substring scan over an in-memory list.

**Accent-insensitive matching.** A Spanish library is unusable for search if
`camara` misses `cámara`. Both the query and the indexed text are folded with
`utf8proc_NFKD` plus combining-mark removal. `utf8proc_NFKD` is exported by
KOReader's bundled `libutf8proc` but absent from its generated FFI header, so it
is declared locally; every step is guarded, and if folding is unavailable the
search still works, just accent-sensitively.

**Bounded work on a slow CPU.** The result list builds real widgets for the first
40 rows and represents the rest with a single spacer of the exact same height, so
a 200-result query costs the same as a 40-result one while the scrollbar stays
truthful. Rows materialise as you scroll into them.

**The filter hooks the listing, not the widgets.**
`FileChooser:show_file()` runs per entry before any widget is created, so
rejecting a book there is the cheapest possible filtering point. When ZenOS is
present, its cached item table is keyed on the folder's mtime and would return an
unfiltered list; the plugin calls ZenOS's own invalidation entry point before
refreshing.

**The filter state is text, not a widget.** An indicator pushed with
`UIManager:show()` becomes a top-level window and receives every input event
first, which makes the whole library untappable. The state is written into the
file manager's existing title bar subtitle instead — no widget, no gesture
conflict.

---

## Settings

Available in `Tools → Quick search`, and the result cap also directly in the
search dialog:

| Setting | Range | Default |
|---|---|---|
| Maximum results | 20–2000 | 200 |
| Rows per page | 3–40 | derived from screen height |

Stored in `G_reader_settings` as `quicksearch_max_results` and
`quicksearch_rows_per_page`.

---

## Compatibility

### What is actually tested

One device, one configuration:

| | |
|---|---|
| Device | Kobo Libra Colour (**N428**) |
| Firmware | `4.45.23655` |
| KOReader | `v2026.07.1` |
| Shell | **ZenOS 4.4.1** installed and active |
| Library | ~90 sideloaded EPUBs, Spanish |

That is the whole of it. **Every screenshot, every behaviour and every fix in
this repository comes from that one setup.** There is no test suite, no CI, and
no second device — the plugin is Lua running on an e-reader, and the author has
no way to run it anywhere but a real Kobo.

### What is *not* tested

Be careful with these; treat them as **unverified**, not as supported:

- **Plain KOReader without ZenOS.** The plugin ships a non-ZenOS path — a
  `Tools → Quick search` menu entry and a wrapper around the file manager's own
  search entry point — but it has **never been run**, because ZenOS is installed
  on the only device this was developed against. It may work; nobody has looked.
- **Other Kobo models.** Clara, Sage, Elipsa, Nia, older Libra. Screen geometry
  differs, and the row height is measured at runtime for that reason, but a 7"
  Libra Colour is the only screen this was measured on.
- **Kindle, PocketBook, Android, desktop.** No reason to expect failure — it is
  plain Lua with no hardware dependency — but zero testing.
- **Other KOReader versions.** Built against `v2026.07.1` internals. The widget
  APIs it relies on (`ScrollableContainer`, `InputDialog:addWidget`,
  `FileChooser:show_file`) are long-standing, but they are internal APIs and can
  change without notice.
- **Non-Spanish libraries.** Accent folding is exercised against Spanish
  diacritics. Other scripts are handled by the same UTF-8 path and are untested.

The filter's ZenOS integration is the most version-sensitive part: it calls
ZenOS's internal `_zen_invalidate_item_table_path` so that ZenOS's cached item
table does not return an unfiltered list. That is guarded with a type check and a
`pcall`, so a future ZenOS that renames it degrades to "the filter appears to do
nothing" rather than crashing — but it would be broken.

### If something does break

Open an issue with your device, firmware, KOReader version and whether ZenOS is
installed, plus `crash.log` from the KOReader directory. A report from a
configuration that is not listed above is genuinely useful: it is the only way
any of these untested paths get verified.

---

## Development

Plain Lua, no build step. The entry points:

| File | Role |
|---|---|
| `main.lua` | Plugin object: Dispatcher actions, menu entry, event handlers |
| `quicksearch.lua` | Library index, matcher, result list, search dialog |
| `filter.lua` | `FileChooser:show_file` hook, filter state, title bar subtitle |
| `settings.lua` | `G_reader_settings` accessors and the settings menu |
| `_meta.lua` | Manifest |

Two conventions are worth knowing before sending a patch:

- ZenOS finds third-party plugins by probing `onShow`, `show`, `open`, `launch`,
  `onOpen`, then `on<PluginName>`. **Do not name the launcher `onShow`**: that is
  also a real KOReader event, fired by `UIManager:show()` and propagated to every
  child widget, so a plugin method with that name runs whenever the file manager
  appears. The launcher here is `openDialog()`.
- Any `*Group` widget that is measured with `getSize()` and later mutated needs
  `resetLayout()`; the cached offsets are not invalidated automatically, and a
  stale entry crashes `paintTo` rather than misrendering.

---

## License

AGPL-3.0 with the additional attribution term of section 7(b). See
[LICENSE](LICENSE) and [NOTICE](NOTICE).