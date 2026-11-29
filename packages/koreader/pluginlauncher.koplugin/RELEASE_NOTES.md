# v1.0.0 · 2026-11-09

## PluginLauncher 1.0.0

A home screen for your **plugins and apps** instead of your books. PluginLauncher opens when KOReader starts and shows an icon tile for every installed plugin, which suits devices you use for more than reading: AI chat, games, tools.

![PluginLauncher on a Kindle Scribe](https://raw.githubusercontent.com/SpeedGP/pluginlauncher.koplugin/main/screenshots/apps.jpg)

### Features
- **Automatic plugin library**: every plugin with a menu entry gets a tile. Nothing to configure.
- **Apps and Built-in tabs**: plugins you installed on one, the ones KOReader ships with on the other.
- **Long-press any tile** to move it to the other tab or hide it.
- **Icons** for built-in and popular plugins. Other plugins get one matched from their name, and you can set your own.
- **Shortcuts**: tiles that jump straight to one action (for example, a new chat in KOAssistant). Set them in `config.lua`.
- **Device controls** for Light, Wi-Fi, Files and Exit, placed at the top so they're hard to tap by accident.
- **Status bar** with Wi-Fi, frontlight, battery and the time.
- **Made for e-ink**: no animations, no timers, minimal screen refreshes.
- **Safe startup**: if PluginLauncher ever fails to open at startup, it skips autostart next time, so it can't trap KOReader in a crash loop.
- Works alongside Zen UI, SimpleUI and other file-browser themes.

### Install
1. Download **`pluginlauncher.koplugin.zip`** below and unzip it.
2. Copy the `pluginlauncher.koplugin` folder into KOReader's `plugins/` folder (`koreader/plugins/` on a Kindle).
3. Restart KOReader.

To get back to PluginLauncher from anywhere, bind **Show PluginLauncher** to a gesture in Gesture manager (under General). Settings are under **Tools → PluginLauncher**.

Tested on a Kindle Scribe.

Icons from [Material Design Icons](https://pictogrammers.com/library/mdi/) (Apache 2.0). PluginLauncher is licensed under GPL-3.0.

[pluginlauncher.koplugin.zip](https://github.com/user-attachments/files/34603943/pluginlauncher.koplugin.zip)
