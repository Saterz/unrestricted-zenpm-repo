# v0.1.3 · 2026-04-20

## Packaging
- add plugin version metadata in _meta.lua
- publish statusstats.koplugin.zip automatically for GitHub releases

## Previous fixes
- keep KOReader's status bar hidden when opening the next manga/comic file
- avoid forcing footer dditional_content mode during reader startup when the footer is explicitly off

# v0.1.2 · 2026-04-20

## Fixes
- keep KOReader's status bar hidden when opening the next manga/comic file
- avoid forcing footer dditional_content mode during reader startup when the footer is explicitly off
- add a regression smoke test covering the hidden-footer document handoff case

# v0.1.1 · 2026-04-19

Patch release for status update correctness and refresh behavior.

Highlights:
- fixes status bar values by using KOReader's live in-memory statistics state instead of relying only on persisted database totals
- fixes event-driven refreshes so page turns, resume, and screensaver exit update the displayed stats reliably
- improves timed refresh behavior by aligning updates to meaningful minute changes
- keeps Lua smoke-test coverage for footer lifecycle and refresh behavior

# v0.1.0 · 2026-04-19

First public release of statusstats.koplugin.

Highlights:
- shows current-session and today reading stats in KOReader status bars
- installable through the KOReader AppStore plugin
- improved footer lifecycle behavior when enabling, disabling, and restoring the plugin
- smarter status refresh timing with page-turn, resume, and screensaver-exit updates
- public-facing documentation cleanup and Lua smoke-test coverage
