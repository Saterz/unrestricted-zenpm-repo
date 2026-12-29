# 0.9.0 · 2026-12-25

## What's Changed
* Add opt-in locked-folder preview hiding by @William9923 in https://github.com/William9923/folderlock.koplugin/pull/3


**Full Changelog**: https://github.com/William9923/folderlock.koplugin/compare/0.8.0...0.9.0

# 0.8.0 · 2026-12-21

## [0.8.0] - 2026-12-21

### Added

- **Stronger password storage** — use salted PBKDF2-HMAC-SHA1 verifiers when KOReader crypto and `/dev/urandom` are available. Existing DJB2 entries migrate after successful access, and the About screen reports the active storage mode.

### Fixed

- Preserve legacy DJB2 behavior when modern crypto or secure randomness is unavailable; show a compatibility message instead of reporting a wrong password for modern records on runtimes without crypto support.

# 0.7.0 · 2026-12-20

## [0.7.0] - 2026-12-20

### Added

- **Password attempt throttling** — Three incorrect password attempts for a lock start a 30-second cooldown across folder navigation, file opening, and lock removal. The remaining wait is shown during cooldown. Cooldown state is in memory and resets when KOReader restarts.

### Fixed

- **Inherited lock verification** — Password checks now use the matched parent or explicit child lock, and deny access if its registry entry is missing.
- **E2E CI cache portability** — Cache KOReader build outputs by compiler and native CPU features to avoid SIGILL from reusing incompatible `-march=native` binaries.

# 0.6.0 · 2026-12-20

## [0.6.0] - 2026-12-20

### Added

- **Manage locked folders** from the Folder Lock menu. The list shows explicit lock paths in sorted order, has an empty state, and refreshes after password-confirmed removal.

### Fixed

- Lock removal now deletes the exact registry entry that was authenticated instead of resolving its path again, preventing a changed path or symlink from removing a different folder’s lock.

# 0.5.1 · 2026-07-05

## [0.5.1] - 2026-07-04

### Fixed

- **Updater asset matching for pre-release tags** — swapped Lua pattern matching (`:match`) for exact string comparison so tags with hyphens (`-alpha`, `-rc1`) are found correctly; previously `-` was interpreted as a Lua pattern quantifier, causing always-false matches
- **`package_release.sh` version injection path** — writes to `util/folderlock_version.lua` instead of the stale `lib/` path left from the 0.5.0 refactor
