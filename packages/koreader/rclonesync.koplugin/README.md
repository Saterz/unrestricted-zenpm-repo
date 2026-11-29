# rclone sync for KOReader

A KOReader plugin that keeps a local folder (for example your books folder) in step with any
[rclone](https://rclone.org) remote: WebDAV, Nextcloud/ownCloud/OpenCloud, S3, Google Drive, Dropbox, SFTP
and the rest. It runs rclone in the background, so KOReader stays usable while it syncs.

- Syncs when Wi-Fi connects (at most once every 5 minutes), when KOReader starts (if online), and on demand.
- **Copy** mode (the default) downloads new and changed files and never deletes anything.
  **Mirror** mode also deletes local files that were removed from the remote.
- KOReader's `*.sdr` folders (reading progress, highlights) are excluded by default, so a sync never
  touches them.
- A dry-run preview shows what a sync would download or delete before you run it.
- It only downloads. It never writes to the remote.

## Install

1. Install the plugin. Either:
   - use **ZenPM** (search for "rclonesync"), or
   - download `rclonesync.koplugin.zip` from the [latest release](../../releases/latest) and unzip it into
     `koreader/plugins/`, so that you get `koreader/plugins/rclonesync.koplugin/`.
2. Restart KOReader.
3. Open **Tools → rclone sync → Settings → Download rclone**. This downloads the official rclone
   binary for your device (about 25 MB) from rclone.org and checks it against pinned SHA256 hashes. It
   is saved in `koreader/settings/rclonesync/rclone`, so it survives plugin updates.
   Instead, you can copy an rclone binary there by hand. An `rclone` already on the `PATH` (desktop
   Linux) works too.
4. On your computer, run `rclone config` and set up a remote. Then copy the resulting `rclone.conf` (find
   it with `rclone config file`) to `koreader/settings/rclonesync/rclone.conf`. If the file holds several
   remotes, you can delete the ones you don't need.
5. In **Tools → rclone sync → Settings**, set:
   - **Source:** the remote and path, for example `mycloud:Books`.
   - **Destination:** the local folder. By default this is your KOReader home folder.
   - **Mode:** copy or mirror.
6. Use **Check setup**, then **Preview changes**, then **Sync now**.

The rclone download supports Linux on ARMv6, ARMv7 (most Kindle and Kobo devices), ARM64, x86-64 and x86.
It needs `curl` or `wget`, `unzip` and `sha256sum`, which are all present on Kindle and Kobo.

## Settings

| Setting | Default | Notes |
|---|---|---|
| Source | none | `remote:path`. The settings dialog lists the remotes found in `rclone.conf`. |
| Destination | KOReader home folder | |
| Mode | copy | Mirror runs `rclone sync`, which deletes extra local files. It refuses to run if KOReader or its settings are inside the destination folder. |
| Sync automatically | on | Runs on Wi-Fi connect and at startup. |
| Exclude patterns | `*.sdr/**` | A list of [rclone filter](https://rclone.org/filtering/) patterns: add, edit or delete them one at a time. In both modes, excluded files are never downloaded or deleted. |
| Extra rclone flags | none | Split on spaces, for example `--transfers 2 --bwlimit 1M`. |

Everything the plugin keeps is in `koreader/settings/rclonesync/`: `settings.lua`, `rclone.conf`, the
`rclone` binary, and the logs (`last.log` for the last sync, `preview.log` for the last dry run,
`install.log` for the last rclone download). Updating or reinstalling the plugin doesn't touch this folder.

## Notes

- **Mirror mode is a mirror.** Anything you put only in the destination folder is deleted at the next
  sync. Keep sideloaded books somewhere else.
- **Passwords:** `rclone.conf` stores passwords "obscured", which is not encryption. If your service has
  them, use an app password or token that you can revoke.
- **TLS:** KOReader's own CA bundle (`koreader/data/ca-bundle.crt`) is passed to rclone. Many e-readers
  don't have an up-to-date system certificate store.
- On a device that sleeps, a sync in progress pauses during sleep and continues when the device wakes.

## Tested on

- Kindle Paperwhite 4 (firmware 5.18.1.1.1), KOReader v2026.07.1, rclone v1.76.0 linux-arm-v7, WebDAV remote.

## License

MIT, see [LICENSE](LICENSE). The plugin doesn't include rclone. It downloads it from rclone.org; rclone is
also MIT licensed.
