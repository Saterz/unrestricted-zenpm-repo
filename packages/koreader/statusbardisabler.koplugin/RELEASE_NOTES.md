# v0.1.0 · 2026-04-20

Initial release of statusbardisabler.koplugin.

Highlights:
- hide the KOReader bottom status bar when the current book path contains any configured fragment
- restore the previous status bar mode on non-matching books only when the plugin hid it
- use KOReader footer modes so manga pages go truly fullscreen instead of leaving reserved footer space
- persist plugin-owned restore state across book/plugin instance changes
- prevent duplicate path fragments and document setup/usage in the README

This release also includes smoke tests and GitHub Actions for CI and release packaging.
