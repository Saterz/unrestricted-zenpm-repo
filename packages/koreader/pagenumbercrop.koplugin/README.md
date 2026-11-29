[![Download pagenumbercrop.koplugin.zip](https://img.shields.io/badge/Download-pagenumbercrop.koplugin.zip-blue?style=for-the-badge&logo=github&logoColor=white&labelColor=1f2328)](https://github.com/Craftwork2720/pagenumbercrop.koplugin/releases/latest/download/pagenumbercrop.koplugin.zip)

# pagenumbercrop.koplugin

A KOReader plugin that removes page numbers from the bottom of manga pages.

<br>

<picture>
<img src="screenshots/pagenumbercrop_menu_1.1.0.png" width="500">
</picture>


<picture>
<img src="screenshots/rotation.png" width="500">
</picture>

## What it does

- Automatically detects and removes the page number from each page.
- **No crop on blank pages** (on by default): pages that are almost entirely white (e.g.
  a chapter divider or a title page with only a small logo) are shown with no crop
  at all, instead of being zoomed into that small element.
- **Rotate wide pages** (off by default): manga double-page spreads
  are sometimes stored as one big horizontal image. When such a page (wider than
  tall) is shown, the whole view is rotated 90° so the spread fills the screen, and
  it rotates back as soon as a normal (portrait) page is shown again.

The two *crop* features only work when **Page Crop** is set to **auto**.
*Rotate wide pages* works independently of cropping.

## Installation

Copy the `pagenumbercrop.koplugin` folder to the `plugins/` directory and restart KOReader.

## Usage

Open a CBZ/PDF/DjVu → crop settings → **Page Crop: auto** → turn **Page Number Crop** on
(default: off).
Optional: **No crop on blank pages** to keep almost-blank pages uncropped.

**Changing the defaults:** in the settings dialog, **hold (long-press) an option's name**
to change its default value for all books. For example, long-press **Page Number Crop**
and pick **off** to make it disabled by default; do the same on **Rotate wide pages** to
change its default direction (left/right/off).

For horizontal double spreads: settings → **Rotation** tab → **Rotate wide pages**: pick
`off` (default), `left 90°`, or `right 90°` to enable it. Works in page view (not
continuous).

For updates: menu → **Page Number Crop: check for updates** (or automatically, weekly).

## Gestures & profiles

The plugin's features can also be bound to a gesture or
combined into a profile. Once a fixed-layout (CBZ/PDF/DjVu) book is open, these
actions are available under **Fixed layout documents**:

| Action | Effect |
| --- | --- |
| **Crop page number on this page** | Crop on the current page |
| **Page Number Crop: on / off / toggle** | Switches the *Page Number Crop* option |
| **No crop on blank pages: on / off / toggle** | Switches the *No crop on blank pages* option |
| **Rotate wide pages: right 90° / left 90° / off / toggle** | Sets the *Rotate wide pages* option |

The *Crop page number on this page* and the crop toggles still require **Page Crop** to
be set to **auto**. The *Rotate wide pages* actions do not need Page Crop and switch the
view orientation instead. All actions only apply to fixed-layout books and are hidden
for reflowable ones (epub, fb2, txt…).

## Compatibility

Tested on KOReader nightly.

*Rotate wide pages* turns the whole view (KOReader has no per-page rotation), only in
**page view** — in continuous view it is ignored so page shapes don't keep fighting each
other.

#### My  [User Patches](https://github.com/Craftwork2720/koreader-patches) for KOReader. ❤️
