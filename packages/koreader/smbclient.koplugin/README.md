# SMB client — a KOReader plugin

Browse SMB/CIFS network shares (Windows, Samba, NAS) from KOReader and download books to your
e-reader. **Fully self-contained: a pure-Lua SMB client — no `smbclient` binary or other
dependency to install.** Supports SMB 2.0.2 up to **3.1.1**, including signing and encryption.

## Install

1. Download this repository (Code → Download ZIP) or `git clone` it.
2. Copy the folder to your device as `koreader/plugins/smbclient.koplugin`
   (the folder name must end in `.koplugin`; the `tests/` folder is optional and can be left out).
3. Restart KOReader. Check **Tools → More tools → Plugin management** that *SMB client* is enabled.

## Use

File browser top menu → **Search** tab (magnifying glass) → **SMB client** (at the bottom of the list,
possibly on page 2) → **+ Add server**.

Fill in:

| Field | Notes |
|---|---|
| Display name | Anything you like |
| Host / IP | e.g. `192.168.1.10` or `nas.local` |
| Share name | The share, e.g. `books` |
| Start folder | Optional, e.g. `Ebooks\Sci-Fi` (use `\` between folders) |
| Username / Password | Leave the username empty for guest access |
| Domain / workgroup | Optional |
| Download folder | Optional; default is KOReader's home folder |

Tap a server to browse, tap a folder to open it, tap a file to download it (you are then offered to
open it). Long-press a server to edit or delete it.

The server list is stored in `koreader/settings/smbclient.lua`; a custom `port` (default 445) can
only be set there, e.g. `port = 4450` inside a server entry.

## Supported

- SMB **2.0.2, 2.1, 3.0, 3.0.2, 3.1.1** over TCP; the highest dialect both sides support is used.
- **NTLMv2** login (SPNEGO-wrapped), or guest when the username is empty.
- **Message signing**: HMAC-SHA256 (SMB 2.x), AES-128-CMAC (SMB 3.x). Used whenever the server requires it
  (always on for SMB 3.x sessions, like Windows clients).
- **Encryption** (when the server or share requires it): AES-128-GCM (3.1.1) and AES-128-CCM (3.x).
  AES comes from KOReader's bundled libcrypto through FFI; CCM is assembled from CTR + CBC-MAC so it also
  works with LibreSSL (which lacks CCM). If libcrypto cannot be loaded, the plugin falls back to SMB 2.x only.
- Unicode file names; files are written to `*.part` first and renamed when complete.

## Not supported

- SMB1-only servers, Kerberos / domain single sign-on, DFS, multichannel, compression.
- Server signatures on replies are not verified (requests are signed/encrypted correctly).
- Uploading / deleting / renaming files — this is a download-only browser.
- No progress display while downloading (the UI is busy until the file finishes).

## Security notes

- Passwords are stored **in plain text** in `koreader/settings/smbclient.lua`.
- The password is never put on a command line (there is no external process at all).
- Use a dedicated read-only account for your e-reader shares.

## How it works

| File | Role |
|---|---|
| `main.lua` | KOReader UI: server list, add/edit/delete, folder browser, download |
| `smb2client.lua` | SMB2/3 protocol client: negotiate, NTLMv2/SPNEGO session setup, tree connect, directory listing, reads, signing, encryption |
| `smb3crypto.lua` | AES-CMAC, AES-CCM, AES-GCM and the SP800-108 key derivation (libcrypto via FFI) |

## Status

Developed against KOReader v2026.07 on a Kindle (KindleBasic3). The protocol client is tested against
Samba 4.12 (details below); **the on-device UI has had limited testing** — an early version crashed when
tapping "+ Add server" because KOReader's `Menu` overwrites an item's `idx` field (fixed). Please open an
issue with `koreader/crash.log` if something misbehaves. Not yet tested against Windows servers or NAS
firmware other than Samba.

## Tests

```
# crypto vectors: NTLMv2 key (MS-NLMP), MD4, AES-CMAC (RFC 4493), CCM/GCM (vs. Python `cryptography`)
cd /path/to/koreader && ./luajit plugins/smbclient.koplugin/tests/selftest.lua

# end-to-end against a throwaway Samba container in 7 modes (2.1, 3.0, 3.0.2, 3.1.1,
# mandatory signing, required encryption with GCM and CCM) — needs docker, luajit, LuaSocket
tests/integration/samba_matrix.sh <share_dir containing Books/big.bin> <koreader_dir>
```

The client has also been tested against impacket's SMB2 server. All modes above download a 300 KB file
byte-for-byte identically.

## License

[AGPL-3.0](LICENSE), the same as KOReader.
