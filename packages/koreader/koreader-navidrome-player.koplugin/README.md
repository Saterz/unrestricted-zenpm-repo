# KOReader Navidrome Player

A KOReader plugin that turns a Kobo e-reader into a music player and desk display for your [Navidrome](https://www.navidrome.org/) (or any OpenSubsonic) server.

Music streams from your server straight to Bluetooth headphones paired with the Kobo. When the Kobo isn't playing anything itself, the screen shows what you're listening to on your other devices (phone, laptop), so it works as a "now playing" display on a desk.

## Features

- **Player:** cover art, title, artist, album, progress bar, and synced lyrics that follow the song
- **Controls:** previous / play-pause / next, volume, queue
- **Library:** playlists, recently added / most played / recently played / A–Z albums, starred songs, shuffle everything, search
- **Bluetooth:** brings up Bluetooth inside KOReader (no need to go back to the Kobo software), pairs and reconnects headphones, and recovers from short dropouts by resuming the same song
- **Desk display:** shows what other Navidrome clients are playing, using the player-reported position for lyric sync; big clock when nothing plays
- Play counts and "now playing" are reported back to the server (scrobbling)
- Keeps the device awake while the player is open or music is playing
- Music keeps playing while you read a book

## Requirements

- KOReader (tested with v2026.07)
- A Navidrome server reachable over HTTP(S). A recent version is recommended: synced lyrics and the playback position used for lyric sync come from newer OpenSubsonic API additions.
- **Bluetooth playback was built and tested on the Kobo Libra 2** (Realtek RTL8723D Bluetooth, i.MX6 SoloLite). It uses the BlueZ, BlueALSA and mpg123 tools that ship with the Kobo firmware. Other Kobo models use different Bluetooth chips and will need changes in `bt-up.sh`. The desk display part works on any KOReader device.
- The stream is fetched with the `curl` binary at `/usr/local/kobocloud/curl` (installed by the KoboCloud add-on). Change the path in `play.sh` if yours lives elsewhere.

## How it works

The Kobo's GStreamer build can only decode MP3, so the plugin asks Navidrome to transcode each song to 192 kbit/s MP3 on the fly (`/rest/stream?format=mp3`). `play.sh` pipes the stream from `curl` into `mpg123`, which plays it to the headphones through BlueALSA. BlueALSA is forced to 44.1 kHz (`--a2dp-force-audio-cd`) because nothing on the device resamples, and 48 kHz links would otherwise play songs too fast.

| File | Purpose |
|---|---|
| `main.lua` | Plugin entry: menus, settings, headphone picker, autostart |
| `npapi.lua` | Small Subsonic / OpenSubsonic client |
| `npengine.lua` | Playback engine: queue, pause/resume, next/previous, scrobbling |
| `npbrowse.lua` | Library lists |
| `npscreen.lua` | The player / now-playing screen |
| `bt-up.sh`, `bt-down.sh`, `bt-scan.sh`, `bt-pair.sh` | Bluetooth bring-up, shutdown, scan and pairing |
| `play.sh` | Streams one song to the headphones |

## Install

1. Copy the `nowplaying.koplugin` folder into `koreader/plugins/` on your device (`.adds/koreader/plugins/` on a Kobo).
2. Make the scripts executable: `chmod +x nowplaying.koplugin/*.sh`
3. Restart KOReader.
4. Open **Tools → Music (Navidrome) → Server and login**, enter your server address, username and password, then tap **Test & save**.
5. Put your headphones in pairing mode and choose **Tools → Music (Navidrome) → Headphones** to pair them.
6. **Open player**, then pick something from the library.

Optional: tick **Open player when KOReader starts** for a permanent desk display. You can also map the player, play/pause and next song to gestures in KOReader's gesture manager.

Settings are stored in `koreader/settings/nowplaying.lua`. Like KOReader's other plugins, the password is saved there in plain text, so consider a separate non-admin Navidrome user for the device.

## Tips

- Close the player by tapping the clock bar at the top.
- If the device goes to sleep, playback pauses. Press play to carry on; it resumes from the same spot.
- Quitting KOReader switches Bluetooth off so the stock Kobo software can use it again.

## License

AGPL-3.0, the same license as KOReader. See [LICENSE](LICENSE).
