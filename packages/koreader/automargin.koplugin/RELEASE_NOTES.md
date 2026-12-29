# v1.1.0 · 2026-12-10

**New: Fit margins to current page**

A new menu button that will let you manually fit margins relative to a specific page in a book to handle edge cases when auto-fit selects the wrong margins. It works best on a page full of regular text.

**Changed: top/bottom alignment uses KOReader's side margins**

Top/bottom alignment now follows KOReader's own side margin settings instead of AutoMargin working that out separately. This also slightly improves the performance of the plugin.

**Full changelog**: https://github.com/vishnumad/automargin.koplugin/compare/v1.0.0...v1.1.0

# v1.0.0 · 2026-11-27

- Release v1.0.0
- Dispatcher actions for Enable & Disable AutoMargin
- Add top and bottom alignment options

**Full changelog**: https://github.com/vishnumad/automargin.koplugin/compare/v0.1.2...v1.0.0

# v0.1.2 · 2026-11-21

- Release v0.1.2
- bias extra space towards bottom
- Add a per-book shift for the centered text
- Minor performance improvements
- Add support for auto-update

**Full changelog**: https://github.com/vishnumad/automargin.koplugin/compare/v0.1.1...v0.1.2

# v0.1.1 · 2026-11-07

- Release v0.1.1
- Center right after font changes with partial re-rendering
- Work with ZenOS, and center between the screen edges

**Full changelog**: https://github.com/vishnumad/automargin.koplugin/compare/v0.1.0...v0.1.1

# v0.1.0 · 2026-11-04

- Tag the release when _meta.lua already has the version
- Add AGPL-3.0 license
- Add release from version tags
- Add top and bottom edge options: ascender and descender
- Add AutoMargin: keep the text block optically centered
