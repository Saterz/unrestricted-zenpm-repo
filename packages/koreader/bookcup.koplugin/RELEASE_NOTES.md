# v1.2.1 · 2026-08-30


### Changed
- Dropped verbose debug logging used while wiring taps and covers.
- Uninstall can delete plugin settings (`bookcup.lua`) when that option is checked.

### Fixed
- Bye (single-book) connectors used a short horizontal at the book’s height, which missed the next-round slot and looked like a broken step. They now elbow to the next slot’s center.
- Tapping a book or empty slot often created the match dialog and immediately dismissed it with the same tap. The picker is shown on the next UI tick, and tapping an empty slot opens the match that would fill it.
