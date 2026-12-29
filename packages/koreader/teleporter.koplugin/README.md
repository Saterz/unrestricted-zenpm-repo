# TelePorter: books from Telegram for KOReader

[![CI](https://github.com/evilpug/teleporter.koplugin/actions/workflows/ci.yml/badge.svg)](https://github.com/evilpug/teleporter.koplugin/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/evilpug/teleporter.koplugin)](https://github.com/evilpug/teleporter.koplugin/releases)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)

Send a book to your own Telegram bot, and it appears on your e-reader. No computer, cable or server needed.

[Русская версия](README.ru.md)

<p align="center">
  <img src="docs/images/en-notification.png" width="32%" alt="A notification about a new book while reading">
  <img src="docs/images/en-recent.png" width="32%" alt="The list of recent books with their senders">
  <img src="docs/images/en-menu.png" width="32%" alt="The plugin menu">
</p>

- Checks for new books in the background: every 5, 15, 30 or 60 minutes, or only on demand.
- Accepts files only from senders you have approved. There can be several of them.
- Reacts with 👍 to a message once the book is on the device.
- Keeps a list of the last 20 books: who sent them and when, one tap to open.
- Resumes where it stopped if Wi-Fi drops or the device goes to sleep.
- English and Russian interface.

## Installation

1. Download the zip from the [Releases](../../releases) page and unpack it.
2. Copy the `teleporter.koplugin` folder to KOReader's `plugins` folder. On Kindle that is `koreader/plugins/`, on Kobo `.adds/koreader/plugins/`.
3. Restart KOReader.

The folder name must be exactly `teleporter.koplugin`. The "Download ZIP" button on GitHub produces a folder with a different name, and KOReader will not load it until you rename it.

## Setup

1. Open [@BotFather](https://t.me/BotFather) in Telegram, send `/newbot` and copy the token it gives you.
2. Pass the token to the plugin in one of two ways:
   - save it to a file named `token.txt`, put the file in the `teleporter.koplugin` folder and restart KOReader. The plugin deletes the file after reading it;
   - or type it in: **Tools → TelePorter → Bot: not connected**.
3. Send your bot any message from the account you will send books from.
4. Tap **Done** on the device and confirm the sender.

To add another person, use **Trusted senders → Add sender**.

## Usage

Send or forward a book to the bot as a file. It is downloaded on the next automatic check, or right away with **Check now**. The same action can be assigned to a gesture: **TelePorter: check**.

**Recent books** lists the last 20 downloads. Tap a book to open it, long-press it to see the full name, sender and date.

By default books are saved to `documents/Telegram` on Kindle and to `Telegram` in the KOReader home folder on other devices. You can change this in the **Folder** menu item.

Automatic checks never turn Wi-Fi on. If there is no connection, the plugin waits for one.

## Formats

The plugin downloads any file sent as a document and does not check its type. Whether it opens depends on KOReader, which supports among others:

- books: EPUB, FB2, FB2.ZIP, FB3, MOBI, AZW, PRC, PDB, CHM;
- documents: PDF, DjVu, XPS, DOC, DOCX, ODT, RTF, TXT, HTML, Markdown;
- comics: CBZ, CBR, CBT.

AZW3 files are downloaded too, but KOReader does not list them among its formats. On Kindle, open them from the native library. Books with DRM do not open in KOReader.

Photos, videos and audio that are not sent as files are not downloaded.

## Limitations

- Files up to 20 MB: Telegram does not let bots download larger ones.
- Telegram keeps undelivered messages for no more than 24 hours. If the device has been offline longer, send the book again.
- Use a separate bot for each device. A bot that has a webhook or is polled by another program will not work.
- Books sent before you approved the sender may be skipped. Send them again after approval.
- If you send several files at once, 👍 means that at least one of them is on the device: Telegram shows a single reaction for the whole group.
- A file with the same name and size as an existing one is not downloaded again.

## Security

- The bot token is stored unencrypted in `teleporter.lua` in KOReader's `settings` folder, and in its backup `teleporter.lua.old`. Do not share these files.
- If the token leaks, revoke it in @BotFather with `/revoke` and connect the bot with the new one.
- The plugin connects only to `api.telegram.org` and verifies the server certificate.

## Compatibility

Tested on: Kindle 11th generation (6", 2024), KOReader 2026.07.1.

## Verifying the download

The release zip is built by [GitHub Actions](.github/workflows/release.yml) from the tagged code, not on the author's computer. To check that your file came from there, use [GitHub CLI](https://cli.github.com):

```sh
gh attestation verify teleporter.koplugin.zip --repo evilpug/teleporter.koplugin
```

You can also build the same zip yourself. In a clone of the repository, run this with the version you downloaded and compare the SHA-256 with your file:

```sh
sh tools/build_zip.sh v1.0.0
shasum -a 256 teleporter.koplugin.zip
```

This proves where the file came from, not that the code is safe. The plugin is plain Lua, so you can read all of it.

## Updating

1. Exit KOReader and connect the device over USB.
2. Delete the `teleporter.koplugin` folder from KOReader's `plugins` folder.
3. Copy the folder from the new release in its place and start KOReader.

The token, senders and the list of recent books are kept: they are stored in KOReader's `settings` folder, not in the plugin folder.

## Uninstalling

1. Exit KOReader and connect the device over USB.
2. Delete the `teleporter.koplugin` folder from KOReader's `plugins` folder.
3. Delete `teleporter.lua`, `teleporter.lua.old` and `teleporter.offset` from KOReader's `settings` folder. The first two contain the bot token.
4. If you no longer need the bot, send `/deletebot` to [@BotFather](https://t.me/BotFather).

Downloaded books stay on the device. If you plan to install the plugin again, skip steps 3 and 4: the bot and senders will still be connected.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md): tests, running KOReader in Docker and translations.

## License

[AGPL-3.0](LICENSE), the same as KOReader.
