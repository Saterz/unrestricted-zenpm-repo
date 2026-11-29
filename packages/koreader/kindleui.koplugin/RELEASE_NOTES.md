# v0.1.2 · 2026-08-28

The bottom edge of a page stops opening KOReader's settings grid, and the four
settings worth keeping from it move into the Aa sheet.

Upgrading from v0.1.1 replaces the plugin folder only. Nothing in
`<koreader-dir>/patches/` changed in this release, so there is nothing to copy
across by hand this time.

## Reading

Tapping near the bottom edge of a page used to open KOReader's own two-panel
grid of reading settings. Swiping up from the same edge opened the Kindle
reading toolbar. One edge, two different settings screens.

The tap now turns the page, which is what a Kindle does with it. Everything the
grid held is either in the Aa sheet or behind the toolbar's overflow menu.

There is a switch for it in **Settings → Appearance → "Bottom edge does not open
KOReader's settings"**, on by default. Turned off, the edge goes back to
KOReader's grid, and the change takes effect on the next tap.

## Aa sheet

Four settings that were only reachable from the grid:

- **Contrast** (Font). Kindle offers bold on or off; this is a gamma curve, so
  it thickens the strokes of the typeface you already chose rather than swapping
  in a second one. On a washed-out panel it is the more useful of the two. PDFs
  get image contrast in the same place.
- **Page mode** (Layout). Page or continuous scroll.
- **Publisher style** and **Publisher fonts** (More). Whether the book's own
  stylesheet and fonts are used. With publisher style on, a book that names its
  own family and leading quietly overrides the Typeface, Margins and Line
  spacing set on the other tabs; this is how to say no to that. Publisher fonts
  appears only when it can do something - publisher style on, and the book
  actually carrying fonts.

The rest of the grid stays behind the toolbar's overflow menu. Font hinting,
kerning, word expansion, CJK width scaling, render mode, zoom dpi and image
scaling are set once and then forgotten, and a sheet you reach for daily is the
wrong home for them.

## Fixed

- Switching from a taller Aa tab to a shorter one left a stray rule and
  fragments of a row stranded on the page. The sheet was being repainted only
  where it now is, never where it had been.
- The Aa sheet is one height on all four tabs again. Adding Page mode had pushed
  Layout past the band, so that tab alone grew the sheet.

Merged from upstream bookshelf **v4.3.5**, same as v0.1.0 and v0.1.1.

Licence: AGPL-3.0, inherited from bookshelf and unchanged.

# v0.1.1 · 2026-08-28

A Lock Screen control in the control centre, and three gestures that stop
pretending to be optional.

Upgrading from v0.1.0 replaces the plugin folder only. Nothing in
`<koreader-dir>/patches/` changed in this release, so there is nothing to copy
across by hand this time.

## Control centre

A fifth disc, between **Dark Mode** and **Sync**, that puts the device to sleep
and so brings up the lock screen this fork draws. It is an action, not a state,
so it stays hollow like Sync; it greys out on a device that cannot sleep.

It dispatches `RequestSuspend`, the same event the stock "Sleep" gesture action
uses, rather than a private route.

## Settings

Swipe down for the control centre, swipe up for Go to, and tap the top edge for
the reading toolbar used to be three switches. Turning one off did not return
you to stock KOReader - it returned you to a Kindle with part of its surface
dead, because everything those gestures reach is only reachable that way. A
setting whose off state is a broken device is not a choice, so the three
gestures are now simply part of what this fork is, and the switches are gone.

"Show control centre now" went with them: the swipe already does it.

## Fixed

- The Lock Screen disc slept the device and woke it again in the same tap.
  Kindle suspend is a toggle of the power button, and the event was being
  delivered twice.

## Not in this release

The companion xtreader plugin had a matching fix this cycle: moving a book back
to a folder it came from left a placeholder behind until the next sync. That
lives in its own repository and updates separately.

Merged from upstream bookshelf **v4.3.5**, same as v0.1.0.

Licence: AGPL-3.0, inherited from bookshelf and unchanged.

# v0.1.0 · 2026-08-27

First release of kindleui: a fork of [bookshelf.koplugin](https://github.com/AndyHazz/bookshelf.koplugin) by [AndyHazz](https://github.com/AndyHazz), with a Kindle-shaped chrome layer on top.

Merged from upstream **v4.3.5**. Everything bookshelf does - the home screen, shelves, collections, OPDS, covers - is unchanged and comes from there.

Version numbering restarts at 0.x because the chrome layer is new and still moving. It is not a comment on bookshelf's maturity.

## What this fork adds

- **Control centre** - swipe down from the top edge for light, warmth and the radio.
- **Reading toolbar** - tap the top edge for font, contents and search.
- **Page browser and footer** - swipe up from the bottom edge.
- **Lock screen** - time, date, Vietnamese lunar date and a quote over the screensaver wallpaper.
- **Settings page** - the plugin's own settings, grouped by what you are trying to do rather than by which module owns the option, with a search box in the header. KOReader's own menu can be hidden from the top edge once you no longer need it.
- **Placeholders** - books on a connected account but not yet on the device appear on the shelf in a dashed frame with a download arrow, so the home screen shows the whole library rather than only what has been downloaded.

Layout proportions are taken from the Kindle firmware's own `xwininfo` window rects, not estimated.

## Install

Copy `kindleui.koplugin/` into your plugins folder:

| Device  | Plugins folder |
|---------|----------------|
| Kindle  | `/mnt/us/koreader/plugins/` |
| Kobo    | `/mnt/onboard/.adds/koreader/plugins/` |
| Android | `<koreader-dir>/plugins/` |

Then:

1. **Remove `bookshelf.koplugin`** if you have it. This fork contains it, and running both means two plugins claiming the same home screen. Your bookshelf settings live outside the plugin folder and survive the swap.
2. **Enable CoverBrowser** - Settings, More plugins, CoverBrowser. It supplies the covers and metadata the home screen draws.
3. Copy `kindleui.koplugin/patches/2-kindleui-quiet-sync.lua` to `<koreader-dir>/patches/`.
4. **Restart KOReader.** Plugins load only at startup.
5. From the **file manager's** menu, not from an open book, set **Start with, bookshelf**.

Note on updating: the in-app updater replaces the plugin folder only. It does not touch `<koreader-dir>/patches/`, so if a future release changes a patch file you will need to copy it across again by hand.

Licence: AGPL-3.0, inherited from bookshelf and unchanged.
