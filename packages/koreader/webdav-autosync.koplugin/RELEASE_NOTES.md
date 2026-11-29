# v1.10.0 · 2026-07-09

## Deletion propagation (user-confirmed)

Until now, a file deleted on one side was never touched on the other — orphans just accumulated. This release makes deletions sync both ways, for book files and reading-progress sidecars alike, with nothing ever deleted without your explicit approval.

### How it works

- When a full sync (manual, startup, or resume) finds files that were deleted on one side, it shows a single batched dialog grouped by direction — "Deleted on device (N)" / "Deleted on server (M)" — with four choices:
  - **Delete all** — propagate the deletions to the other side
  - **Restore all** — copy the files back to where they vanished from
  - **Review each** — decide Delete / Restore / Later per file
  - **Later** — do nothing; you'll be asked again on the next sync
- Empty folders left behind by deletions are cleaned up on both sides. Server-side folder removal only happens after a fresh listing proves the folder is truly empty, so unsynced files in the same folder are never at risk.

### Safety rails

- **Unmounted-storage guard**: if the local library looks completely empty while the sync cache says it shouldn't be (e.g. SD card not mounted), deletion detection is suppressed for that run instead of offering to wipe the server. The same guard protects the device against a misbehaving server.
- The currently open book and its progress file are never offered for deletion.
- The quick close-of-book sync and one-way download mode never propagate deletions.
- Remote deletes are idempotent (an already-gone file counts as success), so retries are safe.

### Fixes

- Dismissing a sync dialog (tapping outside it or pressing Back) could previously stall an automatic sync chain, leaving the sync lock held and the state cache unflushed. Dismissal now safely counts as "Later" (deletions) or "Skip" (conflicts).

# v1.9.0 · 2026-05-07

Internal modular restructure plus a defensive security fix. No setting-key, state-file, menu-structure, or trigger-semantics changes — upgrades are transparent.

## What changed

### Reject path-traversal segments returned by the WebDAV server

A buggy or hostile WebDAV server could return PROPFIND `<href>` paths whose decoded form contains `..` or `.` segments, a leading `/`, or a NUL byte. Concatenating those rels with the local download folder would let the planner write outside it (e.g. `local_folder/../etc/foo`). The plugin now rejects unsafe rels at every entry point that turns server-supplied paths into local writes (`build_remote_index`, `walk_local`, and the legacy one-way `run_sync` loop). Filenames that legitimately contain dots — `.gitignore`, `version.1.txt` — are unaffected; only segments that *equal* `.` or `..` are rejected. Drops are visible in `crash.log` via `dbg`-level lines.

### Plugin source split into focused modules

`main.lua` was 1990 lines and mixed lifecycle handlers, settings dialogs, sync runners, conflict resolution, summary formatters, and trigger plumbing. The 1.9.0 source split pulls each concern into its own file:

- `settings.lua` — cooldown bounds, prefixed get/save, master+event gating, cooldown bookkeeping, state-file accessors.
- `triggers.lua` — Resume defer, Kindle unscheduled-wake classifier, online-defer poll, in-flight lock, chain orchestrator, startup scheduling.
- `runner.lua` — the unified `run_planned` runner (replaces `runTwoWaySync` / `runProgressSync` / the body of `doProgressSyncForBook`), `run_one_way` (legacy download-only), conflict dialog, summaries, library-refresh broadcast.
- `ui.lua` — every settings dialog (server, folder, file extensions, the three SpinWidget settings, cloud-storage import) plus the help text.
- `main.lua` — now ~520 lines: `WidgetContainer` subclass, lifecycle hooks, menu wiring, thin entry points that resolve config and dispatch into the runner.

End-user behavior is unchanged. The split makes the codebase easier to read and to extend.

### Stale strings about close-trigger conflict deferral, fixed

Three places in the help text and code comments still claimed the book-close trigger silently deferred conflicts to the next wake/startup. That hasn't been true since v1.8.0 — close-trigger conflicts surface immediately via the per-file dialog, the same way wake and startup do. The wording in the in-app help, the auto-trigger menu's `Sync reading progress on book close` row, and the developer comment on `onCloseDocument` are all corrected.

### Diagnostic logs

- The `PUT` log line in `webdav.lua` regained the `size=` field (a `PUT prepare url=… size=…` line precedes the do-request status line).
- `run_sync` no longer logs an empty rel as "unsafe" — empty rels are now silently skipped, mirroring the `build_remote_index` shape, so grep-ing for `unsafe rel=` only surfaces real path-traversal drops.

## Contributor / packager notes

- `make check` now also runs `make smoke` — a runtime require-chain test that loads each module under stubbed KOReader globals. This catches require cycles and module-init failures that the parse-only `make parse` step can't see (one such cycle was caught and fixed in this release before merge).
- The release zip now includes the four new modules (`settings.lua`, `triggers.lua`, `runner.lua`, `ui.lua`) alongside the existing files.

## Upgrading

Drop-in. Setting keys, state-file format (`webdav_autosync_state.lua`), menu structure, trigger semantics, cooldowns, and the silent-mode UI policy from 1.8.0 all carry over unchanged.

**Full Changelog**: https://github.com/Alpha3288/webdav-autosync.koplugin/compare/v1.8.1...v1.9.0

# v1.8.1 · 2026-05-06

Internal refactor — no user-visible behavior change.

## What changed

Three of the four sync runners (`runTwoWaySync`, `runProgressSync`, `doProgressSyncForBook`) used to inline near-identical stats initializers and download/upload action loops. They now share two module-local helpers (`init_stats_from_plan` and `run_action_loop`).

The two summary popup functions (`showProgressSummary`, `showTwoWaySummary`) were also collapsed into a single `showSummary(prefix, stats)`. Net ~50 lines removed from `main.lua`.

`runOneWaySync` was deliberately left alone — its return shape from `sync.run_sync` is different and folding it in would force branching that defeats the simplification.

If anything looks different on your device, please open an issue — the refactor is supposed to be a no-op.

## Upgrade

Drop the new `webdav-autosync.koplugin/` over the old one. No setting migration needed.

**Full Changelog**: https://github.com/Alpha3288/webdav-autosync.koplugin/compare/v1.8.0...v1.8.1

# v1.8.0 · 2026-05-06

Auto sync triggers now run silently except when something needs your attention. Conflict prompts and failure summaries still surface — everything else stays out of the way.

## What changed

### Auto triggers are silent on success
Startup, wake, and book-close no longer show the "Syncing…" indicator during the run, and no longer show a summary popup at the end. The sync still runs (and the new combined report from v1.7.10 still applies); you just don't see anything unless something needs you.

### Failures and plan errors do surface
If any per-file action fails, you get a summary popup with the failure list. If the sync can't even start (server unreachable, auth rejected, etc.), the dedicated "Sync failed: …" popup shows up. The release-mode silence does **not** swallow errors.

### Conflicts still pop the per-file dialog — even from book close
If reading-progress sync detects that a `.sdr` sidecar changed on both sides since the last sync, the per-file *Keep local / Keep remote / Skip* dialog runs. Pre-1.8.0 the close trigger silently deferred these to the next wake/startup; 1.8.0 surfaces them right after you close the book, the same way wake and startup already did.

### Manual triggers are unchanged
"Sync books now" / "Sync reading progress now" (menu items and Dispatcher actions) still show the "Syncing…" indicator AND the summary popup at the end. You explicitly asked, so you get feedback regardless of outcome.

## Behavior matrix

| Trigger | "Syncing…" indicator | Summary on success | Summary on failure | Conflict dialog |
|---|---|---|---|---|
| Manual | ✅ | ✅ | ✅ | ✅ |
| Startup | ❌ | ❌ | ✅ | ✅ |
| Wake (Resume) | ❌ | ❌ | ✅ | ✅ |
| Book close | ❌ | ❌ | ✅ | ✅ *(new in 1.8.0)* |

## Upgrade

Drop the new `webdav-autosync.koplugin/` over the old one. No setting migration needed.

**Full Changelog**: https://github.com/Alpha3288/webdav-autosync.koplugin/compare/v1.7.10...v1.8.0

# v1.7.10 · 2026-05-06

Refines the merged summary popup added in v1.7.9.

## What changed

When the wake or startup chain runs both reading-progress and book sync, the merged summary previously collapsed the counts into one line — you couldn't tell which 3 downloads came from which sync. The summary now puts each sync on its own line.

**Before** (v1.7.9):

> Sync done. 0 downloaded. 0 uploaded. 12 unchanged.

**After** (v1.7.10):

> Sync done.
>
> Reading progress sync: 0 downloaded, 0 uploaded, 6 unchanged.
> Book sync: 0 downloaded, 0 uploaded, 6 unchanged.

If either runner has per-rel failures, they're listed once at the bottom under a "Failures:" heading. Plan-level failures (the runner couldn't even contact the server) appear as a synthetic entry on the relevant sync's line and in the failures list.

Standalone runs (only one sync enabled, or any manual entry) keep their per-runner summary unchanged.

## Upgrade

Drop the new `webdav-autosync.koplugin/` over the old one. No setting migration needed.

**Full Changelog**: https://github.com/Alpha3288/webdav-autosync.koplugin/compare/v1.7.9...v1.7.10
