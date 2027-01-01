# v2.4.0 · 2027-01-01

## v2.4.0 (2027-01-01): Show active banner settings and add card alignment
*   **Active settings.** Message style and Card color show their current selections in Banner style. The reset entries show the configured defaults, and a selected font with a duplicate filename keeps its folder label.
*   **Card alignment.** Choose Left, Center, or Right for the card over the cover. Left is the default, and Full width always spans the screen. Sleep and preview use the same selection.

# v2.3.1 · 2027-01-01

## v2.3.1 (2027-01-01): Fix banner colors, preview dismissal, and layout bounds
*   **Card color.** Light, Dark, and Follow KOReader night mode now display as selected. Default still uses KOReader's usual Night Mode inversion of the file-configured colors.
*   **Preview banner.** Tap or press a key to dismiss a preview even if real sleep uses an exit gesture. If a cover exclusion hides the message, the menu stays open and the preview explains where to check the setting.
*   **Card bounds.** Multiline blocks share their height budget. When space is tight, the card can omit the footer or highlight. If the card cannot fit, KOReader shows the stock banner.
*   **Highlight text and fonts.** Footer substitutions preserve token-like metadata and handle empty fields. Each book's first highlight draw can pick any eligible quote. Invalid font sizes use their defaults, and menu strings use KOReader's gettext.
*   **Tests and docs.** Shared the preview and sleep prerequisites and shadow calculations, covered the live reader and disabled options, and updated the setup instructions and roadmap.

# v2.3.0 · 2026-12-23

## v2.3.0 (2026-12-22): Add live banner preview and dark-card night-mode polarity
*   **New: live Preview banner action.** Added **Preview banner** under **Gear → Screen → Sleep screen → Banner style** so you can inspect style, color, and font changes over your book cover on demand without suspending the device (tap or press any key to dismiss). If a Sleep screen prerequisite (Wallpaper type, Sleep screen message, or Banner container) is off, the menu stays open and shows an `InfoMessage` naming the missing setting(s).
*   **New: Card color and KOReader Night Mode support.** Added **Card color** under **Banner style** (`Default (from the config file)`, `Light`, `Dark`, and `Follow KOReader night mode`), saved in `screensaver_banner_theme` and applied immediately on the next sleep or preview without a restart. Dark cards flip fill, primary text, footer accent gray, border polarity (preserving contrasting borders in `outlined`), and drop shadow contrast (`COLOR_GRAY_9`).

# v2.2.0 · 2026-12-22

## v2.2.0 (2026-12-22): Move Banner style into Sleep screen and polish font picker and margins
*   **Moved: Banner style now lives under Gear → Screen → Sleep screen.** In both Reader and File Manager, **Banner style** is now placed right after **Sleep screen message** (with a separator above Reader's "Do not show this book cover on sleep screen" toggle) instead of at the bottom of the top-level Settings tab. Menu injection now post-hooks `setUpdateItemTable` and looks up the live `"screensaver"` node via `MenuSorter:findById`, removing all menu-order table mutations and degrading cleanly if `"screensaver"` is disabled or absent.
*   **Improved: font picker disambiguation and defensive defaults.** Font discovery now calls `FontList:getFontList()` when available (falling back to `FontList.fontlist`), duplicate font basenames across directories now display `parent/filename` in the picker while unique fonts stay bare, and `nil` `B_SETT.max_height` / `B_SETT.shadow_gray_level` hand-edits now degrade cleanly to their built-in fallbacks instead of erroring.
*   **Improved: symmetric bottom margin and shadow-offset width budget.** The outer banner wrapper now adds a matching bottom margin span so bottom-aligned banners keep clearance above the lower bezel (`full_width` stays flush at 0 px), and horizontal width ceilings (`absolute_max` and `pill` cap padding) budget `shadow_offset` so cards with shadows never clip past the right edge even when `shadow_offset > margin`.
*   **Docs: synced menu paths and KOReader invariants.** Updated `README.md`, `spec.md`, `roadmap.md`, and `AGENTS.md` to document the **Gear → Screen → Sleep screen → Banner style** menu location and verified KOReader contracts (`DocSettings:flush()`, unfiltered `annotations`, live `Screen` dimensions, and `TextWidget` single-line / non-nil `face` rules).

# v2.1.6 · 2026-12-22

## v2.1.6 (2026-12-22): Decompose show(), cut dead style flags, and prune stale records
*   **Internal refactor: `UIManager:show` decomposed into focused helpers.** Pass-through guards (`shouldInterceptScreensaver`), sidecar resolution (`resolveSidecar`), dimensions (`resolveDimensions`), font loading (`resolveFonts`), highlight selection (`selectHighlight`), highlight widget assembly (`buildHighlightWidget`), card wrapping (`wrapInStyledCard`), and palette calculation (`resolveCardColors`) now take explicit parameters. Module-level `Sidecar` and `ui_instance` upvalues have been removed so closed reader/file-manager instances are not pinned in memory after wake.
*   **Cleanup: dead v2.1.0 style flags and unused harness stubs removed.** Dropped the always-true `style.frame` flag, the unread `style.cap_padding` flag, and the redundant load-time `shadow_enabled` capture in `STYLE_DEFS` (`style.shadow` is now a static capability boolean combined once with `B_SETT.shadow_enabled`). Removed unused `inputcontainer`/`widgetcontainer` stubs in `test/harness.lua` and added delegation assertions on `readermenu_calls` and `fm_calls` (117 checks).
*   **Docs cleanup: pruned stale internal records.** Removed `project.done` and pre-implementation `RESEARCH_STYLES.md` from the repository root (preserved in git history), collapsed the completed 2026-09-14 audit log in `roadmap.md` to a concise summary pointing to `patchnotes.md` (dropping dead `audit-final/` and retired `CLAUDE.md` pointers), and kept the on-device visual pass as an open checklist item.
