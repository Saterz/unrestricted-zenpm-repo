# Look Back for KOReader

A KOReader plugin that shows a **picture-in-picture of the previous page** — a
small overlay at the top of the screen displaying the bottom part of the page
you just left, so you never lose the thread when you turn one page too far.

While the overlay is visible it takes focus away from the reader view, which
**pauses focus-aware plugins** such as
[Reading Ruler](https://github.com/syakhisk/readingruler.koplugin)'s auto scroll
until you dismiss it.

## Features

- **Format independent** — the overlay shows a *snapshot* (framebuffer copy) of
  the bottom of the previous page, captured the instant you turn the page. No
  text extraction is involved, so it works with every document engine and any
  content, including scanned image pages.
- **Automatic mode** — optionally bring the overlay up on *every* page turn.
- **Gesture action** — bind *"Look Back: show previous page tail"* to any
  custom gesture via KOReader's gesture manager (Dispatcher action
  `lookback_show`).
- **Focus hand-off** — the overlay intercepts taps only (tap anywhere to
  dismiss; no accidental page turns), while swipes still reach the reader and
  turn the page. Focus-aware timers (Reading Ruler auto scroll) pause while
  the overlay is up and resume automatically afterwards.
- **Adjustable size** — show 10–50 % of the previous page's bottom
  (default 20 %).
- **Auto hide** — dismisses itself after a configurable timeout
  (0–60 seconds, 0 = keep open until tapped).

## Installation

### Via the App Store plugin (recommended)

1. Open KOReader → **Tools → App Store**.
2. Either search for *Look Back* in the Plugins tab, or
   ⚙ → **Install plugin from URL** → enter `ampresent/lookback.koplugin`.
3. Restart KOReader when prompted.

### Manually

1. Download `lookback.koplugin.zip` from the
   [releases page](https://github.com/ampresent/lookback.koplugin/releases)
   (or clone this repository).
2. Copy the `lookback.koplugin` folder into your KOReader `plugins/` directory.
3. Restart KOReader.

## Usage

1. Open a book, then **Tools → Look back**.
2. Enable the plugin and configure:

| Setting | Description |
|---|---|
| Enable Look back | Master switch |
| Show automatically after a page turn | Bring the overlay up on every page turn |
| Look back height | How much of the previous page's bottom to show (10–50 % of screen height) |
| Auto hide timeout (seconds) | Seconds before the overlay hides itself; 0 = manual only |
| Show now | Bring the overlay up immediately |

## How the focus pause works

The overlay is shown through KOReader's widget stack, so while it is visible
the topmost visible widget is not `ReaderUI`. Plugins that check focus — like
Reading Ruler's auto scroll, which skips its tick unless `ReaderUI` is on top —
pause for free, with no coupling between the two plugins. Dismissing the
overlay (tap or timeout) hands focus back and such timers resume on their own.

Typical rhythm with Reading Ruler's auto scroll enabled and *Show
automatically* turned on: scroll → page turn → overlay pauses the scroll →
overlay hides → scrolling resumes from where it stopped.

## Technical notes

- The snapshot is taken in the `PageUpdate` event handler, at the moment the
  framebuffer still holds the page being left (repaint of the new page happens
  only afterwards in the UIManager paint phase).
- The snapshot keeps the bottom 50 % of the screen in the framebuffer's native
  format (a few MB, freed on document close or when replaced by the next page
  turn).

## License

GPL-3.0 — see [LICENSE](LICENSE).
