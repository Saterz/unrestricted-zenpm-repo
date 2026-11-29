# Imprint

**Your reading leaves a trace.**

Imprint is a KOReader plugin that turns the traces left by reading — where you
lingered, what you kept coming back to, where you slowed down — into a map of
a book.

It answers the questions a progress bar cannot. *Where was that part I spent
ages on? Which bits did I keep returning to? Where did this book get harder?*

![The Memory Map, showing where reading time went](screenshots/anxious-1-activity.png)

---

## What it shows

### Memory Map

A hundred-segment map of the whole book, in three layers.

| Layer | What it shows |
|---|---|
| **Activity** | Where your reading time actually went |
| **Revisits** | The parts you came back to after moving on |
| **Friction** | Where pace, backtracking and revisiting shifted together |

It sits at the bottom of the screen with the page still visible above it, so
you can glance at it without leaving what you are reading.

Tap any segment for its detail, and jump straight there. KOReader's own back
navigation returns you to where you were.

![Region detail after tapping a segment](screenshots/anxious-4-detail.png)

### Friction zones

The stretches where your reading measurably changed, with the observations
behind each one.

![Friction zones with their supporting observations](screenshots/anxious-5-zones.png)

Friction is not a judgement. A demanding chapter that was worth the effort
scores exactly as high as a frustrating one — Imprint reports what it can see
(time, returns, backward navigation) and leaves the meaning to you. It will
tell you that you reread a chapter three times. It will never tell you that you
found it confusing.

### Status-bar mini-map

Optional, off by default: a compact version of the map in the status bar.

```
Ch. 8   ░░▒▓██▓▒░░▒▴█▒░░░░   41%   1:12
```

On the stock status bar, also enable its **External content** item. With
[Bookends](https://github.com/AndyHazz/bookends.koplugin), place it yourself
with the `%plugin_content{imprint}` token.

---

## Every book looks different

The point of the map is that reading patterns differ, and you can see it. Three
books, same layer:

| | |
|---|---|
| **A book read closely over five weeks.** Time concentrated in the middle third, with heavy revisiting — the shape of working through an argument. | ![](screenshots/anxious-2-friction.png) |
| **A book read in six days.** Near-uniform, barely a backward step — the shape of not putting something down. | ![](screenshots/murders-2-friction.png) |
| **A book read steadily, with one stretch that needed untangling.** One clear zone, and the rest even. | ![](screenshots/gothic-2-friction.png) |

---

## Requirements

**The KOReader Statistics plugin must be enabled.** Imprint reads your reading
times from Statistics rather than measuring them itself, so its numbers always
agree with what Statistics, Bookends and everything else show. Without it,
Imprint has nothing to analyse and says so.

Imprint never writes to the statistics database, and never turns Statistics on
for you.

Tested against KOReader 2026.07. Works with reflowable (EPUB) and fixed-layout
(PDF) documents.

## Installing

**From Storefront** — search for Imprint and install.

**Manually** — download the latest release and extract `imprint.koplugin/` into
your KOReader plugins directory:

| Device | Path |
|---|---|
| Kobo | `/mnt/onboard/.adds/koreader/plugins/` |
| Kindle | `/mnt/us/koreader/plugins/` |
| Android | `<koreader-dir>/plugins/` |
| Desktop | `~/.config/koreader/plugins/` |

Restart KOReader. Imprint appears under **Tools → Imprint**.

You can also bind **Imprint: memory map** to a gesture under
**Tools → Gestures**. A bottom-corner tap works well, and does not collide with
the status bar.

---

## Privacy

Everything stays on the device.

Imprint makes no network requests of any kind. It stores its own navigation
history and calculated results in `imprint.sqlite3` next to your other KOReader
settings, and nothing else. Deleting Imprint's data never touches your reading
statistics.

See **Tools → Imprint → Settings → About Imprint data**.

---

## How it works

Imprint is deliberately built on top of what KOReader already records rather
than shadowing it:

- **Reading time** comes from the Statistics plugin's `page_stat` view, which
  already rescales historical records onto the book's current page count. That
  means changing font size does not reset your map.
- **Chapters** come from the document's table of contents, read live.
- **Direction of travel** is the one thing Statistics does not record — it has
  no column for it, and it discards page transits shorter than five seconds. So
  Imprint keeps a small navigation journal of its own: a timestamp, a page, and
  which way you went. No durations, ever, so it cannot disagree with Statistics
  about how long anything took.

`docs/` in this repository records the design in full, including the KOReader
internals it depends on and why.

## Status

v0.1. The Memory Map, friction zones and the status-bar mini-map are complete.
Book DNA, ghost bookmarks and reading archetypes are planned — see
`docs/reference/` for the full product direction.

## Licence

AGPL-3.0, matching KOReader.
