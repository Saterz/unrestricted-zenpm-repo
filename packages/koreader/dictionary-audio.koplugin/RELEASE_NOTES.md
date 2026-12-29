# v0.4.2 · 2026-11-22

Version 0.4.2 adds marketplace metadata and update tracking. It includes 0.4.1's Spanish playback fix: clips are decoded from bounded temporary files on Android rather than seeking within large audio packs.

Install the plugin, then configure the separate pronunciation packs and dictionary data described in the README. Open a dictionary lookup and use its audio controls. English and Spanish switches remain independent; Spanish playback speed is configurable. PageScribe can expose an optional Audio shortcut when both plugins are loaded.

The plugin ZIP does not contain pronunciation recordings, dictionaries or model files. Preserve installed pack paths when updating. Android playback is required; do not treat successful installation on another platform as a playback test.

## Original release record

Community marketplace support for dictionary-audio 0.4.2.

- Discover through KOReader App Store using the `koreader-plugin` GitHub topic, or install directly from `https://github.com/seshakiran/dictionary-audio.koplugin`.
- README includes catalogue refresh, installation, restart, and Match with URL/update instructions.
- Stable folder and plugin identity avoid duplicate installations. Metadata is checked in CI before packaging.

Includes the Android Spanish decoder compatibility fix from 0.4.1. Audio packs and definition dictionaries are separate downloads/builds; installing the plugin alone does not provide pronunciation recordings. Android playback is required.

Validation: plugin regression/syntax and package checks passed in CI. Fresh-install and previous-release/source-archive upgrade checks passed using App Store archive detection/extraction, directory resolution and version comparison from upstream commit `2a9577b414fc9da63606784c71a7f9b6098df73d` with filesystem/archive adapters. These are automated compatibility checks; this release has not been installed through the marketplace UI on physical hardware.


Documentation and usage clarification only; release assets are unchanged.

# v0.4.0 · 2026-10-30

**Full Changelog**: https://github.com/seshakiran/dictionary-audio.koplugin/commits/v0.4.0
