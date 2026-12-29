# v1.1.0 · 2026-12-24

## What's new

- **Remote button closes pop-ups** ([#1](https://github.com/MuazT/koreader-bluetooth-remote/issues/1)), under *Bluetooth → Buttons → Remote button closes pop-ups*. It's off by default. While a pop-up is on screen, a remote press closes it instead of running the button's action, the same as tapping outside it. Each type can be switched on or off:
  - Message pop-ups
  - Dictionary and Wikipedia
  - Footnotes
  - The top menu
  - The highlight menu

  Yes/No questions are never closed by the remote.
- README: added the tested Kobo firmware and KOReader versions, and a note that only stable firmware is supported. The Kobo firmware 6 beta isn't supported ([#2](https://github.com/MuazT/koreader-bluetooth-remote/issues/2)).

## Tested on

Kobo Clara BW · Kobo firmware 4.46.23852 · KOReader 2026.07.2

## Install / update

1. Download **bluetoothremote.koplugin.zip** below and unzip it.
2. Copy the `bluetoothremote.koplugin` folder to `koreader/plugins/` on your Kobo, replacing the old one. Your settings are kept.
3. Restart KOReader.

# v1.0.0-beta · 2026-12-06
