# v0.1.5 · 2026-12-19

### Added
- **Dispatcher actions for "Highlight immediately"**: Registered `Quick select: toggle highlight immediately` (`quick_select_toggle_auto_highlight`) and `Quick select: set highlight immediately` (`quick_select_set_auto_highlight`, on/off) with KOReader's `Dispatcher` so they appear in Bluetooth Configurator, Gesture Manager, QuickMenu's System actions, and Profiles. Shows an on/off notification when triggered and updates an active Quick Select session live if toggled mid-selection.

# v0.1.4 · 2026-12-18

### Fixed
- **Keys no longer leak into KOReader's own reader modules while Quick Select is active**: Unhandled keys are now forwarded only to plugins (such as Bluetooth remote plugins), not to built-in reader modules. Previously keys such as `A`, `S`, `D` or `Shift+PgFwd` on keyboard devices (including Bluetooth keyboards) could change PDF zoom in the middle of a selection.

# v0.1.3 · 2026-12-18

### Added
- **Bluetooth and remote page turner support while Quick Select is active**: Page-turner buttons now turn pages during two-tap selection (preserving and restoring the tap-1 anchor) and in drag mode before a drag begins. Works with Bluetooth Configurator (Android), Kobo/Kindle Bluetooth plugins, standard Bluetooth HID remotes and companion apps (such as Bookmote and Emote, including on touch-only devices without built-in hardware keys), and direct `GotoViewRel` network remotes. Pressing a remote button bound to Quick Select or Back while active cancels selection cleanly.
- **Highlight immediately toggle (Tools → Quick select)**: Optional setting (off by default) that saves a highlight immediately when Quick Select completes (for both multi-word and single-word selections, with no popup or color/style prompt), while leaving KOReader's normal long-press text selection menu unchanged.

# v0.1.2 · 2026-12-14

### Fixed
- **Scrolling between taps in scroll mode**: In two-tap mode, vertical pans and swipes are now handed to KOReader's reader, so EPUB scroll mode and PDF continuous mode can scroll between tap 1 and tap 2. Before, pans were swallowed and only page-turn keys could move the view.
- **Swipe page turns follow every reader setting**: Two-tap swipes now go through `ReaderRolling`/`ReaderPaging:onSwipe` instead of a re-implemented direction calculation, so "disable swipe page turns" and the reader's pan/swipe bookkeeping are respected.
- **Silent failure on tap 2**: When the end word can't be merged (for example a PDF page in between has no text layer), a notice now explains it instead of nothing happening.
- **Single-word highlight action**: With "highlight action on single word" enabled, the selection is no longer flagged as a single word when the highlight action runs, matching `ReaderHighlight:onHoldRelease`.

### Changed
- README no longer claims that repeating the trigger gesture cancels: the overlay captures all touches, so cancel with the badge or Back.
- Release workflow fails if the pushed tag doesn't match the version in `_meta.lua`.

### Removed
- Unreachable `double_tap` handler (double tap is disabled while the overlay is shown; a quick double tap arrives as two taps), `Engine.computeSwipePageDelta` and the unused `Engine.flipDirectionIfMirrored`.

# v0.1.1 · 2026-12-03

### Fixed
- **E-ink selection highlight visibility on completion**: Flush the merged selection highlight and badge removal to the e-ink display (`UIManager:forceRePaint()`, `UIManager:waitForVSync()`, and `UIManager:yieldToEPDC()`) before opening the highlight dialog or completion action. Fixes Kindle e-ink controllers optimizing out the full selection highlight when the second tap and highlight popup previously ran in the same refresh cycle.
