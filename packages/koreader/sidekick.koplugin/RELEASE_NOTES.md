# 0.4.0 · 2026-06-08

## Features

*   **Internationalization (i18n) Support:** The plugin now supports English and Portuguese, making it accessible to a wider audience.
*   **In-App Settings Menu:** A dedicated "Sidekick Settings" menu has been added to KOReader's main menu, allowing for easy configuration of Syncthing API details (URL, API Key, Folder ID) and the option to trigger immediate Syncthing scans after saving progress.
*   **Centralized Sync Storage:** Reading progress data is now stored in a dedicated `.sidekick_sync` hidden folder within your book directory. This streamlines Syncthing setup, as you only need to sync your main books folder.
*   **Automated Garbage Collection:** The plugin now intelligently sweeps and cleans up orphaned sync files belonging to books that have been deleted from your device, helping to save storage space.
*   **New In-App Actions:**
    *   **Force Save:** Manually save your current reading progress at any time.
    *   **Check Status:** Quickly view your current local revision and reading progress (page, percentage).
*   **Comprehensive README:** A detailed `README.md` has been added, providing extensive information on the plugin's features, installation, Syncthing setup, and usage.

## Bug Fixes

*   **JSON File Naming:** Resolved an issue that could lead to inconsistent or incorrect naming of JSON sync files, improving sync reliability.

## Technical Changes (Refactoring, Logic updates)

*   **Version Bump:** Updated plugin version to 0.4.0.
*   **Data Migration Logic:** Implemented internal logic to seamlessly migrate older sync data formats to the new centralized storage structure.
*   **Refactored Configuration Handling:** Improved the underlying mechanisms for loading and saving plugin settings.
*   **Enhanced Progress Module Integration:** Deeper and more robust integration with the core `progress` module for all synchronization operations.
*   **Custom i18n Module:** Introduced a lightweight, custom internationalization module to manage translations efficiently.

# 0.3.0 · 2026-02-01

## Features
- **Multi-Device Progress Tracking:** The plugin now supports syncing reading progress across multiple devices. Each device's progress is stored uniquely within the `.sidekick.json` file.
- **Revision-Based Synchronization:** A robust new revision system ensures that the most up-to-date progress is always prioritized when syncing, effectively resolving potential conflicts between devices.
- **Precise XPath Syncing:** For documents that support it (e.g., EPUBs), the plugin now saves and syncs the exact XPath position, allowing for highly accurate and precise navigation to the last reading point.
- **Enhanced User Interface Feedback:**
    - The main menu item now displays the local revision number alongside page and percentage.
    - Save and sync messages provide more detailed information, including the revision number or sync status.

## Bug Fixes
- **Improved Sync Reliability:** The new revision-based system inherently resolves previous ambiguities and potential conflicts when syncing progress across multiple devices, leading to a more reliable and consistent reading experience.

## Technical Changes (Refactoring, Logic updates)
- **Refactored Progress File Structure:** The `.sidekick.json` file now stores a dictionary of progress entries, with each key representing a unique device ID and its corresponding reading state (page, percent, xpath, revision, timestamp, device_model).
- **Unique Device Identification:** Introduced a mechanism (`Progress.get_device_id`) to generate a unique ID for each device (using serial, ID, or model) to facilitate multi-device tracking.
- **Global Progress Resolution Logic:** Implemented `Progress.get_best_candidate` to intelligently determine the "global winner" progress from all device entries, prioritizing higher revisions, then higher percentages.
- **Updated Save Mechanism:** The `save_from_cache` function has been rewritten to:
    - Read existing multi-device data.
    - Increment the global revision number for the current device's save operation.
    - Store the current device's progress, including XPath and device model, within the multi-device structure.
- **Revised Sync Logic:** The `checkSync` function now primarily uses the revision number to determine if a remote update should be applied. It also incorporates XPath for precise navigation when available, falling back to page/percentage otherwise.
- **Conflict Resolution Enhancement:** The internal conflict resolution logic (`resolve_conflicts`) has been updated to leverage the new multi-device and revision-based system for more accurate conflict handling.
- Removed older `timestamp`/`percent` based conflict prevention during save, as it's now superseded by the more robust revision system.

# 0.2.2 · 2026-01-12

**Full Changelog**: https://github.com/gustjose/sidekick.koplugin/compare/0.2.1...0.2.2

# 0.2.1 · 2026-01-12

**Full Changelog**: https://github.com/gustjose/sidekick.koplugin/compare/0.2.0...0.2.1
