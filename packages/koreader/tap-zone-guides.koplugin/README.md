# Tap Zone Guides

Tap Zone Guides is a small KOReader plugin that draws unobtrusive marks in the
screen margins at the boundaries of:

- active corner gestures; and
- enabled page-turn tap zones.

It also includes a diagnostic full touch zone map that outlines every touch zone
currently registered in KOReader. Zones with identical geometry are grouped,
numbered on the page, and listed with their gesture handlers in matching order.
Badge groups are color-coded on color-capable readers when color rendering is
enabled; the map falls back to grayscale everywhere else.

The marks use KOReader's effective runtime geometry. They follow custom
page-turn zone sizes and direction, mirrored layouts, inverted reading order,
screen rotation, and corner-zone overrides in `defaults.persistent.lua`.

## Installation

1. Download or clone this repository.
2. Put the repository directory in the `plugins` directory of your KOReader
   installation, retaining the name `tap_zone_guides.koplugin`.
3. Restart KOReader.

The final path must be:

```text
koreader/plugins/tap_zone_guides.koplugin/main.lua
```

The guides are enabled by default. Open **Tap zone guides** from KOReader's
plugin menu to change their length, thickness, edge distance, or shade.
The **Corner guides** submenu lets you enable each corner independently and
choose which of its two adjacent sides display a mark. **Screen sides** applies
a global edge filter to both corner and page-turn guides. The **Page-turn tap
zones** submenu has its own side controls for filtering only page-turn guides.
**Keep guides inside book margins** is enabled by default and automatically
shortens marks so they leave a small gap before EPUB and other reflowable
document content.

You can also assign **Toggle tap zone guides** to a gesture, keyboard shortcut,
profile, or QuickMenu through KOReader's action/gesture configuration.
**Toggle full touch zone map** is available through the same action system.

## What the marks mean

Each mark sits on a screen edge and points inward:

- marks on the left or right edge identify horizontal zone boundaries;
- marks on the top or bottom edge identify vertical zone boundaries.

Duplicate boundaries are drawn only once. Page-turn marks disappear when page
turning by tap is disabled. Corner marks are shown only for corners that have
at least one configured tap, hold, double-tap, or two-finger-tap action.

![Margin guides around a book page](guides.png)

Enable **Show full touch zone map** for a temporary diagnostic view of the
complete reader input layout. Open **Full touch zone map details** to match each
numbered rectangle with its internal zone IDs. Each registered handler has its
own row and repeats the map's numbered badge and color; select one to inspect
its matching order, gesture type, geometry, and override relationships. Rows
are grouped by map badge, then by handler order within each badge; lower
handler-order numbers are checked first. Select **Info** for a full-screen
explanation of the map and its coordinate system.
Geometry values are percentages with `(0, 0)` at the top-left of the screen;
`x` increases to the right and `y` increases downward.

![Color-coded full touch zone map](full-map-color.png)

For fixed-layout documents such as PDF or CBZ, KOReader does not expose a
reliable text margin. The configured guide length is therefore used unchanged;
reduce **Guide length** if those documents place content close to the edge.

## Testing

Run the dependency-free behavior suite with:

```sh
luajit spec/smoke.lua
```

The compatibility hooks rely on specific ReaderView and ReaderFooter repaint
behavior. Check those assumptions against either a KOReader source tree or the
`lib/koreader` directory of an unpacked release:

```sh
luajit spec/koreader_contract.lua /path/to/koreader
```

When testing optional Zen UI top-status-bar compatibility, pass its plugin
directory as the second path.

## License

AGPL-2.0-or-later
