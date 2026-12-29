# v1.6.1 · 2026-11-22

Version 1.6.1 adds stable marketplace identity and numeric version metadata that loads without plugin-specific dependencies. Decorative bookmark behavior and artwork remain inherited from the upstream project credited in the README.

Choose the desired bookmark artwork in the plugin settings, then use KOReader's normal bookmark action. PageScribe is optional; use PageScribe 0.12.1 or later when both plugins are enabled so the floating handwriting toolbar relays the bookmark gesture.

Update the existing **dogearbooks.koplugin** installation. Back up custom artwork before replacing plugin files. The metadata update does not add or change your saved book annotations.

## Original release record

Community marketplace support for dogearbooks 1.6.1.

- Discover through KOReader App Store using the `koreader-plugin` GitHub topic, or install directly from `https://github.com/seshakiran/dogearbooks.koplugin`.
- README includes catalogue refresh, installation, restart, and Match with URL/update instructions.
- Stable folder and plugin identity avoid duplicate installations. Metadata is checked in CI before packaging.

Metadata now loads without plugin-specific modules, with stable identity and a numeric version. Artwork and runtime behavior remain inherited from Wolfazzo/KitanaCode; PageScribe 0.12.1 or newer is needed when used together. Back up custom artwork before updates.

Validation: plugin regression/syntax and package checks passed in CI. Fresh-install and previous-release/source-archive upgrade checks passed using App Store archive detection/extraction, directory resolution and version comparison from upstream commit `2a9577b414fc9da63606784c71a7f9b6098df73d` with filesystem/archive adapters. These are automated compatibility checks; this release has not been installed through the marketplace UI on physical hardware.


Documentation and usage clarification only; release assets are unchanged.

# v1.6.0 · 2026-11-20

DogEarBooks 1.6 with ready-to-install packaging and a documented PageScribe setup, confirmed on a Viwoods AiPaper Mini.

## Install

Download **dogearbooks.koplugin.zip** below. Extract and copy the included folder to `koreader/plugins/dogearbooks.koplugin/`, restart KOReader, and open a book. Find **dogearbooks** in the Typesetting menu. Tap the page’s top-right corner with a finger to add/remove a native bookmark; choosing a charm changes its appearance.

## PageScribe compatibility

Use **[PageScribe 0.12.1 or newer](https://github.com/seshakiran/pagescribe.koplugin/releases/tag/v0.12.1)**. Its floating toolbar now relays KOReader’s separately dispatched bookmark action to the reader. In PageScribe choose **Read**, close the tray with **×**, and tap the top-right corner. The small handwriting launcher can remain visible.

The fix is in PageScribe. DogEarBooks’ runtime files are unchanged from Wolfazzo’s 1.6 package; this release adds source visibility, packaging checks and integration documentation. DogEarBooks also works independently of PageScribe. Other device/build combinations still need testing.

## Attribution

Fork of [Wolfazzo’s DogEarBooks](https://github.com/Wolfazzo/dogearbooks-koreader), based on [KitanaCode’s Book Nook Charms](https://github.com/KitanaCode/booknookcharms.koplugin). MIT license and original credits retained. PageScribe remains a separate AGPL-3.0 project.
