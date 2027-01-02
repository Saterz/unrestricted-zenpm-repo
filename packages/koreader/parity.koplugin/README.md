# Parity for KOReader

**Bluetooth-powered eBook Syncing**

Turn a page on your e-reader. Open the same book on your iPhone and keep reading. Or prop up your reader and use the phone as a two-button page turner. Once paired, both work over Bluetooth with Wi-Fi off.

[Download the plugin](https://github.com/benfwalla/parity/releases/latest/download/parity-koreader.zip) · [Get the iPhone app source](https://github.com/benfwalla/parity-ios#build) · [Watch the demo](Docs/Parity.mp4)

![KOReader and Parity on iPhone showing the same book, chapter, and reading position](Docs/Parity.png)

*KOReader and iPhone simulator captures with an original sample book. [Test coverage and limitations](Docs/Testing.md).*

## Install

**Check your hardware first.** This preview has been tested on a jailbroken 12th-generation Kindle Paperwhite running KOReader v2026.07.1. The bundled helper targets ARMv7 Linux and a MediaTek Bluetooth controller. Other KOReader devices may need a port. You also need an iPhone running iOS 17 or later and a Mac with Xcode to build the app.

1. [Download parity-koreader.zip](https://github.com/benfwalla/parity/releases/latest/download/parity-koreader.zip) and unzip it. Copy **both folders together** into `koreader/plugins/` on the e-reader. Keep their names, `parity.koplugin` and `paritylink.koplugin`. Restart KOReader once.
2. Open an EPUB in KOReader. Tap **Tools → Parity → Pair iPhone → Show QR code**. Keep the code private. It contains your pairing key.
3. Open the [iPhone app](https://github.com/benfwalla/parity-ios#build). Tap **Pair with e-reader**, scan the code, and approve the accessory if asked. Look for **iPhone connected** on the e-reader.

There’s one Parity menu. You can also open it from **Tools** in the file browser or assign **Parity** to a gesture of your choice.

## Try it

- **Turn pages.** Tap **Clicker** on iPhone. Tap **Next** or **Back**. You can do this before copying a book.
- **Continue reading.** Tap **Get this book** on iPhone, or import the exact same DRM-free EPUB from Files. After the first copy, only small updates are needed. Tap **Continue reading** to pick up the passage. Read further on your phone to send your place back.
- **Start on iPhone.** Import an EPUB, then use **Library → … → Send to e-reader**. Open the file in `documents/Parity/` in KOReader.

For a live handoff, keep Parity open, both devices awake, and the matching EPUB open in KOReader. Different page sizes are fine. If you read on both devices while apart, **Choose your place** lets you compare the passages before either is replaced.

## When you send a book

Parity tries shared local Wi-Fi for the first copy. Keep Bluetooth connected. If only Bluetooth is available and the transfer would be slow, you can send it now or wait for Wi-Fi. Estimates depend on the file and transfer speed. A waiting download needs the book open in KOReader and Parity open on your phone when both devices are on the same network. A connection alone won’t copy your library.

## If something gets in the way

- **Missing menu.** Check that each folder contains its own `main.lua` directly inside and that both plugins are enabled. Use the download above. GitHub’s source archive omits the compiled helper.
- **Bluetooth busy.** Stop audio first. If necessary, **Settings → Troubleshooting → Temporary Bluetooth access** asks before pausing known audio services for this session. Airplane mode can disable Bluetooth. Both radios must be available.
- **Different reading places.** A revised EPUB can look identical and still be a different file. Import the same copy on each device. Sync covers reading position, with no highlights or annotations.
- **Disconnect or remove.** Use **Disconnect** for this session. To revoke a pairing, use **Settings → Troubleshooting → Forget iPhone** and forget the e-reader in the iPhone app. Remove the two plugin folders with KOReader closed to uninstall. Saved reading records remain in KOReader’s settings folder.

## For developers

The second folder, Parity Link, handles the connection. Other KOReader plugins can reuse it. See the [Lua and Swift example](Docs/Developers.md), [build and test steps](Docs/Testing.md), [release checklist](Docs/Release.md), and [iOS source](https://github.com/benfwalla/parity-ios).

[MIT](LICENSE) for the original Parity code. [Third-party notices](THIRD-PARTY-NOTICES.txt).
