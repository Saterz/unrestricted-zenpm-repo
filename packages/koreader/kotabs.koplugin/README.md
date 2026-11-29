# kotabs

A [KOReader](https://github.com/koreader/koreader) plugin for reading guitar tabs.

## Installing the plugin

Install it by placing it in KOReader's `plugins/` directory:

```
koreader/plugins/kotabs.koplugin/
```

---

## Supported formats

| Format | Extensions | Status |
|---|---|---|
| **MusicXML** | `.musicxml`, `.xml` | **Works** |
| **Compressed MusicXML** | `.mxl` | **Works** |
| **TuxGuitar** | `.tg` | **Works** |
| **Guitar Pro 3 / 4 / 5** | `.gp3`, `.gp4`, `.gp5` | **Works** |
| Guitar Pro 6 / 7 / 8 / 9 | `.gpx`, `.gp` | **Not supported yet** - opening one says how to export |

### Notes for TuxGuitar

TuxGuitar 1.x used a format that changed several times; kotabs reads only **2.0**
(the current format). Opening an older file tells you this. Re-export it using a modern
TuxGuitar and it will open.

### Notes for MusicXML

MusicXML marks tabs as optional, and many scores have none. Kotabs reads tabs only, so
a score with no tab won't render.

## Reading controls

While a score is open, **kotabs (tablature)** in the reader menu offers:

- **Track** - pick a track to read.
- **Staff size** - how large the tab is drawn, default `1.0`, adjustable from `0.5` to `4.0`
  in steps of `0.25`. A larger staff means fewer columns, so measures might wrap onto more lines.
- **Page advance** - how far a single page turn moves through the score.
  - **Whole page** - a turn shows the next screenful, and nothing repeats. Usually what you
    want when reading straight through.
  - **One system** - a turn advances a single staff, so turning the page scrolls through
    the tab. Usually what you want when playing along.

These settings are persisted per song.

Five actions are also available to assign in **Settings → Taps and gestures**: next track,
previous track, larger staff, smaller staff, and cycle page advance.
