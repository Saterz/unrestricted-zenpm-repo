# v1.0.0 · 2026-10-17

First release of PocketBook Power Settings, a KOReader plugin that sets the PocketBook system's **sleep (screen lock)** and **power-off** timeouts from inside KOReader.

## What it does

- **Sleep timeout:** off, 5 min or 10 min, the same choices as the stock Settings screen.
- **Power-off timeout:** off, 10 min, 20 min, 30 min, 60 min, 2 hours, 4 hours, 8 hours, 24 hours or 48 hours.
- **Show current values:** shows what the system has saved.

After a change, the plugin reads the system settings back and only reports success if the value really changed. It then offers **Restart now / Restart later**, because the system only applies a new timeout when KOReader starts. The restart takes a few seconds and reopens your book.

## Install

- **App Store plugin:** search for *PocketBook Power Settings*.
- **By hand:** download `pbpowersettings.koplugin.zip` below, unzip it, and copy the `pbpowersettings.koplugin` folder into `koreader/plugins/` on the device. Then restart KOReader and open **Settings > Device > PocketBook Power Settings**.

## Tested on

PocketBook Era Lite (PB710), firmware 6.11. Other models are untested.

- Confirmed: changing the sleep timeout, and quitting and reopening KOReader to apply it.
- Not yet confirmed: that KOReader's own **Restart now** applies it the same way.
- The power-off timeout is assumed to work like the sleep timeout. Only its 60 min setting has been checked against the stock screen.

Licensed AGPL-3.0, the same as KOReader.
