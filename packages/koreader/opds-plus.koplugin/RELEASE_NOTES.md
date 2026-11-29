# v1.2.0-headers · 2026-08-05

Fork of [greywolf1499/opds_plus.koplugin](https://github.com/greywolf1499/opds_plus.koplugin) **v1.2.0**, adding per-catalog custom HTTP headers.

Identical to upstream v1.2.0 apart from this feature. The plugin reports its version as `1.2.0-headers` so an installed copy is identifiable on-device.

## Why

An OPDS server behind a reverse proxy or zero-trust gateway is unreachable if the client can't send the gateway's authentication headers. The motivating case is **Cloudflare Access** service tokens:

```
CF-Access-Client-Id: <uuid>.access
CF-Access-Client-Secret: <secret>
```

Without them Cloudflare serves its identity-provider login page instead of the feed, so the catalog looks broken even though the OPDS server behind it is healthy.

## Usage

**Add/Edit Catalog** now has a fifth field, **Custom headers (optional)**. Enter one header per line:

```
CF-Access-Client-Id: abc123.access
CF-Access-Client-Secret: your-secret-here
```

Enter inserts a newline in that field rather than submitting. Blank lines and lines starting with `#` are ignored. Values may contain colons, so URLs work. Malformed lines and empty values are rejected with a message rather than silently dropped.

Headers are stored per catalog, carried by catalog duplication, inherited by sub-catalogs, and included in exports only when credentials are requested. Catalogs without headers are completely unaffected.

## Scope

Headers are threaded alongside the existing username/password, so every request made on a catalog's behalf carries them:

| Path | Files |
|---|---|
| Feed fetch (GET and HEAD) | `core/feed_fetcher.lua` |
| Cover images | `services/http_client.lua`, `image_loader.lua`, `cover_loader.lua` |
| Downloads — direct, queued, sync | `core/download_manager.lua`, `core/sync_manager.lua` |
| Kavita page streaming | `services/kavita.lua` |

New `utils/header_utils.lua` handles parse / serialize / merge. Custom headers override request defaults, so a catalog can adjust `Accept-Encoding` if its gateway requires it. Logging records header *names* only — the values are credentials by definition.

## Testing

Verified end-to-end against a COPS instance behind a Cloudflare Tunnel with Access enabled: feed browsing, cover loading and downloads all work through the gateway. Plain-HTTP LAN catalogs continue to work unchanged.

`utils/header_utils.lua` has 21 unit assertions covering the two-header Cloudflare case, colons inside values, CRLF input, blank and comment lines, malformed-line and empty-value rejection, merge precedence and non-mutation, round-trip serialization, and confirmation that logging does not leak values.

> [!WARNING]
> **The Kavita page-streaming path is untested.** Headers are threaded through its three request sites (auth POST, progress GET, page GET) following the same pattern as everything else, but that code has never been executed — the testing was done against COPS, not Kavita. If you use Kavita behind a gateway, please report whether it works.

## Installation

Remove any existing `opds_plus.koplugin` directory, then extract `opds_plus.koplugin.zip` into KOReader's `plugins/` folder:

- **Kindle** — `/mnt/us/koreader/plugins/`
- **PocketBook** — `/mnt/ext1/applications/koreader/plugins/`
- **Kobo** — `.adds/koreader/plugins/`

Restart KOReader, enable **OPDS Plus** in Plugin management, restart again.

Your catalog list lives in `settings/opdsplus.lua`, outside the plugin directory, so it survives replacing the plugin.

## Note for maintainers

The dialog fields array is renumbered — `raw_names` 5→6 and `sync` 6→7. Both call sites (`buildCatalogEditDialog`, `buildSubCatalogDialog`) are updated. Anything else constructing that array positionally would need the same change.

All credit for OPDS Plus goes to [@greywolf1499](https://github.com/greywolf1499).
