# v1.3.4-community · 2026-03-18

### Fix highlights screensaver menu toggle

This release fixes an issue where the **Highlights Screensaver option in the menu did not correctly reflect its enabled or disabled state**.

Previously, the menu item could appear incorrectly selected or behave inconsistently when toggling the highlights screensaver. This happened because the plugin’s hybrid configuration reader (`config.read`) did not properly detect some **KOReader settings keys defined at the top level**, such as `screensaver_type`.

The configuration reader has now been updated to correctly recognize both:

* **Nested KOReader settings keys**
* **Top-level KOReader settings keys**

As a result:

* The **Highlights Screensaver menu option now correctly shows its selected state**
* Enabling or disabling the screensaver from the menu behaves as expected
* The plugin remains fully compatible with KOReader’s native settings system

No user action is required. Existing settings will continue to work normally.

# v1.3.3-community · 2026-01-03

### **Release v1.3.3-community – “External Quotes & Deduplication Fix”**

#### **Release Highlights:**

**External quotes import improvement:**

* Fixed duplication issue when importing quotes from text files.
* Each imported quote now has a unique `hash_value` (SHA-1 of content + author) to prevent duplicates, even across multiple files.
* External quotes no longer use the `note` property for hashing—`note` is now reserved exclusively for user notes on book highlights.

**Enhanced sleep screen behavior:**

* SHA-1 hash no longer displays visually on the screensaver—quotes and highlights now show cleanly without extraneous identifiers.
* Maintains correct orientation and formatting from previous release.

**Under-the-hood improvements:**

* Internal refactoring of `Clipping` data structure to store `hash_value` separately.
* Defensive checks added to ensure hash uniqueness and stability when importing large collections.
* Continued improvement of plugin stability for both book highlights and external quote imports.

**Credits:**

* SHA-1 implementation via [[pure_lua_SHA](https://github.com/Egor-Skriptunoff/pure_lua_SHA/blob/master/sha2.lua)](https://github.com/Egor-Skriptunoff/pure_lua_SHA/blob/master/sha2.lua) by Egor Skriptunoff – used to generate quote hashes and prevent duplicates.

# v1.3.2-community · 2026-01-02

### **Release v1.3.2 – “Orientation & Config Stability”**

**Release Highlights:**

* **Refactored settings storage:**
  All plugin keys and configuration now store in the plugin’s own Lua settings. No more overwriting KOReader defaults—keeps your reader settings intact.

* **Orientation fixes:**
  Sleep screen now properly respects the selected orientation:

  * **System:** follows the current book’s orientation.
  * **Portrait:** always shows upright portrait.
  * **Landscape:** always shows standard landscape.
  * Restores original orientation when exiting sleep mode.

**Minor improvements:**

* Improved stability when switching between sleep mode and active reading.
* Defensive checks added to prevent infinite refresh loops if orientations mismatch.

# v1.3.1-community · 2026-01-01

## 📦 Release v1.3.1 — Sleep Screen Layout Improvements

### ✨ What’s New

* **Added support for Banner and Box container modes** for the sleep screen message
  → Choose how your highlights or quotes are displayed when the device sleeps.

### 🛠 Improvements & Fixes

* **Fixed layout configuration desync** between Banner and Box modes
  → Layout-related settings (margin, padding, width, etc.) now behave consistently across both container types.
* **Improved menu UX with dynamic labels**
  → Menu items now reflect the *currently selected option* instead of using static text, making settings clearer at a glance.
* **Minor bug fixes and stability improvements** related to sleep screen configuration menus.

# 1.3.0-community · 2025-12-30

# Highlights Screensaver – Release 1.3.0

## ✅ New Features

* **KOReader Default Screensaver Message Support**

  * The plugin now reads and displays the default KOReader screensaver message if enabled.
  * The message is shown in a bordered, padded TextBoxWidget.
  * Font size is dynamic, smaller than highlight and note text, for better visual hierarchy.
  * Display is optional and controlled via `screensaver_show_message` setting.

## 🛠 Improvements

* Refactored screensaver widget code for **better readability and maintainability**.
* Added dynamic configuration support for screensaver message font and layout.
* Screensaver message will **not appear if `screensaver_show_message` is false**, improving user control.

## 🐛 Bug Fixes

* Fixed potential UI layout issues when highlights and notes content are very long.
* Ensured proper alignment and spacing for highlights, notes, and optional messages.

## 📌 Notes

* This is a **backward-compatible, minor version update**.
* Existing highlights functionality remains unchanged.
* Recommended for all users who want to display KOReader’s default screensaver message alongside highlights.

## ⚡ Installation

* Download the latest release archive from [[Releases](https://github.com/k-nacion/highlights-screensaver/releases)](https://github.com/k-nacion/highlights-screensaver/releases).
* Copy `highlightsscreensaver.koplugin` into `koreader/plugins/` on your device.
* Restart KOReader.
