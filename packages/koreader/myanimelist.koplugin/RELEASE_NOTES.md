# v1.6.0 · 2026-10-20

# MyAnimeList Manga Sync 1.6.0

An easier first setup for any KOReader user. Bookshelf, OrbitUI and SimpleUI
remain optional; no library server is required.

## What's new

- **Setup guide** in the plugin menu walks through manga-folder selection, API
  client setup, browser authorization and series linking.
- New installations start without a preset manga folder. **Browse** lets you
  choose it on your own device, and invalid paths cannot replace a saved folder.
  No new completion events are collected before a folder is selected.
- Devices without browser support get a persistent, copyable authorization link
  instead of a message that disappears after ten seconds.
- Rewritten English presentation and a detailed installation guide cover ordinary
  KOReader, Storefront/AppStore, volume naming, omnibus editions and recovery.
- Existing folder settings, account credentials, mappings, progress queues and
  automatic-sync preferences are preserved. No relinking is needed.

## Install or update

Download **myanimelist.koplugin.zip**, not the source archive, or select this
release in Storefront/AppStore under **komadorirobin/myanimelist.koplugin**.
Existing users can also use **Check for plugin update** in the plugin menu.
Restart KOReader afterwards.

New users: open **Tools > MyAnimeList Manga Sync > Setup guide**.
You need your own MAL account/API client and local manga files. The plugin tracks
volumes, not individual chapters; marking volume 5 finished means read through 5.

## Verification

The full automated suite passes under Lua 5.1 and LuaJIT, including 12 new setup,
migration, folder-selection and standalone KOReader regression tests. Runtime
ZIP contents and checksums are validated. No physical-device or live-account
authorization test was performed for this release.

# v1.5.2 · 2026-10-03

# MyAnimeList Manga Sync 1.5.2

Fixes searches failing with `invalid_token` even though the Account menu says connected.

- Manga search, rating refresh and reading-progress sync now share automatic token renewal, including one retry when MAL unexpectedly rejects an access token.
- Renewed credentials are saved even if the following request fails. Account operations are serialized across the file browser and reader to avoid competing renewals.
- The Account menu now distinguishes pending renewal from authorization that must be renewed manually. Linked series and pending progress updates are preserved.
- Corrects the version shown in the plugin's information dialog.

## Updating

In KOReader, use **Tools > MyAnimeList Manga Sync > Check for plugin update**, install the update and restart KOReader. For manual installation, extract `myanimelist.koplugin.zip` into `koreader/plugins/` and restart.

If MAL also rejects the saved refresh credentials, choose **Account > Start authorization**, then **Finish authorization**. You do not need to relink your series.

## Verification

The full automated suite passes under Lua and LuaJIT, including 29 new authentication and account-workflow regression tests. The ZIP layout and Lua syntax have also been checked. This release has not been tested on the Bigme device.

# v1.5.1 · 2026-09-07

Fix automatic MyAnimeList progress updates when a manga volume is marked finished from the reader. The plugin now uses the newly updated in-memory KOReader status instead of rereading sidecar data before it has been flushed.

# v1.5.0 · 2026-08-30

Adds support for omnibus editions with uneven volume mappings.

- Choose between a fixed volume multiplier and a custom local-to-MAL ratio.
- Supports mappings such as 2 local deluxe volumes to 5 MAL volumes and 6 Master Edition volumes to 10 MAL volumes.
- Partial ratio progress is rounded down and capped at MAL's official volume total.
- Existing omnibus links remain compatible and continue using their fixed multiplier.

# v1.4.11 · 2026-08-30

- Allow the preselected omnibus size to be saved without first changing it
- All automated tests pass
