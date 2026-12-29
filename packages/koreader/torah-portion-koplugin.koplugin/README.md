# Torah Portion for KOReader

A calm, full-screen weekly reading companion for [KOReader](https://koreader.rocks/).

Open **Tools → Torah Portion** in the file manager or while reading, and you get
this Shabbat's reading at a glance:

- **This Shabbat** — the weekly portion (*parashat hashavua*) or festival reading,
  its English verse reference (e.g. `Genesis 23:1-25:18`), and the Gregorian and
  Hebrew dates.
- **Coming weeks** — a twelve-week reading planner; tap any row for its details.
- **Cycle** — switch between the **Diaspora** and **Israel** reading cycles; the
  choice is remembered in KOReader's settings.
- Combined *parshiyot* (e.g. *Matot-Masei*) and festival readings that displace the
  weekly portion are handled automatically.

Everything is calculated on-device — no network connection is needed.

## Installation

1. Download the latest release, or clone this repository.
2. Copy the plugin folder into KOReader's `plugins` directory:

   ```
   koreader/plugins/torah-portion.koplugin/
   ```

   **On a Kindle:** connect the reader over USB. The KOReader folder sits at
   `/mnt/us/koreader` on the device (it appears at the root of the mounted drive,
   e.g. `/Volumes/Kindle/koreader` on macOS). Copy `torah-portion.koplugin` into
   its `plugins` directory and eject the drive.

   ```sh
   # macOS example
   cp -R torah-portion.koplugin /Volumes/Kindle/koreader/plugins/
   ```

   **On other e-readers:** put it in `koreader/plugins/` on the mounted storage
   (or under `~/.config/koreader/plugins/` on desktop).

3. Restart KOReader. The plugin appears under **Tools → Torah Portion**.

### Updating

Replace the `torah-portion.koplugin` folder with the newer copy and restart
KOReader.

## Usage

| Button | Action |
| --- | --- |
| **This Shabbat** | The coming Shabbat's reading, date cards, and verse reference |
| **Coming weeks** | The next twelve Shabbatot; tap a reading to open it |
| **Diaspora ✓ / Israel ✓** | Toggle reading cycle (saved between sessions) |
| **‹ Previous / Next week ›** | Step through the twelve readings |
| **✕** | Close the view (hardware Back also works) |

The view adapts to small e-ink screens, is navigable with hardware keys
(page-turn / focus keys), and leaves room for the Kindle status bar when
KOReader is launched from KUAL.

## Requirements

- KOReader (recent versions; developed against the current stable release).
- No external dependencies — only the stock KOReader Lua modules are used.

## Project layout

```
torah-portion.koplugin/
├── _meta.lua              KOReader plugin metadata (name, description, version)
├── main.lua               Plugin entry point: menu item, settings, view launch
├── torahportion/
│   ├── ui.lua             Full-screen view: reading card, planner, footer
│   └── core/
│       ├── calendar.lua   Hebrew calendar arithmetic (Rata Die day numbers)
│       ├── sedra.lua      Weekly Torah reading schedule (keviyah tables)
│       └── readings.lua   English book/chapter/verse ranges
└── LICENSE.hebcal-leyning BSD-2-Clause licence for the verse-range data
```

## How it works

`calendar.lua` ports the Hebrew calendar arithmetic from hebcal's `hdate`
(integer Rata Die day numbers, the four *dechiyot* postponement rules, and the
civil-month numbering where Adar I / Adar II are 12 and 13).

`sedra.lua` builds each Hebrew year's reading schedule from its *keviyah*
(whether it is a leap year, the weekday of Rosh Hashana, and the year type),
then indexes it by counting Saturdays from the first Shabbat on or after Rosh
Hashana. Israel and Diaspora differ only in the tables chosen for a few
keviyot, so the cycle toggle is just a different lookup.

`readings.lua` maps every parsha name and festival name to its English
book and chapter:verse range, derived from `@hebcal/leyning`.

## Credits and licence

- Hebrew calendar (`torahportion/core/calendar.lua`) — ported from
  [hebcal/hdate-js](https://github.com/hebcal/hdate-js), GPL-2.0-or-later.
- Reading schedule (`torahportion/core/sedra.lua`) — ported from
  [hebcal/hebcal-es6](https://github.com/hebcal/hebcal-es6), GPL-2.0-or-later.
- Verse ranges (`torahportion/core/readings.lua`) — derived from
  [hebcal/hebcal-leyning](https://github.com/hebcal/hebcal-leyning),
  Copyright Michael J. Radwin, BSD-2-Clause (see `LICENSE.hebcal-leyning`).

This plugin as a whole is licensed under **GPL-2.0-or-later** — see
[LICENSE](LICENSE) — so it can be used together with the KOReader ecosystem and
the GPL-licensed hebcal ports it builds on. Upstream licence texts are kept in
[`ref/`](ref/).
