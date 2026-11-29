# v1.2.0 · 2026-09-06

## Installation

Copy the `pagenumbercrop.koplugin` folder to the `plugins/` directory and restart KOReader.

## What's new in v1.2.0

### New
- **Rotate wide pages** — double-page manga spreads stored as one big horizontal image (a page wider than tall) now auto-rotate the whole view by 90° so the spread fills the screen, and rotate back as soon as a normal (portrait) page is shown again. The direction (`left` / `right`) is configurable in the settings → **Rotation** tab; works in page view.

### Changed
- **Page Number Crop** and **Rotate wide pages** now default to **off** — switch them on per book when you want them.
- Option defaults can be changed for good with a long-press on the option's name in the settings.

### Improved
- Smoother page turning: with cropping enabled, the analysis of the next page now runs ahead in the background, so pages no longer stall while they are detected.


**Full Changelog**: https://github.com/Craftwork2720/pagenumbercrop.koplugin/compare/v1.1.0...v1.2.0

# v1.1.0 · 2026-08-12

## Installation

Copy the `pagenumbercrop.koplugin` folder to the `plugins/` directory and restart KOReader.

## What's new in v1.1.0

### New
- **No crop on blank pages** — almost-blank pages stay uncropped (enabled by default).
- Gesture actions: on/off/toggle for both options, plus **Crop page number on this page**.

### Improved
- Faster and more accurate page-number detection.

# v1.0.0 · 2026-08-10

**Full Changelog**: https://github.com/Craftwork2720/pagenumbercrop.koplugin/commits/v1.0.0
