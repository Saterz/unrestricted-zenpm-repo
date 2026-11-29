# v1 · 2026-08-28

# Advanced Panel Zoom Plugin v1

First public release of **Advanced Panel Zoom Plugin**, a KOReader plugin for automatic panel-by-panel reading of comics, manga, and western Bandes dessinées.

This fork is based on the original dynamic panel zoom work by **JorgeTheFox**, with a strong focus on Kobo Clara Colour usage and western BD/comic layouts.

## Highlights

- Automatic panel detection directly from the rendered page
- No external JSON or preprocessing required
- Full-screen panel-by-panel navigation
- Left-to-right and right-to-left reading support
- Configurable next-panel tap zone
- Hold-to-zoom/free zoom mode
- Improved handling of western BD layouts and irregular comic panels
- Kobo Clara Colour tuning with Kobo G2 colour profile
- Advanced e-ink ghosting/remanence cleanup during panel transitions
- KOReader defaults applied automatically when active:
  - landscape rotation
  - page crop none
  - page fit full
  - view mode page
  - contrast 2
  - dithering on
- Clean KOReader menu integration
- Optional debug logs written to KOReader `crash.log`

## Tested On

- Kobo Clara Colour
- KOReader with Kobo G2 colour profile

Other KOReader devices may work, but this release is primarily tuned for Kobo Clara Colour.

## Installation

Copy the folder:

```text
dynamic_panelzoom.koplugin
```

to:

```text
.adds/koreader/plugins/
```

Then restart KOReader.

The installed folder should contain:

```text
_meta.lua
main.lua
panel_detect.lua
panel_viewer.lua
README.md
```

## Basic Usage

1. Open a comic, manga, BD, CBZ, PDF, or other page-based document.
2. Long-press a panel on the page to start panel selection.
3. Tap the forward side to move to the next panel.
4. Tap the back side to move to the previous panel.
5. Long-press while viewing a selected panel to enter free zoom, if enabled.

## Credits

Forked from the original dynamic panel zoom work by **JorgeTheFox**.

Thanks to JorgeTheFox for the original plugin foundation and idea.

Licensed under the MIT License.

# v2.1.0 · 2026-08-28

# Advanced Panel Zoom Plugin v2.1.0

Second public release of **Advanced Panel Zoom Plugin**, a KOReader plugin for automatic panel-by-panel reading of comics, manga, and western Bandes dessinees.

This release reworks the panel detector, adds a reliable four-view reading mode for pages that cannot be segmented confidently, and hardens next-panel preloading.

## Basic 4 Panels Mode

- New menu toggle that bypasses dynamic segmentation and shows every page as one trimmed overview followed by 4 screen-filling detail views.
- New bottom-left icon inside the panel viewer to switch the mode on or off without leaving the page.
- The setting is off by default and is kept across restarts.

## Automatic four-view fallback

- Splash pages, single giant images and layouts the detector cannot trust now fall back to the overview plus 4 detail views instead of showing a bad segmentation.
- Detail views are cropped to the detected artwork bounds on all 4 sides and matched to the screen aspect, so outer white margins are removed horizontally and vertically.
- Portrait pages sweep top to bottom, wide pages sweep in the configured reading direction.

## Panel detection

- New page-coloured gutter tier: gutters carrying a stray pixel, a balloon tail or scan noise are now recognised instead of being missed.
- Halo credit for eroded gutters: the same page rendered at different scales now yields the same panel layout, which removes a class of device-only mis-detections.
- The cut axis is now chosen by evidence quality rather than gutter thickness. This was the root cause of panels split in half and of boxes bleeding into the row above.
- Caption handling reworked: clipped caption tops are recovered, and recovery stops at the panel's own boundary, so a box can no longer swallow the row above.
- New merge repairs for gutterless stacks, artwork seam splits, aligned vertical fragments, shattered top splashes and shared headers.
- Contained and duplicate panels are removed, so a panel can no longer be shown twice or skipped.
- Layout confidence validation: invalid geometry, heavy panel overlap and oversized single panels are rejected and routed to the fallback.
- Structural rescue passes recover pages that the strict segmentation under-cuts.

## Reading and navigation

- Deterministic left-to-right and right-to-left ordering by row bands and column grouping.
- Centre tap now closes the panel viewer.

## Performance and stability

- Next-panel preloading is now guarded by a full context key covering document, page, mode, direction, layout, panel index and active viewer, so a preloaded image can never be shown on the wrong page. Preloads are cancellable and are dropped on page or mode change.
- Analysis bitmap stride is now computed from the tight row width. The previous allocation-based guess sheared the page on some sizes and produced merged columns and shattered dark pages.
- Detector regression suite: 87 of 87 passing, 1 skipped. Median page analysis 43 ms, 90th percentile 113 ms.

## Documentation

- README updated for the four-view behaviour, the new menu tree, detection and performance notes, and compatibility notes.

## Tested On

- Kobo Clara Colour
- KOReader with Kobo G2 colour profile

Other KOReader devices may work, but tuning and refresh behaviour were built around the Kobo Clara Colour.

## Installation

Copy the folder:

```text
dynamic_panelzoom.koplugin
```

to:

```text
.adds/koreader/plugins/
```

Then restart KOReader.

The installed folder should contain:

```text
_meta.lua
main.lua
panel_detect.lua
panel_viewer.lua
README.md
```

## Credits

Forked from the original dynamic panel zoom work by **JorgeTheFox**.

Thanks to JorgeTheFox for the original plugin foundation and idea.

Licensed under the MIT License.
