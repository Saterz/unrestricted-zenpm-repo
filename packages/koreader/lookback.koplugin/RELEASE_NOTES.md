# v1.1.1 · 2026-09-27

## Fixed

- **"no snapshots yet" on every device** — the v1.1.0 snapshot called `bb:getFormat()`, a method the real blitbuffer does not have, so the snapshot silently never got created. Snapshots are now made with `blitbuffer:copy()` on the whole framebuffer — the exact code path KOReader's own `Screen:shot()` uses (`fb.saved_bb`, night-mode screenshots).

## Changed

- The whole screen is captured (not just the bottom area): a raw partial memcpy is not region-safe under 90/270° rotation. The overlay still shows only the configured bottom part.
- Page turns no longer snapshot while the plugin is disabled (saves CPU and RAM), and the snapshot is freed when the plugin is switched off.

**Install:** download `lookback.koplugin.zip`, unzip into KOReader's `plugins` directory, restart KOReader.

# v1.1.0 · 2026-09-27

Snapshot mode: no more crashes, no text extraction.

The overlay now shows a literal framebuffer snapshot of the bottom of the previous page (captured at the page-turn instant). Format independent, works with scanned/image pages, zero document-engine API calls.

- Fixes the crengine crash of v1.0.1 and the no-text issue of v1.0.0
- New setting: Look back height (10-50% of screen, default 20%) replaces Lines to show

# v1.0.1 · 2026-09-27

Fix: text extraction on CRE documents (EPUB, MOBI, ...)

getPageText() only exists on kopt engines (PDF/DjVu), which made the overlay fail with no text available on most e-books. The previous page text is now built from page xpointers via getTextFromXPointers(), with the kopt path kept as fallback.

# v1.0.0 · 2026-09-27

First release.

- Previous page tail overlay (last N lines, 1-30 configurable)
- Auto-show on page turn (optional), gesture action, tap-to-dismiss, auto-hide timeout
- Pauses Reading Ruler auto scroll while visible
