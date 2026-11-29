# 1.2.0 · 2026-09-18

## What's new

### Choose where to save downloads
Before each download, the plugin now shows a folder picker so you can choose the save location. If you pick a folder other than the current default, you're asked whether to save it as the new default download location.

A new **Настройки → Питай за папка всеки път** toggle lets you turn this prompt off and go back to always downloading straight into the default folder (which is still set separately via **Настройки → Папка за сваляне**).

# 1.1.0 · 2026-06-24

## What's new

### Cover thumbnails in search results
Book covers are now shown inline in the search results list. Covers are fetched asynchronously in a background process (with an 0.8 s debounce) so the UI stays responsive, and cached to disk so subsequent visits are instant.

### Configurable results per page
A new **Настройки → Резултати на страница** submenu lets you choose how many items appear on each page of search results (5 / 10 / 15 / 20 / 25). Defaults to 10.

## Bug fixes

- **Back / Download buttons in the detail dialog didn't close it.** The `local dialog` variable was declared after the button callbacks were built, so the closures captured a global `nil` instead of the dialog. Both buttons now work correctly.

# 1.0.0 · 2026-06-24

## Overview

This is the first public release of the project.
