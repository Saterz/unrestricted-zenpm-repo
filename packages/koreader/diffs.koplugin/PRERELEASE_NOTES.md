# v1.1.0-beta.3 · 2026-10-29


### Added

- A Diffs settings screen for configuring a GitHub API key.
- An optional **View changes** button in ZenPM's GitHub-backed package menus, opening an editable comparison prefilled with the repository and installed/latest versions.

### Changed

- Store all Diffs settings in the local `Diffs/` directory and use `github_api.key` as the API key source of truth.

### Fixed

- Prevent comparison errors and empty comparisons from crashing KOReader when the API key existence flag shadows the translation function.
- Keep the GitHub API key settings dialog usable by avoiding a local variable that shadows the translation function.
- Load KOReader's bundled LuaFileSystem module so the plugin can start without a standalone `lfs` module.

# v1.1.0-beta.2 · 2026-09-01


### Added

- A Diffs settings screen for configuring a GitHub API key.

### Changed

- Store all Diffs settings in the local `Diffs/` directory and use `github_api.key` as the API key source of truth.

# v1.1.0-beta.1 · 2026-08-31


- Add a Diffs settings screen for configuring an optional GitHub API token.
