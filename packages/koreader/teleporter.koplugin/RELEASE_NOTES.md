# v1.0.0 · 2026-12-28

First public release. Send a book to your own Telegram bot, and it appears on your e-reader.

### Features

- Background checks every 5, 15, 30 or 60 minutes, or on demand
- Files are accepted only from senders you have approved
- A 👍 reaction once the book is on the device
- The last 20 books with their senders, one tap to open
- Downloads continue after Wi-Fi drops or the device sleeps
- English and Russian interface

### Installation

Download `teleporter.koplugin.zip` below, unpack it and copy the `teleporter.koplugin` folder to KOReader's `plugins` folder. Do not use the "Source code" archives. Next steps are in the [README](https://github.com/evilpug/teleporter.koplugin#setup).

### Good to know

- Files up to 20 MB: this is a Telegram limit for bots
- Telegram keeps undelivered messages for up to 24 hours
- Each device needs its own bot

Tested on Kindle 11th generation (2024) with KOReader 2026.07.1. If you try it on another device, please [tell me how it went](https://github.com/evilpug/teleporter.koplugin/issues).

### Verify the download

```sh
gh attestation verify teleporter.koplugin.zip --repo evilpug/teleporter.koplugin
```
