# v0.1.1 · 2026-10-10

**v0.1.1 — bug-fix release** (16 commits since v0.1.0)

**Cards & dashboard**
- Uniform slots: names align across any tags/meta/preview mix
- Fixed grid heights + two-row viewport cap: 6 cards fit with zero scroll, 7+ scroll at the same size (no more shrinking)
- Fixed double-gap exact-fit and scroll step double-count (phantom scroll/dead band)

**Taps & controls**
- List favorite tap works again (was shadowed by the row)
- Disabled rows/actions no longer tappable; toggle hit rect fixed
- Prompt-manager phantom kebab removed; sheet Cancel labeled correctly
- KtHTML overlay order fixed

**Dialogs**
- Chat composer + impersonate are real multiline (tall ~5-line box)
- Edit Prompt/Quick Reply: bounded input + role picker (long text exploded past the screen)
- Header close X removed (quit via kebab → Quit); every toolbar pill has an icon

**Install**: kotavern.koplugin-0.1.1.zip below → KOReader plugins folder.

# v0.1.0 · 2026-10-05

KOTavern v0.1.0: canvas chat client for KOReader (SillyTavern-compatible).
