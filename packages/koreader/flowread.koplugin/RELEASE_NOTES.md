# v0.1.10 · 2026-05-07

### Highlights
- **RSVP**: ORP pivot corrected on screen using a Spritz-style ORP table.
- **UX**: Start Reading menu module, overview, and theme fixes.
- **v0.1.9 groundwork** (now fully published): touch-first controls, scrub preview, Kindle-friendly start selector and settings, RSVP/gesture hardening—see git history since [v0.1.4](https://github.com/ankitchouhan1020/flowread/releases/tag/v0.1.4).

Install: copy [`flowread.koplugin`](/tree/main/flowread.koplugin) into KOReader’s plugin folder (`koreader/plugins/`).

# v0.1.4 · 2026-05-06

## What changed

**Crash fix (epub open)**

The root cause was Lua's pattern-matching engine hitting a C stack overflow when `_stripHTML` ran `.-` lazy patterns across large EPUB chapter files. This hard-crashed KOReader with no error message.

- `script` and `style` tag block removal now uses plain `string.find` instead of `.-` — safe on any file size.
- HTML comment stripping also converted to the same plain-search approach.
- The entire `_openBook` → parse → engine → screen chain is now wrapped in `pcall`. Any future error shows a tappable InfoMessage with the error text instead of crashing KOReader.

**Books folder auto-detection**

On first run (before you set a custom path), FlowRead now detects the right default:
- `/mnt/us/books` — Kindle native jailbreak
- `Device.home_dir/books` — Kobo, PocketBook, Android KOReader
- `/sdcard/books` — fallback

## Install

Download `flowread.koplugin.zip`, extract into KOReader's `plugins/` folder, and restart.

# v0.1.3 · 2026-05-06

## What changed

**Plugin structure**
- Files reorganised into `modules/ui/` (all screens) and `modules/engine/` (settings, parser, RSVP engine, text layout) — mirrors the QuickRSS layout.

**Architecture fixes**
- `main.lua` now loads only 4 infrastructure modules at startup. Everything else is required lazily with `pcall` error surfacing — silent startup failures are no longer possible.
- `LibraryScreen` and `SettingsPanel` rebuilt as `InputContainer + TitleBar` widgets, replacing the `Menu:extend` approach that was preventing the plugin from rendering when launched via a Zen UI custom button.

**Zen UI custom button now works**: add a tile, assign the **Open FlowRead** action, tap it — the library screen opens correctly.

## Install

Download `flowread.koplugin.zip`, extract into KOReader's `plugins/` folder, and restart.

# v0.1.2 · 2026-05-06

## What's Changed
- Fix plugin-local Lua module loading by using KOReader plugin-root require paths, matching plugins like QuickRSS.
- Keep the Zen UI-compatible `Open FlowRead` action and `More tools` menu placement.
- Document that Zen UI users can create a custom navbar tab using the `Open FlowRead` action.

## Why this matters
Previous builds could fail during plugin load because internal modules were required as `flowread/...`, but KOReader exposes files inside a plugin by their plugin-root paths.

## Installation
Download `flowread.koplugin.zip`, unzip it, copy `flowread.koplugin` into KOReader's `plugins` directory, and restart KOReader.

# v0.1.1 · 2026-05-06

## What's Changed
- Improve compatibility with current KOReader widget container module paths while keeping fallbacks for older builds.
- Move FlowRead into the `More tools` menu placement used by KOReader plugin examples.
- Register a general KOReader action, `Open FlowRead`, so Zen UI custom buttons/action menus can launch the plugin even when the standard tools menu is hidden.
- Document Zen UI discovery steps in the README.

## Installation
Download `flowread.koplugin.zip`, unzip it, copy `flowread.koplugin` into KOReader's `plugins` directory, and restart KOReader.
