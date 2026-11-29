# Anemoi

A KOReader plugin that turns a jailbroken Kindle into a request client for
[Bindery](https://github.com/vavallee/bindery): search for a book, request it,
watch it download, and pull the finished EPUB straight onto the device.

## What it does

KOReader's top menu → search tab → **Anemoi**:

| Screen | Bindery API |
| --- | --- |
| Search and request | `GET /search/book`, `POST /author/book` (ebook, search on add) |
| Wanted | `GET /book?status=wanted`, `POST /wanted/bulk` (search now) |
| Downloading | `GET /queue` (live progress) |
| Library | `GET /book?status=imported`, `GET /book/{id}/file` (download and open) |

Lists show each book's cover, fetched through Bindery's image proxy and cached
under KOReader's `cache/anemoi-covers`. Every list has a menu button at the top
left with **Refresh**. Books you've pulled down are marked *On device* and open
directly next time.

## Setup

1. In Bindery, copy the API key from **Settings → General → Security**.
2. Install KOReader (via KPM or its scriptlet), then copy `anemoi.koplugin/` to
   `koreader/plugins/` on the Kindle, over USB or with
   `scripts/deploy-kindle.sh` (see below). Restart KOReader.
3. Open **Anemoi → Server settings** and enter the Bindery URL and API key.

### Reaching Bindery over Tailscale

Modern jailbreaks use KPM and Scriptlets; KUAL is obsolete and the older
`tailscale_kual` extension does not apply. Install Tailscale on the Kindle with
one of:

- **KPM package** ([qingshan/tailscale](https://github.com/qingshan/tailscale)):
  run `;kpm install tailscale` in the search bar, put a reusable auth key in
  `/mnt/us/tailscale/var/auth.key`, then open the app and tap Start.
- **Scriptlets** ([notmarek/kindle-tailscale](https://github.com/notmarek/kindle-tailscale)):
  official static ARM binaries in kernel TUN mode, started at boot by upstart.

Then use Bindery's tailnet IP as the server URL, e.g. `http://100.x.y.z:8787`.
Plain `http://` is fine here, since tailnet traffic is already encrypted by
WireGuard. Use the IP rather than a MagicDNS name: on Kindles where
`/etc/resolv.conf` is a symlink on the read-only rootfs, `--accept-dns` fails
with read-only filesystem errors, so run Tailscale with `--accept-dns=false`
(and don't `mntroot rw` to force it, which would break the Kindle's own DNS).

If `tailscale ping` works but HTTP to tailnet devices times out, Amazon's
firewall is dropping the replies: its `INPUT` policy is `DROP` with exceptions
only for `wlan0`/cellular. Allow replies on `tailscale0` (add it to the
Tailscale startup job so it survives reboots):

```sh
iptables -I INPUT -i tailscale0 -m state --state RELATED,ESTABLISHED -j ACCEPT
``` If your setup runs Tailscale
in userspace (proxy) mode instead of TUN, also set KOReader's HTTP proxy
(Settings → Network) to the local proxy address.

## Development

The plugin is plain Lua with no build step.

**On the desktop:** install KOReader for macOS, then point it at this repo by
adding the following to its `settings.reader.lua` (with KOReader closed):

```lua
["extra_plugin_paths"] = { "/path/to/anemoi" },
```

**On the Kindle:** with Tailscale SSH enabled on the Kindle,

```sh
KINDLE=kindle scripts/deploy-kindle.sh   # KINDLE = the Kindle's tailnet hostname
```

then restart KOReader. Logs are in `koreader/crash.log`.
