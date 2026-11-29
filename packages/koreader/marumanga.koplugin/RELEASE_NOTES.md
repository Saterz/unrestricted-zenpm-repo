# v0.3.3 · 2026-11-06

# Change Log

- Fixed a manga details dialog crash on devices where the details content exceeds the available screen height.
- Long custom pages now scroll within a bounded KOReader-native area, keeping manga details and actions accessible without overflowing the dialog.
- Preserved the centered dialog layout and its top and bottom margins.

Verification: Android emulator details and chapter-list flow passed

# v0.3.2 · 2026-11-06

# Change Log

## Changes

- Added **Migrate** in Settings to export or import MaruManga settings, repositories, library and history, download queue, and indexed manga CBZ files in one archive.
- Added **Verify Download** to each manga's Library actions.
- Added chapter **Preview**, which opens a temporary CBZ in KOReader without adding it to Downloads or Library. Temporary preview files are cleared on the next preview or plugin initialization.
- Added the missing Download action icon and a distinct Preview icon. Preview progress uses the shorter `Fetching pages... (2/59)` label.
- Added manga status beside the latest chapter on Search, Popular, Latest updates, and Library cards. Status stays blank when the source does not provide it.
- Removed the chapter-language filter setting.
- Improved back navigation, chapter loading, and pagination.
- Updated Komiku parser defaults for chapter and page selectors.
- Changed the KOReader Tools entry to **MaruManga**.
- Updated installation and feature documentation.

## Notes

- Migration imports replace current MaruManga settings and add imported CBZ files to the selected storage folder.
- Source profile checks run during source installation from repositories.

# v0.3.1 · 2026-11-06

## Change Log

### Fixed
- Fixed Komiku Search, Popular, and Latest updates returning empty results for existing profiles missing listing selectors.
- Fixed a crash when opening Repositories and corrected repository source pagination.

### Improved
- Removed canceled chapters from the download queue, including stale canceled entries when reopening the plugin.
- Added confirmation before pausing all manga downloads.
- Added an option to open Downloads after adding a chapter or all chapters to the queue.
- Added “Read Manga” actions for downloaded chapters.
- Adjusted manga detail and chapter dialogs and shortened pagination labels.
- Reduced manga download-list page size to prevent dialog overflow.
- Simplified the Storage folder label.

### Verification
- Windows test suite: 48 passed, 0 failed, 5 skipped.
- Android emulator: Komiku Search, Popular, and Latest updates returned live results.

# v0.2.9 · 2026-11-05

# Change Log

## Changes

- Keep downloaded manga visible in Downloads by rebuilding manga groups and chapter rows from indexed CBZ metadata, even when completed queue entries were removed.
- Add long-press actions to pause, continue, cancel, or delete all downloads for a manga; prevent deleting an archive while a chapter download is active.
- Add confirmed single-chapter deletion. For combined manga CBZs, remove the selected chapter while preserving and verifying the other chapters, then update the library index and digest.
- Improve flat CBZ archive identification, merging, chapter lookup, and local archive integrity handling.
- Improve details and chapter dialogs on short screens, and make downloaded chapters offer open and verify actions.
- Fix Mangago Popular and Latest listing parsing, WEBTOON English/Indonesian listing and chapter parsing, and related source metadata compatibility.
- Fix in-app uninstall behavior and preserve the selected keep-data/delete-data choice, with clear next-restart feedback.
- Expand regression tests for archive rebuilding, metadata persistence, source parsing, and cleanup.

## Verification

- Native Windows test suite: 48 passed, 0 failed, 5 skipped (platform/product limitations).
- Android emulator: both in-app uninstall choices passed; Downloads archive recovery and deletion logic have regression coverage.

# v0.2.8 · 2026-11-05

# Change Log

## Fixes

- Fixed manga detail crashes caused by long descriptions and KOReader dialog pagination.
- Prevented manga covers from overlapping the detail title or description by reserving enough dialog height for the full cover.
- Split manga detail information and actions across pages to fit smaller e-ink screens.
- Preserved page title and pagination context while browsing manga details.

## Verification

- Verified Discover → Popular → MangaMost → manga details on the KOReader Android emulator, including the cover, description, metadata, and actions page.
- No matching ButtonTable nil-index, ScrollTextWidget nil-dialog, or fatal exception appeared in the emulator log during the detail check.
- Automated test suite: 48 passed, 0 failed, 5 skipped. Skips are documented platform/source limitations.
- Physical Kobo/e-ink verification remains outstanding.
