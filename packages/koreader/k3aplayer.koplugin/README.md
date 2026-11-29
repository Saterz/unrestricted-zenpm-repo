<p align="right"><sub>🌐 <b>English</b> · <a href="readme-es.md">Español</a></sub></p>

<p align="center"><img src="docs/logo.svg" width="128" alt="K3aPlayer logo"></p>

# K3aPlayer

**K3 Audio Player**: an audio player for the **Kindle 3 (Keyboard)** built on [KOReader](https://koreader.rocks/).

It uses the device's **own audio hardware**: the built-in speakers and the **3.5 mm headphone jack**. No Bluetooth, no adapters.

Version 1.1 · made by lmart89 · [github.com/Lmart89](https://github.com/Lmart89)

<p align="center">
  <img src="docs/song_list.png" width="300" alt="The song list, the first view when the player opens">
  <img src="docs/options_panel.png" width="300" alt="The player with its options side panel open (Menu key)">
</p>
<p align="center">
  <img src="docs/plugin_menu.png" width="300" alt="The Music player menu in KOReader's Tools">
  <img src="docs/about.png" width="300" alt="The About screen">
</p>

## Why Kindle 3 only?

The Kindle 3 is one of the few Kindles with dedicated audio hardware (speakers and a headphone jack). Newer models rely on Bluetooth to play sound. K3aPlayer is built to take advantage of exactly that, which is why this is a version specific to this device.

## Features

- Plays **MP3** files stored on the Kindle, and **internet radio** stations.
- **"Now playing"** screen with the track title, file name and position in the list (for example, *Song 6 of 30*).
- **Progress bar** with elapsed time and total duration.
- Controls: **previous**, **−15 s**, **play/pause**, **+15 s** and **next**.
- Adjustable **volume**.
- **Repeat** (for example, *all*) and **Shuffle**.
- **"Up next"** queue showing the upcoming songs and their duration.
- **Music keeps playing** when you go back to read or use another KOReader feature.
- **Song list** with *All* and *Shuffle*, and **Sleep timer** and **Go to minute** in the options panel.
- Works with the K3's physical keys: arrows to select, *Press* to activate and *Menu* for options.
- **Global keys** anywhere in KOReader: *Alt + Space* play / pause, *Alt + F* next song, *Alt + M* open the player, and the **volume keys**.
- Also available as KOReader **Dispatcher** actions (gestures, profiles).
- **About** screen with the app icon, version, author and GitHub address.
- Interface in **English**.

## Internet radio

The station list starts **empty**: you add the stations you like. In the radio screen (*Main menu → Tools → Music player → Internet radio*, or *Internet radio* in the player's options), press **Menu**:

- **Find stations (Radio Browser)…** – search the free public directory [Radio Browser](https://www.radio-browser.info/) by name or by genre (christian, classical, jazz, news…). Only MP3 and AAC stations are listed; press one to check it, then **Listen** or **Add to my stations**.
- **Add a station…** – a name and the stream address (`http://…`).
- **Import a playlist file (.m3u, .pls)…** – pick a playlist file on the Kindle; up to 10 of its stations are checked and the playable ones are added.
- **Remove from my stations**, sleep timer, volume, back to the local music, stop.

**Every station is checked before it is kept or played.** The Kindle downloads a few seconds of the stream and tries its own decoder silently (5–15 s):

| Result | Meaning |
| --- | --- |
| ✓ Plays well | MP3 or AAC that the Kindle 3 decodes without trouble. |
| Plays, but may cut briefly | HE-AAC (AAC at 22–24 kHz, common at 32–64 kbps): the Kindle 3's decoder stops now and then and the plugin restarts it in about a second, heard as a short pause. Marked *may cut*. |
| ✗ Not playable | HTTPS only (the Kindle 3's own `curl` cannot open modern HTTPS), HLS, Ogg / Vorbis / Opus, FLAC, a web page… The reason is shown. |

Your stations are listed with ★, six per page; the page keys change station. Pausing a live stream stops it, and playing again reconnects to the present. If the network drops, the plugin reconnects by itself, waiting a little longer each time. The radio's volume is the system volume: it changes without cuts and goes back to its value when the radio stops.

## How it works

The Kindle 3 ships with GStreamer 0.10 and a hardware MP3 decoder (`mfw_mp3decoder`), which its native MP3 player uses. K3aPlayer includes no decoder of its own: it starts a small engine (`k3aplayer_engine.lua`) as a separate process with KOReader's `luajit`, which drives GStreamer through FFI (`fdsrc ! mfw_mp3decoder ! audioconvert ! audioresample ! volume ! alsasink`). The plugin sends it commands over a FIFO and reads its status once a second, so the music keeps playing while you read. Seeking reopens the file at the right byte, which on the K3 is much faster than GStreamer's own seek.

For the radio, the K3's GStreamer has no HTTP source, so the Kindle's own `curl` downloads the stream into a FIFO and `gst-launch` plays it in a child process with the K3's decoder (`mfw_aacdecoder` or `mfw_mp3decoder`); the engine watches both and starts them again if they stop. `k3aplayer_probe.lua` checks each stream (headers, playlists, MP3 / AAC / HE-AAC detection and a silent decoding test into a `fakesink`), and `k3aplayer_stations.lua` keeps your stations and searches Radio Browser over plain http.

On the K3, KOReader paints everything in Lua, so the screens repaint only the part that changes, the buttons and cover are SVG icons rendered once and then copied, and the screen is kept in memory to come back instantly after the options panel or a notice. The interface is built with KOReader's widgets.

## Requirements

- A **jailbroken** Kindle 3 (Keyboard).
- **KOReader** installed on the Kindle (a legacy version compatible with the K3).
- MP3 audio files stored on the Kindle, and Wi-Fi for the radio.

## Installation

> These steps are a guide; adjust the paths to your own setup.

**As a KOReader plugin**

1. Connect the Kindle to your computer over USB.
2. Copy the `k3aplayer.koplugin` folder into `koreader/plugins/`.
3. Eject the Kindle and restart KOReader. The player is in **Main menu → Tools → Music player**.

**As a standalone app**

Coming soon: a version that opens the player directly, without the rest of KOReader's features.

## Roadmap

- [ ] Standalone app version.
- [x] Internet radio via streaming, with your own stations and a stream check (1.1).
- [ ] Opening HTTPS-only stations (the Kindle 3's `curl` cannot).

## Disclaimer

K3aPlayer is an independent community project. It is not affiliated with or endorsed by Amazon or the KOReader project. *Kindle* is a registered trademark of Amazon.com, Inc.

## License

K3aPlayer is released under the **GNU AGPL-3.0** license, the same as KOReader, from which it is derived. See the `LICENSE` file.

## Acknowledgments

- The [KOReader](https://github.com/koreader/koreader) team and community, whose work makes this project possible.
