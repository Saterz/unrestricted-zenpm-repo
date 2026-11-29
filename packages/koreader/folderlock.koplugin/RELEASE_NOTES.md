# 0.5.1 · 2026-07-05

## [0.5.1] - 2026-07-04

### Fixed

- **Updater asset matching for pre-release tags** — swapped Lua pattern matching (`:match`) for exact string comparison so tags with hyphens (`-alpha`, `-rc1`) are found correctly; previously `-` was interpreted as a Lua pattern quantifier, causing always-false matches
- **`package_release.sh` version injection path** — writes to `util/folderlock_version.lua` instead of the stale `lib/` path left from the 0.5.0 refactor

# 0.5.0-alpha · 2026-07-02

### Changed

- Major simplification: core folder-lock logic consolidated from scattered `lib/` modules into `main.lua`; only `util/folderlock_hasher`, `util/folderlock_updater`, and `util/folderlock_version` remain as helpers
- Long-press menu labels simplified: unlocked folder → **Lock folder**, locked folder → **Remove Lock**
- Lock/unlock flow is now available only through the long-press context menu; the main Folder Lock menu shows About and updater/version entries

### Removed

- **Cover Cache Isolation** feature and `lib/folderlock_cache_isolation` module
- `folderlock_guard` module; folder navigation and file-open interception now live directly in `main.lua`
- Main-menu **Lock current folder** / **Unlock current folder** entries

### Fixed

- Updated unit and end-to-end tests to match the simplified architecture

# 0.3.0 · 2026-06-25

## [0.3.0] - 2026-06-25

### Added

- **Long-press folder lock/unlock** — lock or unlock a folder directly from FileManager's long-press context menu. Button adapts to folder state: "Lock folder" (unlocked), "Unlock folder" (locked), hidden (parent locked). Full password flow with confirmation and verification, auto-refresh after action.

### Changed

- Internal refactoring of dialog construction to eliminate duplication between menu and long-press flows (no user-facing impact)

# 0.2.1 · 2026-06-23

### Changed

   - **CI: use `leafo/gh-actions-lua@v13`** for unit tests — replaces manual `apt-get lua5.4`
 setup with a dedicated GitHub Action, avoiding Lua 5.1 version conflicts from transitive apt
 dependencies
   - **Vendored `tests/dkjson.lua`** — removes external LuaRocks dependency from CI; the test
 JSON library is now included in-repo (MIT, pure Lua)

   ### Fixed

   - **Unit tests in CI** — switched from system `lua` (which resolves to Lua 5.1 via apt's
 alternatives system) to `leafo/gh-actions-lua` with Lua 5.4, fixing `table.pack` and other
 5.2+ API availability in the test runner

   ### Assets

   - `folderlock.koplugin-0.2.1.zip` — plugin archive
   - `folderlock.koplugin-0.2.1.zip.sha256` — SHA-256 checksum (verified automatically during
 in-app update)

   **Full Changelog**: https://github.com/William9923/folderlock.koplugin/commits/0.2.1

**Full Changelog**: https://github.com/William9923/folderlock.koplugin/compare/0.2.0...0.2.1

**Full Changelog**: https://github.com/William9923/folderlock.koplugin/compare/0.2.0...0.2.1

# 0.2.0 · 2026-06-23

   ### Added

   - **Auto-update system** — check for and install new versions directly from inside KOReader
 via **Folder Lock → Check for updates**
     - Fetches latest release metadata from GitHub Releases API
     - Downloads release zip and verifies SHA-256 checksum before touching the live plugin
     - Safe swap with rollback: renames live plugin → `.bak`, extracts new version in its
 place, restores `.bak` on any failure
     - Startup recovery: cleans up stale `.bak` after a successful boot, restores `.bak` if
 the live plugin is missing
     - Override URL for testing with a local dummy server
   - **Runtime version source** — `folderlock_version.lua` embedded at package time so the
 updater knows what's installed
   - **Checksum sidecar in releases** — `.sha256` file published alongside each release zip

   ### Changed
   - `scripts/package_release.sh` now injects the release version into the packaged plugin and
 generates the `.sha256` checksum file

   ### Assets

   - `folderlock.koplugin-0.2.0.zip` — plugin archive
   - `folderlock.koplugin-0.2.0.zip.sha256` — SHA-256 checksum (verified automatically during
 in-app update)

   **Full Changelog**: https://github.com/William9923/folderlock.koplugin/commits/0.2.0
