# v0.3.4 · 2026-11-14

# DayPane v0.3.4

Hardening release. No new features: 45 fixes from four code-review rounds across the local Node service, the Python renderer, the cloud build and the KOReader plugin.

Highlights:
- The English image now fails the build if any Chinese text reaches the canvas; font checks run on every render instead of CI only.
- Cached provider data falls back to the last known good value with a stale flag, and a stale value can never be re-cached as fresh.
- The HTTP API accepts GET/HEAD only, returns uniform 503 errors without leaking internal messages, and no longer sends a wildcard CORS header.
- The quota reporter refuses to push to source branches, encodes API parameters and writes its acknowledgement only after a successful upload.
- Kindle plugin: network timeouts back off, image metadata is written atomically, the new widget is shown before the old one is closed, and a failed download keeps the last good image.
- Release packaging is reproducible: the version comes from package.json, is checked against main.lua, and archives contain no absolute local paths.

Upgrade: replace the whole `KindleDash.koplugin` folder after backing up `koreader/settings/kindledash.lua`. Both `main.lua` and `sha256.lua` are required; do not copy only one file. Restart KOReader, then run Tools → DayPane → Setup / test image. See docs/UPGRADE.md for rollback.

This remains a prerelease. Automated tests cover code paths, not battery life or cross-device wake reliability.

# v0.3.3 · 2026-09-15

# Shawn Kanban v0.3.3

Fixes duplicate refresh timers, preserves cached images on filesystem failures, and limits Wi-Fi shutdown to connections owned by the dashboard. Wi-Fi management is opt-in.

Includes the v0.3.x unified plugin, corrected certificate lookup, local renderer discovery and configured Shanghai timezone. Dashboard hold-awake is enabled by default; manual sleep pauses updates until resume. Recurring RTC wake remains disabled by default.

Replace the whole KindleDash.koplugin folder after backing up settings. runtime.lua is obsolete. See the English and Chinese upgrade guides. Automated tests do not establish battery life or cross-device wake reliability; this remains a prerelease.

# v0.2.0 · 2026-09-11

Reliable updates, device diagnostics and configurable dashboards.

Download the plugin ZIP, exit KOReader, back up your existing plugin and settings, and replace the complete KindleDash.koplugin directory. All three Lua files are required. Existing Chinese settings are preserved. See docs/UPGRADE.md or docs/UPGRADE.zh-CN.md for setup and rollback.

New: verified image manifests, atomic cache replacement, failure backoff, local battery diagnostics, opt-in Wi-Fi management, night schedule, layout templates, configurable units/timezone/screen dimensions and a browser-only configuration tool.

Hardware limitation: physical Kindle tests and battery measurements are still pending. The RTC menu is a supervised one-shot experiment, disabled until explicitly confirmed; it does not enable recurring deep sleep.
