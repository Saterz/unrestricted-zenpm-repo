# MyAnimeList Manga Sync for KOReader

**Finish a manga volume in KOReader. Keep your MyAnimeList reading progress in sync.**

Link each local series to MyAnimeList once, then mark volumes as **Finished**
using KOReader's normal reading-status controls. The plugin updates your MAL
volume count and reading status, with support for omnibus and deluxe editions.

**Works with ordinary KOReader. Bookshelf, OrbitUI, SimpleUI and a library server
are not required.** Their shelf integrations are optional extras.

[Download](https://github.com/komadorirobin/myanimelist.koplugin/releases/latest)
| [Installation and setup](INSTALL.md)
| [Report a problem](https://github.com/komadorirobin/myanimelist.koplugin/issues)

## In action with OrbitUI

<a href="docs/screenshots/orbitui-manga-integration.jpg"><img src="docs/screenshots/orbitui-manga-integration.jpg" width="560" alt="OrbitUI manga shelf showing series boxes with MyAnimeList star ratings alongside local reading-progress counts"></a>

An example of the **optional [OrbitUI integration](https://github.com/komadorirobin/orbitui.koplugin)**:
MAL community ratings appear as stars and scores on the series boxes, alongside
OrbitUI's local read-volume counts. The shelf layout, wallpaper and optional
ornaments are part of OrbitUI, not this plugin. **You can sync your reading with
ordinary KOReader without installing OrbitUI or Bookshelf.** Click the image to
view it full-size.

## What it does

- **One-time series matching:** search MAL and choose the correct manga entry.
- **Automatic volume progress:** finished local volumes update `num_volumes_read`.
- **Reading status:** switches to `reading`, or `completed` when the known final
  MAL volume is reached.
- **Omnibus support:** map one local volume to several originals, or use a ratio
  for uneven editions such as six local volumes covering ten original volumes.
- **Catch up on existing reading:** scan linked series for already-finished
  volumes without opening every book again.
- **Offline queue:** failed updates remain queued for retry. Automatic sync can
  be disabled if you prefer to send updates manually.
- **No automatic backwards progress:** local, previously synced and remote volume
  counts are combined using the highest value.
- **Optional shelf extras:** link series from a supported Bookshelf/OrbitUI folder
  menu and display cached MAL ratings on its cards.

This is a **volume tracker**, not a manga downloader, chapter tracker or two-way
reading-position sync. Finishing volume 5 means "read through volume 5", even if
you did not mark volumes 1-4 finished locally. It does not count those as gaps.
MAL changes are not copied back into KOReader's local reading status.

## Quick start

1. Install `myanimelist.koplugin.zip` from the latest release and restart KOReader.
2. Open **Tools > MyAnimeList Manga Sync > Setup guide**.
3. Choose the folder containing your manga series. New installs do not assume an
   Android path; existing installations keep their saved folder.
4. Create your own [MAL API client](https://myanimelist.net/apiconfig/create), enter
   its details under **Account**, and complete browser authorization.
5. Mark a volume **Finished** in KOReader, then choose **Link pending manga** in
   the plugin menu and select the correct MAL entry.

You can instead use **Link a series manually** before reading. The
[step-by-step guide](INSTALL.md) covers API credentials, devices without a browser,
file naming, omnibus setup, store installation and troubleshooting.

## Installing from Storefront or AppStore

Both stores discover this public repository automatically. Search for
**myanimelist.koplugin** or **MyAnimeList Manga Sync**, choose the entry owned by
**komadorirobin**, and install its latest stable release. If asked to choose a
file, use **myanimelist.koplugin.zip**, not GitHub's source archive. Restart
KOReader after installation or updating.

The repository README supplies the detailed presentation shown by the stores;
the listing is not an endorsement or compatibility certification by their authors.

## Organizing your manga

Keep each series in a separate folder below your chosen manga folder, for example:

```text
Comics/
  A Manga Series/
    A Manga Series Vol. 01.cbz
    A Manga Series Vol. 02.cbz
```

The plugin uses cached series metadata and volume numbers when available,
otherwise it falls back to the series folder name and recognizable volume numbers
in filenames, such as `Vol. 01` or `Volume 2`. Use an explicit volume label rather
than relying on filenames like `001.cbz`. It does not infer chapters or identify
a manga from its cover.

**Scan finished volumes** inspects matched series folders in small UI batches.
It does not mark books finished or scan every book's metadata across your library.

## Omnibus and deluxe editions

Under **Linked series**, select a manga and enable **This local series uses
omnibus editions**. Choose a fixed multiplier or a custom local-to-MAL ratio.

For example, 3-in-1 local volume 4 maps to MAL volume 12. A ratio of two local
volumes to five MAL volumes rounds partial progress down. Results are capped at
MAL's known official total so a final partial omnibus does not exceed it.

## Optional Bookshelf and OrbitUI integration

On versions exposing the folder integration, long-press a manga series folder
and choose **Link folder to MyAnimeList...**. An already-linked folder opens its
link settings. Explicit folder links also handle differing localized series names.

Linked cards can show a cached star rating, for example **8.72**.
**Refresh MAL ratings** updates it; opening the shelf does not make a network
request. These are community ratings, not your personal score. Support depends on
the installed shelf implementation; the main plugin menu remains available without
it. SimpleUI's supported status controls are also recognized.

## Privacy, updates and recovery

You authorize your own MAL account using its official API. Account credentials
and OAuth tokens are stored in KOReader settings, not in this plugin's directory;
protect the device and any settings backups. Nothing needs to be published to
GitHub. This is an unofficial community plugin, not a MyAnimeList product.

Use **Check for plugin update** in the plugin menu, or update through your store,
then restart KOReader. Existing settings, linked series and queued progress are
kept. Disable automatic sync before experimenting with mappings, because real MAL
updates are intentionally not reversed automatically.

Expired tokens are renewed for search, ratings and progress updates. If MAL rejects
renewal, use **Account > Start authorization**, then **Finish authorization**.
There is no need to unlink series or reinstall. A saved "connected" state is not
a live server check.

## Development and license

Run `sh tests/run.sh` and `LUA_BIN=luajit sh tests/run.sh`. Build the installable
ZIP with `python3 scripts/package.py`. Automated tests include ordinary KOReader
status hooks with Bookshelf and Cover browser absent; they do not replace testing
on a physical e-reader.

Uses the official [MyAnimeList API v2](https://myanimelist.net/apiconfig/references/api/v2).
See [LICENSE](LICENSE) for the license.
