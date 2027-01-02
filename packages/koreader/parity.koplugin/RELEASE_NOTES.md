# v0.2.0 · 2027-01-02

Bluetooth-powered eBook Syncing for KOReader and iPhone. Sync your place, turn pages with the phone, or send an EPUB between your devices.

## Install

1. [Download parity-koreader.zip](https://github.com/benfwalla/parity/releases/download/v0.2.0/parity-koreader.zip) below. Extract it and copy both folders into `koreader/plugins/`. Use this ZIP because the source archives omit the helper.
2. Restart KOReader once. Open an EPUB, then choose **Tools → Parity → Pair iPhone → Show QR code**.
3. [Build Parity for iPhone](https://github.com/benfwalla/parity-ios#build), tap **Pair with e-reader**, and scan the code. Keep the code private.

Tested on a 12th-generation Kindle Paperwhite with KOReader v2026.07.1. The included Bluetooth helper is specific to ARMv7 Linux and the MediaTek controller. This is an early release. Other e-reader models may need a hardware port.

[Setup and troubleshooting](https://github.com/benfwalla/parity#install) · [Test coverage](https://github.com/benfwalla/parity/blob/v0.2.0/Docs/Testing.md) · [Developer guide](https://github.com/benfwalla/parity/blob/v0.2.0/Docs/Developers.md)
