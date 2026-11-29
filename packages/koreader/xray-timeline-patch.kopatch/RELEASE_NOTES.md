# v2.0.3 · 2026-09-10

## Changes
- When the selected characters share no chapter, the empty timeline now says **"Selected characters don't share any chapters"** (translated into the plugin's 17 languages) instead of the plugin's generic empty-list text. The plugin's own search message still takes priority while a search is typed.
- Works around an upstream catalogue gap: in English the plugin's empty-list string is the untranslated key `no_items`. While this patch is loaded, every empty list in English reads "No items found" instead. Other languages are untouched.

## Compatibility
- X-Ray plugin 26.9.4-beta or newer (tested on 26.9.9); KOReader 2026.07 or newer.
- Older plugins: use [v1.0.0](https://github.com/Pixxel123/xray-timeline-patch/releases/tag/v1.0.0).

## Install
Copy `2-xray-timeline-presence-map.lua` into `koreader/patches/`, replacing the previous version, and restart KOReader.

# v2.0.2 · 2026-09-10

Legibility fix for e-ink screens.

## Changes
- While filtering, the columns shared by every selected character are now shaded two greyscale levels darker than the highlighted rows. On a 16-level e-ink display the previous shade rounded to the same grey as the row band, so the overlap was hard to pick out.

## Compatibility
- X-Ray plugin 26.9.4-beta or newer (tested on 26.9.9); KOReader 2026.07 or newer.
- Older plugins: use [v1.0.0](https://github.com/Pixxel123/xray-timeline-patch/releases/tag/v1.0.0).

## Install
Copy `2-xray-timeline-presence-map.lua` into `koreader/patches/`, replacing the previous version, and restart KOReader.

# v2.0.1 · 2026-09-10

Small visual fix, verified against X-Ray plugin **26.9.9**.

## Changes
- While filtering, the shaded columns now span exactly the character rows. Previously the shading started slightly above the first row and ran past the last one, which showed as small bumps above the selected row's band.
- The strip's bottom padding now scales with the screen like the rest of the layout.

## Compatibility
- X-Ray plugin 26.9.4-beta or newer (tested on 26.9.9); KOReader 2026.07 or newer.
- Older plugins: use [v1.0.0](https://github.com/Pixxel123/xray-timeline-patch/releases/tag/v1.0.0).

## Install
Copy `2-xray-timeline-presence-map.lua` into `koreader/patches/`, replacing the previous version, and restart KOReader.

# v2.0.0 · 2026-09-09

The presence map now lives on the X-Ray plugin's own timeline screen instead of replacing it.

**Requires X-Ray plugin 26.9.4-beta or newer** (the first version with the full-screen timeline). On an older plugin this file logs one warning and leaves the stock timeline untouched; use [v1.0.0](https://github.com/Pixxel123/xray-timeline-patch/releases/tag/v1.0.0) for plugin 26.7.27 to 26.9.2-beta.

## What's new
- The strip (one row per character, one column per chapter) sits under the stock header; the plugin's search, paging, prior-books row and event details are unchanged.
- Tap a name to list only that character's chapters; tap a second to keep the chapters they share. Tap a selected name again or **All** to clear. The plugin's search box and the filter combine.
- All characters stay visible while filtering; selected rows are highlighted and shared chapters shaded, with a join line between the selected rows.
- Four rows visible; drag or flick inside the map for more.
- The sort-direction toggle, jump-to-end chevrons and custom prior-books block from v1 are gone; the stock screen provides paging and prior books.
- If a future plugin release changes the timeline layout, the patch logs one warning and shows the plain stock list until updated.

## Install
Copy `2-xray-timeline-presence-map.lua` into `koreader/patches/` (replacing the v1 file if present) and restart KOReader. Toggle under **X-Ray → Use Presence Map in Timeline**.

# v1.0.0 · 2026-09-02

Initial release.

Adds a scrolling Plot Timeline with a character presence map to the KOReader X-Ray plugin: tap characters to filter chapters or find where two characters share a chapter, plus a sort-direction toggle, jump-to-end chevrons, and a collapsible prior-books block. Translated into the plugin's 17 languages.

**Install:** copy `2-xray-timeline-presence-map.lua` into `koreader/patches/` (next to your KOReader settings) and restart KOReader.

**Requires:** X-Ray plugin ≥ 26.7.27; KOReader ≥ 2026.07 (tested). On an incompatible plugin version the patch logs a warning and leaves the stock timeline untouched.
