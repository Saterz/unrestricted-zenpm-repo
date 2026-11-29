# v0.8.1 · 2026-11-28

An optional SimpleUI library action. Nothing changes until you turn it on: SimpleUI keeps its own Library tab until you replace it with Library GUI.

- **Use as SimpleUI library page.** Opt-in, off by default (including for a Library saved before this setting). The switch is under ☰ → Library, and in the Library's ☰ menu. When SimpleUI is installed, Library GUI adds a navigation action named **Library GUI**. Nothing is registered when SimpleUI is not installed.
- **Swap the tab.** SimpleUI's own Library tab cannot be removed by another plugin, so take it off the bar yourself: SimpleUI's settings (the gear, or hold the bar) → **Bars** → **Navigation Bar** → **Tabs**, remove **Library**, and add **Library GUI**. Leave **Home** where it is. A Reading Log module on that home page stays.
- **No SimpleUI code is included.** The switch only registers an action with SimpleUI's public hook. Library GUI stays MIT. Thanks to u/Aladris666 (Reddit), who asked for this.

**Kindle zip:** `library.koplugin-v0.8.1.zip`.

SHA256: `f477177fc10875bfc94d73f0d9883f3c43cd15b501c6f24ae3cf1718782325a2`

Unzip into `koreader/plugins/`, replacing the old `library.koplugin`, or use ☰ → **Updates** in the Library.

# v0.8.0 · 2026-11-27

An optional Reading log home page, built on KOReader's own reading statistics. Nothing changes until you turn it on: the home page stays the Library until you choose Reading log under ☰ → Library → **Home page**.

- **Reading log home page.** Opt-in. **Home page** is **Library** (the default, including for settings saved before this release) or **Reading log**. On startup and After closing a book are unchanged.
- **Continue reading.** A cover row by default: whole 2:3 covers, a thin progress bar, and the percent. **Card** (one book at a time) is opt-in.
- **Stats style.** **Standard** by default: a boxed This week tile with weekday rings, two large averages, and the streak. **Minimal** and **Detailed** are opt-in. Detailed has a single rounded Today / Month / Year control.
- **Goals.** **Daily goal** and **Yearly book goal** are off by default. A finished book counts for a year when its sidecar says complete and `summary.modified` falls in that year.
- **Reading log provider.** Built-in (the default), the Reading Log plugin, or a dispatcher action you name.
- **Data.** Reads KOReader's `statistics.sqlite3` read-only. If statistics are off, Continue reading still shows with a note to turn them on.
- **Design.** Calm black and grey for e-ink, and night mode inverts it cleanly. The layout is inspired by SimpleUI and the Reading Log plugin; no code was copied, and the plugin stays MIT. Thanks to u/Aladris666 (Reddit) for the idea.

**Kindle zip:** `library.koplugin-v0.8.0.zip`.

SHA256: `45328c4193d6c974cdba745df7384eeb6fa27fc68508a64c62d920724ab0d151`

Unzip into `koreader/plugins/`, replacing the old `library.koplugin`, or use ☰ → **Updates** in the Library.

# v0.7.9 · 2026-11-19

The left-edge vertical brightness swipe is now off by default. Turn it on under Gestures → Left-edge brightness. An explicit Brightness gesture binding still works.

- **Left-edge brightness.** Off by default, including for a Library saved before this setting. A vertical swipe on the left edge no longer sets the frontlight unless **Left-edge brightness** is on. The switch is in the Library's ☰ menu next to Gestures, inside that Gestures list, and under ☰ → Library next to Gestures. Off, that edge does whatever the file browser or the Left edge gesture says. A gesture set to Brightness still slides the light when the setting is off. A slide already underway still finishes. Warmth on the right edge is unchanged.

**Kindle zip:** `library.koplugin-v0.7.9.zip`.

SHA256: `681982151df35ea940dadb5c397a73f507e27e541ee131d2ffe288a66dc69add`

Unzip into `koreader/plugins/`, replacing the old `library.koplugin`.

# v0.7.8 · 2026-11-12

Home-screen options requested by @drkhn1234 (#11–#17). Existing behaviour stays the default.

- **Status bar text.** In the Library's ☰ menu, and under ☰ → Library → **Status bar text**. **Small** (the default) is the original status-bar face. **Match clock** uses the same size and weight as the battery-icon clock. The battery symbol stays KOReader's icon. A saved settings table with no `status_bar_size` key stays Small, and the rest of that table is left as it was. Thanks to @drkhn1234 (#16).
- **Filter expands shelf.** In the Library's ☰ menu, and under ☰ → Library. On (the default, which is how v0.7.7 worked): choosing Unread, Reading, or another filter hides the widgets so the book list can use that space. Off: a filter leaves the shelf expanded or collapsed exactly as it was. A saved settings table from v0.7.7 has no such key, and keeps the old behaviour. Thanks to @drkhn1234 (#11).
- **Widget covers.** In the Library's ☰ menu, and under ☰ → Library → **Widget covers**. **Compact** (the default) is the original 120-pixel cap, so an update looks the same as v0.7.7. **Fill** grows the covers to the space under the widget title, still at the cover's usual shape. A saved settings table with no `widget_covers` key stays Compact, and its view and per-shelf memory are left as they were. Thanks to @drkhn1234 (#12).
- **A–Z when short.** In the Library's ☰ menu, and under ☰ → Library. **One side** (the default, the v0.7.7 column on the right), **Auto** (split #–M and N–Z only when one column is too short), or **Always split**. The minimum letter size still does not change how tall the shelf is. A saved settings table with no `az_layout` key stays One side, and its view memory is left alone. Thanks to @drkhn1234 (#14).
- **Letter tap keeps shelf expanded.** Off by default: tapping a letter collapses an expanded shelf, as turning the page does. On, the shelf stays expanded. Swipe up to expand works after a letter tap either way. That stuck gesture was a bug. Thanks to @drkhn1234 (#15).
- **Tabs along the bottom.** Books, Collections, Authors and Series can sit under the footer, where a thumb reaches them on a Kindle. The choice is in the Library menu and in ☰ → Library. It is off by default: the row stays under the search bar, next to the filters, and the bottom row stays the page controls. The widgets and the filters do not move with it. A saved settings table with no `tab_row` key stays at the top, and its view and per-shelf memory are left as they were. Thanks to @drkhn1234 (#17).
- **Layout button.** In the Library's ☰ menu, and under ☰ → Library → **Layout button**. **Classic** (the default, which is how v0.7.7 cycled) is cover grid, list, compact, and compact in two columns. **Layouts only** is cover grid, list, and a two-column list, and that tap does not change the row size. Compact, Cover only, and List · 2 columns stay in the view menu either way, and the size button still reaches small, medium, and large on whatever layout is showing. The size button always steps large, then medium, then small. The old jump from the largest covers straight to the smallest was a bug, so it is not a setting. A saved compact or compact-two-column layout, and a saved column count of 3, 4, or 5, are kept. An unknown view name becomes the cover grid. Thanks to @drkhn1234 (#13).
- **Settings backup.** Before the in-plugin updater installs a new version, it copies the Library settings to KOReader's settings folder as `library_plugin_settings.backup.YYYYMMDD-HHMMSS.lua` and keeps the last three. ☰ → Library → **Settings backup** can write one now, restore a copy (pick it, then confirm), or reset the Library settings to the defaults (confirm; a backup is written first). A restore checks the file and runs the usual settings migrations. The plugin saves through KOReader's settings and flushes them. It does not edit `settings.reader.lua` itself.

**Kindle zip:** `library.koplugin-v0.7.8.zip`.

SHA256: `f10c866046235ec1d78955284113bf2b0373923f9c5119939bef0614687cc0ac`

Unzip into `koreader/plugins/`, replacing the old `library.koplugin`.

# v0.7.7 · 2026-11-12

A new Author, then year sort, just after Author.

- **Author, then year.** A sort just after Author, in the footer picker and the ☰ menu. Books are ordered by the first author (unknown authors last), then by publication year, oldest first. A book with no year follows that author's dated books. The same title, then the file path, breaks a tie. The year is Calibre's publication date when the library has one (the 0101-01-01 placeholder is ignored), otherwise a date KOReader already stored, otherwise the year in an EPUB's OPF. The A–Z strip follows the author, as it does for Author. Rows that show a sort date show that year.

**Kindle zip:** `library.koplugin-v0.7.7.zip`.

SHA256: `4ba6ffd452b56fb771f5f07a1cf6250eec240fe9301dd3240afcb10eabca4e1f`

Unzip into `koreader/plugins/`, replacing the old `library.koplugin`.
