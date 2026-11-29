# v0.12.2 · 2026-11-22

Community marketplace support for pagescribe 0.12.2.

- Discover through KOReader App Store using the `koreader-plugin` GitHub topic, or install directly from `https://github.com/seshakiran/pagescribe.koplugin`.
- README includes catalogue refresh, installation, restart, and Match with URL/update instructions.
- Stable folder and plugin identity avoid duplicate installations. Metadata is checked in CI before packaging.

Keeps the existing `fingerink.koplugin` folder and `fingerink` identity, preserving the PageScribe bookmark compatibility fix. Includes the AGPL license in the installable ZIP.

Validation: plugin regression/syntax and package checks passed in CI. Fresh-install and previous-release/source-archive upgrade checks passed using App Store archive detection/extraction, directory resolution and version comparison from upstream commit `2a9577b414fc9da63606784c71a7f9b6098df73d` with filesystem/archive adapters. These are automated compatibility checks; this release has not been installed through the marketplace UI on physical hardware.

# v0.12.1 · 2026-11-20

**Full Changelog**: https://github.com/seshakiran/pagescribe.koplugin/compare/v0.12.0...v0.12.1

# v0.12.0 · 2026-10-30

**Full Changelog**: https://github.com/seshakiran/pagescribe.koplugin/commits/v0.12.0
