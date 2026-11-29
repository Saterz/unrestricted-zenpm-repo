# v0.2.2 · 2026-08-13

## What's Changed
* Fix visual settings, transitions, and release archive layout by @Fiddelis in https://github.com/Fiddelis/linefocus.koplugin/pull/10

## New Contributors
* @Fiddelis made their first contribution in https://github.com/Fiddelis/linefocus.koplugin/pull/10

**Full Changelog**: https://github.com/Fiddelis/linefocus.koplugin/compare/v0.2.1...v0.2.2

# v0.2.1 · 2026-08-13

## Performance

- Replaced repeated `lightenRect` passes with one native `darkenRect` operation per gray band.
- Cached gray mask geometry and render plans.
- Reduced line navigation dirty regions to the old and new underline areas. Full-screen repaint is now reserved for page changes and visual gray configuration changes.
- Removed checkerboard/lined pattern loops and dashed underline drawing.

## Simpler visual controls

- Kept three treatments: continuous underline, gray other lines, and gray focus window.
- Changed the underline to one continuous `paintRect` line.
- Added explicit underline opacity, gray opacity, and clear-neighbor settings.
- Limited underline thickness to 1-4 pixels and automatic advance to 2-60 seconds.

## Compatibility and UX

- Migrated old dimming, spotlight, hatch, and checkerboard settings to the solid-gray treatments.
- Kept Portuguese/English labels, live preview, gesture navigation, tap-to-place, and automatic advance.
- Updated README and specification with Kindle-oriented testing guidance.

## Validation

- LuaJIT unit tests pass.
- All Lua files pass bytecode syntax checks.
- Release workflow generated `linefocus.koplugin.zip` successfully.

**Full Changelog**: https://github.com/Fiddelis/linefocus.koplugin/compare/v0.2.0...v0.2.1

# v0.2.0 · 2026-08-13

**Full Changelog**: https://github.com/Fiddelis/linefocus.koplugin/compare/v0.1.1...v0.2.0

# v0.1.1 · 2026-08-13

**Full Changelog**: https://github.com/Fiddelis/linefocus.koplugin/compare/v0.1.0...v0.1.1
