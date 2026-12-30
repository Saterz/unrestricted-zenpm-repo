# koreader-opds-pull

A small [KOReader](https://github.com/koreader/koreader) plugin that pulls
newly-added books from an OPDS feed into a local folder — with a manual button
and optional auto-pull on startup.

Built against [Calibre-Web](https://github.com/janeczku/calibre-web) /
[Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated)'s
OPDS feed, but works with any server that exposes an `/opds/new` acquisition
feed behind HTTP Basic auth.

## Install

1. Download `opdspull.koplugin-vX.Y.Z.zip` from the
   [latest release](https://github.com/GitBluub/koreader-opds-pull/releases/latest).
2. Unzip it into KOReader's `plugins/` directory, so you end up with
   `<koreader>/plugins/opdspull.koplugin/`.
3. Restart KOReader.

Or from source:

```sh
git clone https://github.com/GitBluub/koreader-opds-pull
cp -r koreader-opds-pull/opdspull.koplugin <koreader>/plugins/
```

Typical `plugins/` locations:

| platform | path |
|----------|------|
| Kindle   | `/mnt/us/koreader/plugins/` |
| Kobo     | `/mnt/onboard/.adds/koreader/plugins/` |
| Android  | `<storage>/koreader/plugins/` |
| Desktop  | inside the app data dir's `koreader/plugins/` |

## Use

**Tools → OPDS book pull**

- **Pull new books now** — turns WiFi on, fetches `/opds/new`, downloads any
  epub not seen before into your download folder.
- **Auto-pull on startup** — on (default). Pulls silently at launch *if already
  online* (never forces WiFi at startup).
- **Server settings** — server URL, username, password, download folder.
- **Reset downloaded-books memory** — forget what's been pulled so the next
  pull re-fetches everything recent.

## How it works

- Reads the OPDS "recently added" feed at `<server>/opds/new`.
- Downloads epub acquisition links (`/opds/download/<id>/epub/`) it hasn't seen.
- Dedupes by book id in a per-device state file
  (`settings/opdspull.lua`), so each book is fetched once.
- Files are named from the OPDS `<title>`.

## Notes

- **epub only.**
- Filenames come from the feed's title; KOReader shows the book's real title
  from its metadata regardless.
- Auto-pull depends on the device being awake and online — it's opportunistic,
  not a guaranteed schedule.

## License

[MIT](LICENSE)
