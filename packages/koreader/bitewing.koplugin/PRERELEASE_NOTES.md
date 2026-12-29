# v0.3.4 · 2026-12-14

**Tidier buttons in KOReader, and the music panel highlight.** Both found and tried on a real RG34XXSP (Knulli, PortMaster's KOReader). Run **Ports → Install Bitewing** again to get the new buttons.

### Fixed
- **KOReader's buttons.** On PortMaster, B and Y selected, Select went back (and could quit), A did nothing, and the D-pad's left/right only turned pages, so moving sideways in the library needed the joystick. The installer now sets them up as:

  | Button | In KOReader |
  | --- | --- |
  | D-pad | Moves in every direction everywhere (library, menus, dialogs, keyboard); left/right still turn pages in a book |
  | B | Select |
  | A | Back |
  | Y, X, Select | Nothing |
  | Start | KOReader's top menu (unchanged) |

  Bitewing's "D-pad left/right also moves between buttons" setting is gone: the D-pad does that by itself now. The uninstaller still restores PortMaster's original button file.
- **Music panel highlight.** With the D-pad in the music panel (L2), Previous stayed highlighted wherever you went, and the button you moved to lost its highlight after a second. Now only the selected button is highlighted (Play/Pause when the panel opens), and it stays put.

Every change is listed in [CHANGELOG.md](https://github.com/RishabhWDB/bitewing/blob/main/CHANGELOG.md), which is also in the zip.

### Install / update
Unzip. Copy `Install Bitewing.sh` and the `bitewing.koplugin` folder into the ports folder that KOReader's `koreader` folder is in (`/userdata/roms/ports` on Knulli). Then run **Ports → Install Bitewing**. It replaces the old version.

This is a pre-release. On the RG34XXSP with Knulli, music, the lists, the lid, the volume, the button lock and the new button layout have been tried on the real device; the headphone pause has only been tested with simulated events so far. Other systems have been tested with an automated test suite and simulated SD cards, not on physical devices yet. gptokeyb names face buttons by position, so on handhelds with Xbox-style labels the new layout reads as A select, B back. Feedback is welcome in Issues.

# v0.3.3 · 2026-12-14

**Louder music, no falling asleep with the lid closed, and a lock for the shoulder buttons.** Asked for after using v0.3.2 on a real RG34XXSP (Knulli, PortMaster's KOReader), and tried there.

### Added
- **Lock the shoulder buttons with the lid closed.** Press L2 twice to lock L1, R1 and R2 (so a bag or pocket can't change the music), twice again to unlock. A short beep says which: two falling tones for locked, two rising for unlocked. Opening the lid unlocks them. With the lid closed, a single L2 press does nothing.
- **Louder.** Bitewing's volume goes up to 150% (above 100% mpv amplifies; very loud songs can distort near the top).

### Fixed
- **The device "fell asleep" with the lid closed after a while, showing "Press F2 to resume".** That was KOReader's own autosuspend (15 minutes without a button press). Bitewing now keeps it waiting while music plays.
- **Quieter than games at the same system volume.** PipeWire keeps a separate volume for each app's sound and may give Bitewing's less than 100%. Bitewing now puts it back to 100% when it starts, and writes what it found to KOReader's log.
- **Play could start the first song instead of the one you left off on** (or the one you picked), when mpv was slow to start up, as on slow devices whose mpv loads Lua scripts. Bitewing now checks that mpv really plays the chosen song.

The tests now run on GitHub for every push and pull request. Every change is listed in [CHANGELOG.md](https://github.com/RishabhWDB/bitewing/blob/main/CHANGELOG.md), which is also in the zip.

### Install / update
Unzip. Copy `Install Bitewing.sh` and the `bitewing.koplugin` folder into the ports folder that KOReader's `koreader` folder is in (`/userdata/roms/ports` on Knulli). Then run **Ports → Install Bitewing**. It replaces the old version.

This is a pre-release. On the RG34XXSP with Knulli, music, the lists, the lid, the volume and the button lock have been tried on the real device; the headphone pause has only been tested with simulated events so far. Other systems have been tested with an automated test suite and simulated SD cards, not on physical devices yet. Feedback is welcome in Issues.

# v0.3.2 · 2026-12-11

**The first version tried on a real RG34XXSP** (Knulli, with PortMaster's KOReader v2025.04). Music plays, the lists work with the D-pad, and closing the lid keeps the music going with the screen off. If you have v0.3.1 or older on Knulli, update: music didn't play there at all.

### Fixed
- **No music on Knulli: "Could not start the music player".** Knulli's mpv is built without Lua scripting, and quit at once on an option (`--ytdl=no`) that only exists with Lua. Bitewing also told mpv to stay quiet, so the message didn't say why. That option is gone, and if mpv ever won't start, the message now ends with mpv's own error (also written to `koreader/log.txt` in your ports folder).
- **Closing the lid stopped the music, and unplugging headphones didn't pause.** PortMaster runs KOReader with a helper library (`libcrusty.so`) that keeps it from opening input devices, so that KOReader doesn't read the gamepad itself. That also kept Bitewing from seeing the lid sensor and the headphone jack, so it left the lid to Knulli, which suspended. Bitewing now opens just those two devices itself.
- **No highlight while moving with the D-pad** in Albums, Browse folders and Up next. The selected row now gets a thick black line, from the moment a list opens.
- **Back went to the top of the list.** Coming back from an album or folder now selects the one you opened, on its page.
- **Wrong title after going back** from a folder two levels down.

Every change is listed in [CHANGELOG.md](https://github.com/RishabhWDB/bitewing/blob/main/CHANGELOG.md), which is also in the zip.

### Install / update
Unzip. Copy `Install Bitewing.sh` and the `bitewing.koplugin` folder into the ports folder that KOReader's `koreader` folder is in (`/userdata/roms/ports` on Knulli). Then run **Ports → Install Bitewing**. It replaces the old version.

This is a pre-release. On the RG34XXSP with Knulli, music, the lists and the lid have been tried on the real device; the headphone pause has only been tested with simulated events so far. Other systems have been tested with an automated test suite and simulated SD cards, not on physical devices yet. Feedback is welcome in Issues.

# v0.3.1 · 2026-12-11

**Bug fixes, and easier on the SD card.**

### Fixed
- **Resume:** pressing R1 in the first few seconds after resuming started the next song at the resumed spot instead of 0:00. Stopping near the end of a song made resume skip through several songs.
- **Resume and Shuffle:** turning Shuffle on or off while nothing was playing is now followed when you press Play, from the same song at the same spot. Turning Shuffle off after resuming a shuffled queue puts the album back in order.
- **Lid with a TV plugged in (HDMI):** closing the lid only turns the built-in screen off, as Knulli does. Bitewing used to put the device to sleep.
- **Play right after Stop** no longer sometimes plays nothing.
- **Muted after a crash:** if KOReader crashed while the lid had muted the sound, it stayed muted. The crash cleanup now unmutes it.
- **ROCKNIX:** Bitewing finds ROCKNIX's PipeWire socket, so headphone/HDMI switching and the volume buttons work, and it reads all of logind's lid settings, including per-device ones.
- **Devices without a lid** no longer promise lid-closed listening; the setting is greyed out there.
- A music folder that is itself one album now shows in **Albums**.
- Names with very long numbers sort correctly.
- The **Music folder** chooser opens near your music folder instead of at `/`.
- The **uninstaller** also removes the Music tab's icon.

### Faster
- Autosave no longer rewrites the whole settings file (with the full queue) every 20 seconds, even while paused. It writes only what changed, and the queue has its own file. Queues saved by v0.3.0 still resume.
- Opening **Browse folders** on a 14,400-song library went from 2,821 folder reads to 13. **Albums** reads each folder once instead of about 2.5 times.

### Known limitation
On ROCKNIX with "suspend mode" switched off, ROCKNIX's own "fake suspend" mutes the sound and freezes the app when the lid closes. Bitewing can't stop that. ROCKNIX's default suspend mode works fine.

Every change is listed in [CHANGELOG.md](https://github.com/RishabhWDB/bitewing/blob/main/CHANGELOG.md), which is also in the zip.

### Install / update
Unzip. Copy `Install Bitewing.sh` and the `bitewing.koplugin` folder into the ports folder that KOReader's `koreader` folder is in (`/userdata/roms/ports` on Knulli). Then run **Ports → Install Bitewing**. It replaces the old version.

This is a pre-release. It has been tested in the real KOReader desktop build (v2026.07.1) and an automated test suite, using simulated SD cards for each system and simulated lid and headphone events, but not yet on physical devices. Feedback is welcome in Issues.

# v0.3.0 · 2026-12-10

**Bitewing now works on any handheld that runs KOReader from PortMaster, not just the RG34XXSP.**

It's still one download. Bitewing works out which system it's on and uses what's there, so nothing changes on the RG34XXSP with Knulli.

### New
- **Any PortMaster system:** the installer and uninstaller find KOReader on Knulli/Batocera, ROCKNIX, ArkOS (one or two SD cards), AmberELEC, muOS, TrimUI, spruce and Miyoo.
- **Music folder per system:** `/userdata/music` on Knulli and Batocera. Elsewhere it's a `music` folder next to your ports folder, e.g. `/roms/music` or `/mnt/mmc/music`. An existing `Music` folder there is used as is.
- **Lid on ROCKNIX and other systemd systems:**
  - Music keeps playing with the lid shut, and the screen turns off.
  - With nothing playing, the lid does what the system is set to do.
  - The device doesn't fall asleep from being idle while music plays.
  - Everything is handed back automatically if KOReader exits or crashes.
- **Screen sizes:** checked with the real KOReader at 480×320, 640×480, 752×560, 720×720 and 1280×720.

The README's new **Supported systems** section lists each system's folders and what the lid does there.

### Install / update
Unzip. Copy `Install Bitewing.sh` and the `bitewing.koplugin` folder into the ports folder that KOReader's `koreader` folder is in (`/userdata/roms/ports` on Knulli). Then run **Ports → Install Bitewing**. It replaces the old version.

This is a pre-release. It has been tested in the real KOReader desktop build (v2026.07.1) and an automated test suite, using simulated SD cards for each system and simulated lid and headphone events, but not yet on physical devices. Feedback is welcome in Issues.
