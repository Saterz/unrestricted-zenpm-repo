# KODrop (prototype)

Receive files through Apple's AirDrop in KOReader using the Kindle's built-in
Wi-Fi. **Native Mac Finder and iPhone Files AirDrop transfers to the physical
Kindle have been verified**, including the packaged controller saving EPUBs in
`/mnt/us/Books`. Reception works with the Kindle disconnected from its router.

This is an experimental prototype for one exact Kindle build. It needs no
additional radio, relay computer, router connection, or USB cable during use.
USB was used only for development control. An existing jailbreak and KOReader
installation are required.

## Verified support

| Device and software | Native Mac AirDrop → Kindle | iPhone → Kindle | Status |
| --- | --- | --- | --- |
| Kindle Paperwhite 12th generation / Paperwhite 6 (Bellatrix), firmware **5.18.1**, kernel **5.15.41-lab126**, KOReader v2026.03 | Confirmed, including packaged controller and default Books folder | Confirmed from Files; 9,810,807-byte EPUB | Exact tested build only; iPhone model/version not recorded |
| Other firmware on this model | Untested | Untested | Unsupported until a matching build is ported and verified |
| Other Kindle, Kobo, PocketBook, or other e-readers | Untested | Untested | Unsupported until ported |

On 28 October 2026, native Mac AirDrop delivered the small test EPUB through the
packaged controller, a complete 2,880,260-byte Shakespeare EPUB, and three EPUBs
shared together totaling 22,036,492 bytes. Every received file matched its source
SHA-256. The Shakespeare transfer began more than 87 seconds into a timed session.
These are successful tests on one device, not a general reliability guarantee.
Some starts have needed a retry after channel preparation timed out; restoration
completed before retrying.

An iPhone Files share also completed a 9,810,807-byte EPUB transfer, with the
iPhone showing Sent, the Kindle reporting one completed file, and the received
EPUB passing its ZIP integrity check. This confirms the tested phone path;
other iPhone models and software versions are untested.

The default now keeps receiving until its window is closed. An actual session
stayed active for more than six minutes, accepted a transfer after the old
five-minute limit, and restored its settings after Stop. Native Finder also
delivered a file during continuous reception. Closing the receive window and
deliberately stopping the service both triggered successful cleanup. The
separate UI heartbeat-loss fault path has offline coverage only. Detailed evidence is in
[the backend notes](docs/BACKEND.md).

## Install

Use the **packaged prototype archive**, which includes the matching native
payloads and the `kodrop.koplugin` directory name KOReader expects. To create
that archive from a clone, follow the [development guide](docs/DEVELOPMENT.md).
GitHub's automatic source archives contain the development tree; their outer
directory must not be copied unchanged into KOReader's `plugins` folder.

1. Extract the `kodrop.koplugin` folder into KOReader's `plugins` folder,
   normally `/mnt/us/koreader/plugins/`.
2. Restart KOReader and open **Network → KODrop (prototype)**. Enable the plugin
   in KOReader's plugin manager if it is disabled.
3. Open **Support report** to check the device, kernel, and installed payloads.
   Unsupported builds are refused before a receive session starts.

Everything needed by this prototype stays inside the plugin folder, apart from
its settings, local receiver identity, session logs, and received files. The
runtime temporarily loads two modules guarded against the exact stock Wi-Fi
driver. It does not flash firmware, patch protected driver memory, install boot
services, or require changes to the Mac's security settings. Apple keychain
credentials and the AirDrop keychain extractor are not required.

Session controls and logs now use the private RAM directory `/dev/shm/kodrop`.
This avoids a stock Kindle framework operation that changes permissions in
`/tmp` and could make a previous session unsafe to inspect. Old logs are left
untouched. Three full session cycles passed on the Kindle, including one after a
KOReader restart; Stop and window-close cleanup were verified. See the
[migration notes](docs/BACKEND.md#session-state-permission-migration).

## Receive a book

In **Settings**, choose the save folder, receiver name, advertised model, and
receive mode. Defaults are:

- Save folder: `/mnt/us/Books`
- Receiver name: `KOReader Kindle`
- Advertised model: `Kindle`
- Receive window: **until the receiving window is closed**

For an optional timer, turn off **Receive until the window is closed** and set
**Timed session** to **1 to 300 seconds**. Its default is 120 seconds. Existing
saved timed durations are preserved, including the earlier 25-second setting.

Choose **Start receiving**, keep its window open, and wait for **AirDrop is ready**.
Select the receiver in the Mac's AirDrop dialog. The window shows received MiB,
completed files, the save folder, and any error; timed mode also shows time
remaining. It does not guess a percentage when the sender has not supplied a
total byte count. Open the saved books in KOReader after the transfer finishes.

The temporary receive window uses Everyone-style reception: discovered senders
can send files without a confirmation prompt on the Kindle. It currently accepts
general files, rather than filtering by ebook extension. Existing files are not
overwritten when names collide.

Closing the receiving window, **Stop receiving**, timed expiry, or KOReader
suspend/close ends the session. The runtime restores the saved Wi-Fi and power
settings and removes its temporary interfaces and modules. Receiving takes over
Wi-Fi and disconnects any router
connection; the original state is restored afterward. Opening the plugin does
not start a session, and nothing starts automatically at boot.

## Development

Start with [development on a new Mac](docs/DEVELOPMENT.md) for Apple Silicon
setup, cloning, host tests, packaging, and the separate requirements for
rebuilding Kindle binaries and exact kernel modules. The verified payloads are
included in `bin/`, so a clone can create the installable ZIP with:

```sh
make package
# Equivalent: python3 scripts/package.py
```

Run `make check` for the host test suite. The packager verifies the four native
payload checksums and writes
`build/kodrop.koplugin.zip` and its SHA-256 file. The earlier prototype
filename remains an alias. Packaging never connects to a device. Local
build outputs, credentials, receiver keys, captures and personal test books
must remain outside Git. See [distribution conventions](docs/DISTRIBUTION.md)
for release assets and future KOReader App Store/Storefront listings.

Host checks, packaging, and the ARMv7 Rust cross-build have passed on GitHub's
native Apple Silicon macOS 14 runner with Rust 1.99.1. Linux host checks and
packaging also passed. See [GitHub Actions](https://github.com/hmcneill46/kodrop.koplugin/actions)
for the current result; testing a specific laptop or Kindle remains separate.

[Backend architecture and build instructions](docs/BACKEND.md) cover the pinned
Owly implementation, static ARM binaries, runtime lifecycle, and validation.
The [TX](docs/TX-RESEARCH.md), [management RX](docs/MANAGEMENT-RX.md),
[bounded RX observer](docs/RX-OBSERVER.md), [channel](docs/CHANNEL-RESEARCH.md),
and [TUN](docs/TUN.md) notes preserve the engineering investigation. Their earlier
experimental observations should be read alongside the current backend status;
historical temporary build directories are not part of a clone.

The verified larger-file checks use an unabridged Shakespeare EPUB from
[Project Gutenberg](https://www.gutenberg.org/ebooks/100) and three generated
EPUBs of roughly 15, 5, and 1 MiB shared together. The controlled fixtures come
from `scripts/make-batch-books.py`; sizes, hashes, and test evidence are in
[the backend notes](docs/BACKEND.md#larger-file-and-batch-validation).

## Upstream work

[Owly](https://github.com/t4t5/owly) supplies the AWDL state machine and AirDrop
protocol implementation. [OpenDrop](https://github.com/seemoo-lab/opendrop) and
[OWL](https://github.com/seemoo-lab/owl) informed the investigation.
[Kindle HID Passthrough](https://github.com/zampierilucas/kindle-hid-passthrough)
provides a packaging precedent for a KOReader frontend with native services and
firmware-matched modules. Third-party notices are included in `licenses/`.
