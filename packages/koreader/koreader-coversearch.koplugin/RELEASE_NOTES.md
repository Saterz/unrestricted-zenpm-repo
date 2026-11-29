# v0.1.20 · 2026-10-09

Cover search now appears immediately below Document settings in KOReader’s page-icon tab, making it
easier to find alongside document options. Automatic release version selection also skips version
tags that already exist, including tags left behind when a draft is deleted.

The README now clarifies where to find the plugin, how ISBN searches work, and which KOReader
version has been tested (v2026.07.1); other versions are unverified. Checks were expanded to cover
the new menu placement, unchanged hamburger-menu pagination, and version-tag collisions.



[Build log](https://github.com/extricator/koreader-coversearch/actions/runs/37993693869) · [Source commit](https://github.com/extricator/koreader-coversearch/commit/3a07014e6b2609db201c65565eb5c81b95871bf0)


**Full Changelog**: https://github.com/extricator/koreader-coversearch/compare/v0.1.19...v0.1.20

# v0.1.18 · 2026-10-09

The search form now lets you review and edit an ISBN before searching, while keeping ISBN search
optional. ISBN detection now also works with customized book metadata.

 - Enable Use ISBN to search with the prefilled number or enter a different ISBN-10 or ISBN-13;
invalid values are rejected, and editing the field does not change book metadata.
 - You can search by ISBN alone, or leave ISBN search off to search by title and author. Turning the
filter off preserves your entered ISBN.
 - When multiple ISBNs are found, Choose ISBN fills the field with your selection after ISBN search
is enabled.
 - Maintenance: release preparation now drafts notes with Copilot and falls back to commit messages
if drafting fails.



[Build log](https://github.com/extricator/koreader-coversearch/actions/runs/37977783549) · [Source commit](https://github.com/extricator/koreader-coversearch/commit/2f752090a8850b6644323774f2e454e4b230205f)


**Full Changelog**: https://github.com/extricator/koreader-coversearch/compare/v0.1.17...v0.1.18

# v0.1.17 · 2026-10-09

This release simplifies release preparation into one workflow, with automatic version selection, optional custom versions, and a choice between drafting or publishing immediately. The plugin’s functionality is unchanged.

[Build log](https://github.com/extricator/koreader-coversearch/actions/runs/37964737672) · [Source commit](https://github.com/extricator/koreader-coversearch/commit/0b0541f1728101a371afbc8d5d025b89f5cd7866)

**Full Changelog**: https://github.com/extricator/koreader-coversearch/compare/v0.1.16...v0.1.17

# v0.1.16 · 2026-10-09

Install `koreader-coversearch-v0.1.16.zip` by extracting it into KOReader’s `plugins` directory.

[Build log](https://github.com/extricator/koreader-coversearch/actions/runs/37885248446) · [Source commit](https://github.com/extricator/koreader-coversearch/commit/949069decd799c9f5f14b8c2d00916557801f1ed)


**Full Changelog**: https://github.com/extricator/koreader-coversearch/commits/v0.1.16
