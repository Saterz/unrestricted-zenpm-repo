# v2.1.0 · 2026-12-31

## What's New in AeraOS v2.1.0

This release separates the **frontend** and **backend** completely:
- **100% custom AeraOS frontend** (`ui/*`, `core/theme.lua`, `core/refresh.lua`) restored and wired directly to Zen UI's headless services — **zero** Zen UI frontend widgets, icons, images, locales, or UI monkeypatches remain in `paperos.koplugin/`.
- **Zen UI headless backend engine** retained from [xZenLabs/zen-os](https://github.com/xZenLabs/zen-os) (GPL-3.0):
  - **Config & Lifecycle:** `config/manager.lua` synced with `plugin.settings` (`incognito_mode`, `lockdown_mode`, `zen_lock_root`, lighting schedules), `common/battery_stats.lua`, `common/memory_policy.lua` (`releaseForReader` & home cache budget), `common/shutdown.lua`, `common/restart.lua`, and 10 headless platform guards in `modules/global/` (`kindle_*`, `kobo_bluetooth_fix`, `night_mode_schedule`, `warmth_schedule`, `brightness_schedule`, `incognito_mode`, `cloud_storage_home`).
  - **Library, Stats & Quotes:** `common/book_status.lua`, `common/db_library.lua`, `common/db_stats.lua`, `common/db_bookinfo.lua`, `common/tbr_index.lua`, `common/history_index.lua`, `common/book_walker.lua`, `common/title_sort.lua`, `common/author_sort.lua`, `common/paths.lua`, `common/cover_decode_cache.lua`, and the 593-quote corpus in `modules/quotes/`.
  - **Hardware & Plugins:** `common/wifi_state.lua`, `modules/menu/bluetooth/bluetooth.lua` + platform adapters, `modules/menu/app_launcher/plugin_scan.lua`, `modules/menu/app_launcher/menu_host.lua` (routes plugin submenus directly into AeraOS `plugin_detail`), and `modules/reader/toc_tree.lua`.
- **Preserved AeraOS v1.2.3–v1.2.5 behaviors:** 200 MB RAM cover cache freeing, responsive landscape layouts, full-screen refresh on every menu open/close/change, and synced `simulator/index.html` (`AeraOS v2.1.0` + `Backend Engine: Zen UI Core`).

## Direct Downloads
- **Ready-to-install bundle (plugin + README + LICENSE):** [AeraOS-release.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/AeraOS-release.zip)
- **Plugin folder only:** [paperos.koplugin.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/paperos.koplugin.zip)

See [README.md](https://github.com/vyasvihaanv-cyber/Paperos/blob/main/README.md) for full installation instructions.

## Verification
- `110` Lua files compiled cleanly under Lua 5.1 with `0` non-pcall missing internal requires
- All 12 integration test suites passed (`ALL LUA INTEGRATION TESTS PASSED`)
- `simulator/index.html` JS syntax verified (`JS syntax OK`)

## License & Attribution
Distributed under **GPL-3.0** (`LICENSE.md`). Headless backend modules derived from [xZenLabs/zen-os](https://github.com/xZenLabs/zen-os).

# v2.0.0 · 2026-12-01

### Downloads & Installation
- **Full Release Zip (`paperos.koplugin/` + `README.md` + `LICENSE.md`):** [AeraOS-release.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/AeraOS-release.zip)
- **Plugin Zip Only (`paperos.koplugin/`):** [paperos.koplugin.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/paperos.koplugin.zip)
- **Install Guide:** See [README.md](https://github.com/vyasvihaanv-cyber/Paperos/blob/main/README.md#installation-on-koreader) — extract `paperos.koplugin` into your device's `koreader/plugins/` folder and restart KOReader.

### What's in v2.0.0
- **Full Zen UI / ZenOS Codebase (GPL-3.0):** Ported all 639 plugin files from [`xZenLabs/zen-os`](https://github.com/xZenLabs/zen-os) into `paperos.koplugin/` with isolated `AeraOS` settings storage and updater pointing to `vyasvihaanv-cyber/Paperos`.
- **AeraOS Monochrome Paper-and-Ink Styling:**
  - Solid monochrome ink pill active tabs & crisp top border on Bottom Navbar (replaces slate-blue underline).
  - Rounded-square `10px` 1px-bordered monochrome tiles for Quick Settings and App Launcher (replaces circles).
  - Pill-shaped `ZenButton` & `ZenTabBar` controls with crisp `1px` borders.
  - Balanced monochrome pill track & knob for `ZenSlider`, and solid black ink fills for book & reading goal progress bars.
  - AeraOS Home styling: top status bar with `·` separators and bottom hairline, outlined `10px` stat cards, and framed editorial quote cards.

# v1.2.5 · 2026-12-01

### Downloads & Installation
- **Full Release Zip (`paperos.koplugin/` + `README.md`):** [AeraOS-release.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/AeraOS-release.zip)
- **Plugin Zip Only (`paperos.koplugin/`):** [paperos.koplugin.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/paperos.koplugin.zip)
- **Install Guide:** See [README.md](https://github.com/vyasvihaanv-cyber/Paperos/blob/main/README.md#installation-on-koreader) — extract `paperos.koplugin` into your device's `koreader/plugins/` folder (e.g. `/mnt/us/koreader/plugins/` on Kindle, `/mnt/onboard/.adds/koreader/plugins/` on Kobo) and restart KOReader.

### What's New in v1.2.5
- **Full-Screen Refresh on Every Menu Open, Close & Change**: Opening, closing, or switching between Home, Library, Settings, Settings subviews, Quick Controls drawer, Book Menu, Search Keyboard Modal, and Reader Overlay HUD tabs now triggers `Refresh:full("all")` (`UIManager:setDirty("all", "full")`) to eliminate e-ink ghosting across menu transitions.
- **Responsive Landscape Polish**: 2-column Home & Settings layouts, adaptive `4x2`/`5x2` Library grids, 2-pane Quick Controls drawer, and centered wide-screen HUD & keyboard framing.

# v1.2.4 · 2026-12-01

### Downloads & Installation
- **Full Release Zip (`paperos.koplugin/` + `README.md`):** [AeraOS-release.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/AeraOS-release.zip)
- **Plugin Zip Only (`paperos.koplugin/`):** [paperos.koplugin.zip](https://github.com/vyasvihaanv-cyber/Paperos/raw/main/dist/paperos.koplugin.zip)
- **Install Guide:** See [README.md](https://github.com/vyasvihaanv-cyber/Paperos/blob/main/README.md#installation-on-koreader) — extract `paperos.koplugin` into your device's `koreader/plugins/` folder (e.g. `/mnt/us/koreader/plugins/` on Kindle, `/mnt/onboard/.adds/koreader/plugins/` on Kobo) and restart KOReader.

### Highlights in v1.2.4
- **Home 2-Column Landscape Layout**: Greeting & reading goal banner across top, Hero Card + Daily Quote on the left column, and Reading Stats + 2–3 aspect-locked Book Strip covers on the right column.
- **Adaptive Library Grids**: Landscape orientation adapts `3x2` presets to `4x2` (8 items) and `3x3` to `5x2` (10 items) with centered 2:3 aspect-locked covers.
- **2-Pane Quick Controls Drawer**: Compact 3-column tiles on the left paired with Brightness, Warmth, and Presets on the right (or 4-column tiles when controls are hidden).
- **2-Column Settings Hub & Device Properties**: Category cards and hardware telemetry render in clean 2-column grids when in landscape.
- **Centered Landscape Framing**: Bottom Nav Bar, Reader Overlay HUD bars, and Search Keyboard modal are cleanly width-constrained and centered on wide landscape screens.

# v1.2.3 · 2026-12-01

Fixed Settings menu crash and optimized memory for 200MB RAM e-readers: pre-scaled thumbnail cache with C-heap BlitBuffer freeing, zero-allocation WallpaperCanvas, lazy plugin discovery, pcall error-recovery shell, and closed directory descriptors.
