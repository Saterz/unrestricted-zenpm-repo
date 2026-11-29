# v0.1.0 · 2026-10-14

First release. Send and receive text, books, files and folders between KOReader and any other device with [Magic Wormhole](https://magic-wormhole.readthedocs.io/): one side gets a short code, the other types it (or scans the QR).

**Status: experimental.** Tested on a Kobo Colour with KOReader v2026.03.

### What it does
- Send selected text, a highlight with its note, the open book, any file or folder, or several selected files
- Receive by typing a code, or show a QR code on the device and send to it from a computer (`wormhole send --code <code> <file>`)
- The send screen shows the code as a QR for phone apps
- Received files go to `Wormhole/` (`/mnt/onboard/Wormhole` on a Kobo) and never overwrite an existing file

### Install
1. Download `wormhole.koplugin-0.1.0.zip` below.
2. Unpack `wormhole.koplugin` into KOReader's `plugins/` folder (on a Kobo: `.adds/koreader/plugins/`).
3. Restart KOReader.

The zip includes helper programs for `armv7` (Kobo, most Kindles and PocketBooks), `arm64` and `x86_64` (Linux 3.2 or newer). Third-party licenses are in `THIRD_PARTY_LICENSES.txt`.
