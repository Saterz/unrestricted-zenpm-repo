# v0.12.2 · 2026-11-22

Version 0.12.2 improves marketplace discovery and version tracking. It includes 0.12.1's gesture-dispatch fix, keeping native bookmark actions reachable while the floating handwriting toolbar is visible.

- Use the floating pen launcher to open the drawing controls. The normal mode is **Pen writes · Finger selects**, so finger selection remains available for native highlights and dictionary lookup.
- Pen and Marker have separate saved colors and widths. Notes can be exported through the notebook/export tools described in the README.
- Dictionary Audio is optional and installed separately; its shortcut appears only when that plugin is loaded.
- When combined with DogEarBooks, use PageScribe 0.12.1 or later.

The runtime folder and plugin identity remain **fingerink.koplugin / fingerink**. Update that existing folder rather than installing another handwriting copy. Preserve settings, book sidecars and exported notes. This is the continuation of handwriting development from the older FingerInk fork.

## Original release record

Community marketplace support for pagescribe 0.12.2.

- Discover through KOReader App Store using the `koreader-plugin` GitHub topic, or install directly from `https://github.com/seshakiran/pagescribe.koplugin`.
- README includes catalogue refresh, installation, restart, and Match with URL/update instructions.
- Stable folder and plugin identity avoid duplicate installations. Metadata is checked in CI before packaging.

Keeps the existing `fingerink.koplugin` folder and `fingerink` identity, preserving the PageScribe bookmark compatibility fix. Includes the AGPL license in the installable ZIP.

Validation: plugin regression/syntax and package checks passed in CI. Fresh-install and previous-release/source-archive upgrade checks passed using App Store archive detection/extraction, directory resolution and version comparison from upstream commit `2a9577b414fc9da63606784c71a7f9b6098df73d` with filesystem/archive adapters. These are automated compatibility checks; this release has not been installed through the marketplace UI on physical hardware.


Documentation and usage clarification only; release assets are unchanged.

# v0.12.1 · 2026-11-20

**Full Changelog**: https://github.com/seshakiran/pagescribe.koplugin/compare/v0.12.0...v0.12.1

# v0.12.0 · 2026-10-30

**Full Changelog**: https://github.com/seshakiran/pagescribe.koplugin/commits/v0.12.0
