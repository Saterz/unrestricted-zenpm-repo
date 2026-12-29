# v1.0.0 · 2026-12-22

Based on the BookOrbit plugin v2.6.1 ([ab055a95](https://github.com/bookorbit/bookorbit/commit/ab055a951f325628cad309c47ddcf1d30f0f7668)).

BookSatellite’s first stable release brings your BookOrbit library, collections and reading progress to KOReader. This is a modified version of BookOrbit and is not an official BookOrbit release.

### What's new

- **Import your existing setup.** Choose **Import from BookOrbit** at sign-in to copy your settings and sync state. The two plugins keep separate logins and queues.
- **Pick up where you left off.** Downloads bring over your reading position, status, rating and review. Enable two-way sync to include highlights and bookmarks.
- **Sync collections and SmartScopes.** BookSatellite downloads missing books and reuses existing copies after a series rename. When a book leaves its last synced collection, its file is removed unless another KOReader collection keeps it.
- **Choose which files to download.** Prefer plain EPUBs over read-aloud editions, or choose **Update if changed** for bulk downloads. **Skip existing** remains the default.
- **Check for updates in KOReader.** Open **Settings → About & updates** to see both versions and check GitHub for new BookSatellite releases. BookSatellite asks before installing an update.

### Install

Download [booksatellite.koplugin.zip](https://github.com/aig787/booksatellite/releases/download/v1.0.0/booksatellite.koplugin.zip), extract the folder into `koreader/plugins/` and restart KOReader. Open **Tools → BookSatellite** to sign in.

For ZenPM, add `https://aig787.github.io/booksatellite/` under **Sources → Add Source**. See the [installation guide](https://github.com/aig787/booksatellite/blob/v1.0.0/README.md#installation) for AppStore and Storefront instructions.

**Already running a BookSatellite development build labeled 2.6.1?** Replace the `booksatellite.koplugin/` folder manually once and restart KOReader. The old updater treats 1.0.0 as older. Keep your KOReader settings and any official `bookorbit.koplugin/` installation in place.
