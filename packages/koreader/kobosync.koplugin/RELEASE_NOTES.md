# v0.5.0 · 2026-07-26

## What's Changed

## New Features

* feat: report when the device last synced, not per-book timestamps (#31) @saya6k, @claude
* feat: sync once the device comes online, and name timestamp-only changes (#30) @saya6k, @claude

## Bug Fixes

* fix: say on or off in the row, not with a tick nobody can see (#33) @saya6k, @claude
* fix: let the setting checkboxes show what they just toggled (#32) @saya6k, @claude

**Full Changelog**: https://github.com/saya6k/kobosync.koplugin/compare/v0.4.0...v0.5.0

# v0.4.0 · 2026-07-26

## What's Changed

## New Features

* feat: download a whole series at once (#25) @saya6k, @claude

## Bug Fixes

* fix: send reading state to the server during a sync (#29) @saya6k, @claude
* fix: put the covers back on series rows (#28) @saya6k, @claude
* fix: stop the module name check tripping over CI's own Lua install (#27) @saya6k, @claude
* fix: namespace every module, which was taking KOReader down (#26) @saya6k, @claude

**Full Changelog**: https://github.com/saya6k/kobosync.koplugin/compare/v0.3.0...v0.4.0

# v0.3.0 · 2026-07-26

## What's Changed

## New Features

* feat: translate the plugin's own strings (#24) @saya6k, @claude
* feat: optional unattended syncs on a timer (#23) @saya6k, @claude

**Full Changelog**: https://github.com/saya6k/kobosync.koplugin/compare/v0.2.0...v0.3.0

# v0.2.0 · 2026-07-26

## What's Changed

## New Features

* feat: keep a corner message up while a sync runs (#20) @saya6k, @claude
* feat: sync in the background instead of over the reader (#19) @saya6k, @claude
* feat: run library sync pages in a subprocess (#18) @saya6k, @claude
* feat: make the grid column count configurable (#15) @saya6k, @claude
* feat: add a cover grid view (#14) @saya6k, @claude
* feat: confirm before stopping a sync (#13) @saya6k, @claude
* feat: optional cover thumbnails in the library list (#11) @saya6k, @claude
* feat: report sync progress per page and allow stopping (#10) @saya6k, @claude
* feat: capture cover ids and the rest of the sync metadata (#9) @saya6k, @claude
* feat: add search and a downloaded-only filter to the browser (#6) @saya6k, @claude
* feat: group the server library browser by series (#5) @saya6k, @claude

## Bug Fixes

* fix: mark the sync indicator as a toast so input reaches the reader (#21) @saya6k, @claude
* fix: unstick grid paging, and drop the cover list mode (#17) @saya6k, @claude
* fix: stop shadowing gettext with a loop variable (#16) @saya6k, @claude
* fix: retry a dropped sync page and say what a failed run kept (#12) @saya6k, @claude
* fix: re-check downloaded books against the filesystem on sync (#8) @saya6k, @claude

## Maintenance

* docs: name the download setting for what it actually does (#22) @saya6k, @claude

**Full Changelog**: https://github.com/saya6k/kobosync.koplugin/compare/v0.1.2...v0.2.0

# v0.1.2 · 2026-07-26

## What's Changed

## Bug Fixes

* fix: raise API timeouts so large library syncs don't fail (#4) @saya6k, @claude

## Maintenance

* docs: document the release process (#3) @saya6k, @claude

**Full Changelog**: https://github.com/saya6k/kobosync.koplugin/compare/v0.1.1...v0.1.2
