# ABS Client for KOReader

**Plugin directory:** `absclient.koplugin`  
**Version:** 1.0.21.5

ABS Client is a KOReader client for an [Audiobookshelf](https://www.audiobookshelf.org/) server. It provides an on-device interface for browsing audiobook and podcast libraries, streaming or downloading media, and controlling playback.

## Description

Connect to your Audiobookshelf server with your server URL and account credentials. Browse your libraries, continue listening, search for titles, stream over Wi-Fi, or save supported items for offline playback. The plugin includes a full-screen player, playback-position controls, playback-speed and volume controls, sleep timers, and locally cached cover artwork.

On Kindle, playback uses the device's available audio tools and the Kindle `audiomgrd`/GStreamer `mixersink` route when the required components are detected. Bluetooth pairing and connection are managed by KOReader or the device environment; ABS Client does not pair, connect, disconnect, or reconfigure Bluetooth devices.

## Features

- **Audiobookshelf account connection:** Configure the server URL, username, and password in the plugin.
- **Library browsing:** Browse Continue Listening, audiobook and podcast sections, search, and item details.
- **Streaming and offline access:** Stream media over the network and download supported items for offline playback.
- **Playback controls:** Full-screen Now Playing interface with play/pause, seeking, chapter or episode navigation, and playback speed.
- **Volume control:** Digital playback gain controls; the plugin does not change the Kindle's system speaker-volume setting.
- **Sleep timer:** Timed sleep options, extensions, and an end-of-current-chapter/episode option.
- **Artwork cache:** Reuse locally cached cover images.
- **Kindle audio integration:** Detect and use the Kindle audio pipeline when its required components are available.
- **KOReader integration:** Main-menu entry and configurable dispatcher actions.
- **ZenOS integration:** Optional Home Screen Now Playing item registration when the ZenOS registration hook is available.
- **Kiosk mode:** Optional simplified full-screen player mode.

## Installation

1. Download and extract `absclient.koplugin.zip`.
2. Copy the resulting `absclient.koplugin` directory into KOReader's `plugins` directory.
3. Restart KOReader.
4. Open **Tools → ABS Client** and configure your Audiobookshelf server.

Typical plugin locations:

- **Kindle:** `/mnt/us/koreader/plugins/absclient.koplugin/`
- **Kobo:** `.adds/koreader/plugins/absclient.koplugin/`
- **Android:** `/sdcard/koreader/plugins/absclient.koplugin/`
- **Linux:** `~/.config/koreader/plugins/absclient.koplugin/`

## Audio and Bluetooth notes

- Pair and connect Bluetooth headphones using the Kindle/KOReader/ZenOS controls.
- ABS Client uses the audio route provided by the device; it does not manage Bluetooth pairing or connection state.
- On Kindle, the preferred pipeline depends on available `ffmpeg`, GStreamer, and `mixersink` support. The included `kindle/gst-play` helper is a WAV-compatible fallback, not a universal decoder.
- If playback fails, inspect the plugin's diagnostic files in its data directory. In particular, `cache/probe.txt` records audio-backend detection and `cache/player.log` records player-pipeline activity.
- Actual audio routing and playback depend on the firmware and installed Kindle audio components; successful operation is not guaranteed on every device.

## Existing installation and settings

The plugin directory and KOReader plugin identity are renamed to `absclient.koplugin` / `absclient`. The existing Audiobookshelf settings and data directory names are intentionally retained so an upgrade can continue using the plugin's prior configuration and cached data.

## Dispatcher actions

The plugin registers these KOReader actions:

- `abs_open_library`
- `abs_now_playing`
- `abs_toggle_playback`
- `abs_skip_back`
- `abs_skip_forward`
- `abs_sleep_timer`

## Diagnostics

Useful files in the plugin data directory include:

- `cache/probe.txt` — detected device and audio-backend capabilities.
- `cache/player.log` — playback process and pipeline diagnostics.

If reporting a problem, include the relevant diagnostics and the KOReader crash log. Remove server credentials and private URLs before sharing logs.

## Compatibility and verification

The plugin targets KOReader and includes Kindle-specific audio integration. The source package does not establish that every feature has been tested on every supported KOReader platform or firmware. Verify playback and Bluetooth output on the target device after installation.
