<p align="center"><img src="bookbasket.svg" alt="BookBasket" width="74"></p>
<h1 align="center">BookBasket for KOReader</h1>

Discover, collect and organise eBooks directly on your e-reader.

BookBasket is a native KOReader plugin with a standalone Go backend. Search IRC catalogues, filter providers, manage your reading basket, download EPUBs and organise your local library — all without leaving KOReader.

No phone, SSH, Termux, compiler or separate server is required for everyday use.

## Public pre-release — v0.9.0-beta.1 · Discover

**Target:** Linux ARMv7 Kindle; experimental ARMv7 Kobo. The maintainer reported Discover working on Kindle Paperwhite 10th generation with KOReader and ZenOS, including a KOReader restart. Other physical devices, stock KOReader, Kobo, full-device reboot persistence and Storefront upgrade are not yet verified.

The plugin is independent of the original terminal BookBasket application. Original project: [BookBasket](https://github.com/ericthebanana0612/bookbasket).

## Installation

Download the [compiled Discover pre-release](https://github.com/ericthebanana0612/bookbasket-koreader/releases/tag/v0.9.0-beta.1). Use the attached `bookbasket.koplugin.zip`, not GitHub's source archives.

### Storefront

1. Back up your existing plugin, settings and reading data.
2. Search for BookBasket in Storefront; verify the owner is `ericthebanana0612`.
3. Open Versions, enable **Allow pre-release updates**, and choose `v0.9.0-beta.1`. Do not install from a branch.
4. Restart KOReader and check that About shows UI and backend `0.9.0-beta.1`.

Discover Storefront upgrade is still to be tested. If the version does not appear yet, allow the catalogue to refresh or use manual installation.

### Manual installation

1. Download and extract the attached compiled ZIP.
2. With KOReader closed, back up and copy `bookbasket.koplugin` into the KOReader plugins directory (normally `/mnt/us/koreader/plugins/` on Kindle or `/mnt/onboard/.adds/koreader/plugins/` on Kobo).
3. Restart KOReader. Enable BookBasket in Plugin management if necessary and restart again.
4. Open BookBasket from Tools and check the version.

The final path must end in `koreader/plugins/bookbasket.koplugin/main.lua`. The bundled executable is Linux ARMv7. Kobo is experimental; do not install this archive on other architectures.

### Discover books — powered by Hardcover

Browse trending books this week, this month, over three months, over one year, or all-time popularity. Book details include confirmed author roles, ratings, synopsis, optional e-ink cover and up to three public non-spoiler reviews. Book information is supplied by Hardcover; unavailable fields depend on its catalogue. This is not an official Hardcover integration.

1. Create your own API key in [Hardcover account API settings](https://hardcover.app/account/api). Select read-only catalogue and public social/review permissions (`read:catalog` and `read:social`); do not select unrestricted access or write permissions.
2. In BookBasket, open **Discover books → Connect Hardcover**, then enter the key. The first chart request checks whether the key and network connection work.
3. Choose a chart, select a title and use **View cover**, **Read synopsis**, or **Community reviews**.
4. **Copy title to search**, **Copy author to search**, or **Copy title & author to search** prefills an editable search field. Nothing is automatically searched or downloaded.

Your personal API key is not bundled or shared. This beta stores it in private temporary device storage, not encrypted persistent storage or the USB-visible BookBasket settings. It survived a KOReader restart in the maintainer's test, but may need re-entering after a full reboot. **Disconnect Hardcover** removes the temporary key and cached covers; use it before uninstalling. Revoke compromised or unwanted keys in your Hardcover account. Chart requests use Hardcover HTTPS; cover requests do not include the API key. Charts are cached in memory and covers are resized on demand for e-ink. Use only the content and services you are authorised to access.

Hardcover is optional: existing basket and library tools do not require this key.

### First connection

Open **BookBasket → Connection & diagnostics → Connection setup → Test connection**. Strict TLS is the default. Some IRC endpoints use legacy certificates that fail modern validation. If strict verification fails:

- Prefer an independently verified SHA-256 public-key fingerprint (SPKI, 64 hex characters). Open Configure certificate trust and enter it if available.
- Alternatively, select **Inspect legacy server key**. Only a TLS certificate inspection occurs; no IRC nickname, registration or search is sent. Discovery tries DNS IPv4 routes and may fall back to a historical reachable address, explicitly labelled as a routing hint rather than a trusted identity. Compare the displayed key with a trusted source if available. An observed key alone does not establish identity.
- If you accept the risk of an unauthenticated first connection, you may explicitly choose Trust and remember key, then confirm. BookBasket checks that same key again before saving it. An attacker who intercepts the first connection could present their own key. There is no automatic trust or unverified IRC application connection.
- Select Test connection. All subsequent pinned connections require the exact public key and a currently valid certificate; the observed IPv4 endpoint is a routing hint only.
- If a previously approved key changes, stop and verify the new fingerprint independently before using manual certificate trust. First-time inspection cannot replace an existing pin. Pinned mode reports that CA/hostname identity was not independently verified.

Use Search books for catalogue discovery only after connection succeeds. BookBasket includes no books, catalogue database, accounts or credentials.

### Manage books

- Sequential download queue: individual and overall progress, one retry for transient failures, skip current, cancel, failure summary and retry failed. Cancel or security errors stop the queue; ordinary failures need not stop remaining entries. Optionally remove newly saved books from My basket (off by default).
- My basket → Multi-select: select individual entries, select a page, select all pages, clear the selection, or remove selected entries. Removal asks for confirmation and does not delete downloaded files or reading history. The download-batch limit remains 30 EPUBs.
- Add a selection of results to My basket; EPUB transfers can be processed sequentially.
- In Downloaded books, open, rename, move or permanently delete a book with explicit confirmation.
- Clean filenames previews `Title - Author.epub` names, using BookBasket history or embedded EPUB metadata. Unknown names are not blindly reversed.
- Library management operates in the configured BookBasket download folder. The default on Kindle is `/mnt/us/documents/BookBasket`; on Kobo it is `/mnt/onboard/BookBasket`. Download and move destinations support a native folder chooser. Changing download folders does not move existing books. Batch cleanup may skip books with existing reading metadata, while individual moves use KOReader's metadata handling.
- Always keep backups of important books and reading data.

### Optional ZenOS shortcut

The plugin registers the **Open BookBasket** action. In Zen Settings → Interface → Navbar, add an Action tab for that action and set Label to `BookBasket`. To add the optional basket icon to the picker, copy the bundled `bookbasket.svg` to `koreader/icons/bookbasket.svg` and restart; do not overwrite another custom icon. Select it in the navbar icon picker. The plugin's main menu uses the bundled logo independently.

## Updating / removing

Close BookBasket and stop any operations before updating. Disconnect Hardcover before uninstalling or switching to an older version. With KOReader closed, back up the existing plugin folder and replace it with the new `bookbasket.koplugin` folder. Settings, basket and history are kept separately under `koreader/settings/bookbasket/`; do not replace or share that folder. Downloaded books are stored separately. To uninstall, remove the plugin folder and restart KOReader; removing the plugin does not remove books or settings. Remove an optional custom navbar shortcut separately.

## Copyright and content

BookBasket does not host books or verify the copyright status of content available through third-party services. Users are responsible for ensuring they have permission to access and download content.

## Troubleshooting and feedback

- Confirm device Wi-Fi, the correct ARMv7 package, and correct plugin folder path.
- Use Connection & diagnostics for backend and IRC checks. Network services can be unavailable or rate-limited.
- Use GitHub Issues to report bugs. Include device model, KOReader version, BookBasket version, operation, and a redacted error excerpt. Do not submit books, full history, personal settings, credentials, IP addresses, or unredacted logs.
- This is an independent community project, not affiliated with KOReader, ZenOS, Hardcover or the network operator.

## Build from source

With the Go version indicated in `go.mod`, Python 3 and Bash, run:

```sh
bash build-release.sh
```

The script runs regression tests, builds a Linux ARMv7 executable, collects third-party licence notices, and produces a ZIP and SHA-256 checksum in `dist/`. It does not publish or install anything. See [release checklist](RELEASE-CHECKLIST.md).

## Licence and credits

MIT. Includes reused code from Evan Buss's OpenBooks and the original BookBasket project; see LICENSE and the third-party notices packaged with each release. The Go standard library and compiled dependencies retain their own licences.

### Beta.4 compatibility notes

BookBasket requests connectivity through KOReader before network operations, including key inspection and approval. If Wi-Fi has gone idle, the next operation can request a connection again. It does not override KOReader's global Wi-Fi or sleep preferences or force the radio to stay on. Continuous idle Wi-Fi hold is not yet implemented.

On Kobo, beta.4 uses the device's user-storage root and standard KOReader settings directory. If beta.3 created state under its old Kindle-only path, beta.4 copies recognised JSON state once when the new settings directory is absent, leaving the old files intact. A legacy Kindle download path is replaced in memory with the Kobo default; books are not copied or moved, and history paths are retained. Back up both folders before updating. Separate test files should be used until device compatibility is verified.
