# v0.2.0 · 2026-12-16

Command palette for KOReader: search and run every menu command from one input box.

**New in v0.2.0**
- Frecency ranking: frequently used commands float to the top (zoxide-style decay); real usage outranks static promotion
- Variant filtering: the palette lists ~970 actual commands, not the hundreds of radio-button/choice variants behind them (dropped from a 1,700-item menu harvest)
- Faster matching: single-pass DP scorer, survivor cache, and a 26 ms full-harvest filter; cold open ~155 ms, reopen ~130 ms
- Static priorities for core reading commands (TOC, bookmarks, go-to, search...)
- Enlarged close button tap target (~8.5 mm) for e-ink fingers
- Hide-keyboard button, match highlighting, pcall-guarded callbacks
- 30 unit tests (LuaUnit); luacheck/selene/stylua clean
- Slim release zip (~21 KB) with vendored MIT-licensed fzy (attribution included)

**Install**: unzip the archive and copy `cmdpalette.koplugin` to `applications/koreader/plugins/` on your device (Kindle: `koreader/plugins/`, Kobo: `.adds/koreader/plugins/`), then restart KOReader. Open with the **Tools** menu → **Command palette**, and assign a gesture in **Tap & gestures** for quick access.
