# v1.0.0 · 2026-09-21

# Vertical Library Scroll v1.0.0

## Kindle-style vertical scrolling for KOReader's file browser/library, as a plugin.

### Features

- Swipe up for the next page, swipe down for the previous page; instead of the stock horizontal swipe/arrows.
- A vertical scrollbar on the right edge shows your position in the library; tap or drag it to jump straight to a page.
- Up/down arrow buttons above and below the scrollbar do the same thing as swiping.
- The book grid/list is narrowed to make real room for the scrollbar; no overlap with covers or filenames.
- Off by default: toggle it on from File browser → Settings → "Vertical scrolling library".

### Compatibility

- Works on plain stock KOReader.
- Also tested against [SimpleUI](https://github.com/doctorhetfield-cmd/simpleui.koplugin); every hook is installed as a wrap rather than a replacement, so it layers on top of SimpleUI (or CoverBrowser) instead of fighting them for control, regardless of plugin load order.
