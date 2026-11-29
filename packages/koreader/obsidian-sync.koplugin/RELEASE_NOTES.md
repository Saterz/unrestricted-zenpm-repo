# v1.0.1 · 2026-06-25

## Bug Fix

**Fixed crash on KOReader nightly builds (v2026.03-215+)**

The plugin's local modules (`settings.lua`, `triggers.lua`, etc.) had generic names that collided with a new core KOReader module also called `settings`. This caused `require("settings")` to resolve to the wrong module, crashing KOReader with:

```
attempt to call field 'migrate_legacy_if_needed' (a nil value)
attempt to call field 'event_enabled' (a nil value)
```

After 5 consecutive crashes, KOReader would abort entirely with *"Too many consecutive crashes, aborting..."*

### Changes
- Renamed all 6 plugin-local modules with an `obsidian_sync_` prefix to prevent name collisions
- Updated all 14 internal `require()` calls to use the new namespaced names

### Upgrade
Replace the plugin folder contents. If KOReader is stuck in a crash loop, also delete `crash.log` from `.adds/koreader/`.

# v0.1 · 2026-05-21

**Full Changelog**: https://github.com/right9code/obsidian-sync.koplugin/commits/v0.1
