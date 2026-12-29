# v0.5.1 · 2026-12-11

**A tidier Settings screen.**

- Settings are grouped by mode: **Mouse & draw**, **Pen tablet & Absolute mouse**, and **Battery**.
- Each setting has a short line explaining what it does.
- Clearer names: Screen, Pointer speed, DRAW button, Monitor shape.
- In landscape, Settings uses two columns.

Your saved settings carry over unchanged.

Tested on a PC only; this version hasn't been run on a Kindle yet.

# v0.5.0 · 2026-12-10

**The charge limit is now its own plugin.** USB tablet no longer pauses charging itself. Install [Smart charge limit](https://github.com/athrvk/smartchargelimit.koplugin) if you want the 80 % / 40 % limit; it's off by default and works during tablet sessions and outside them.

**Please update** if you also use Smart charge limit: an older USB tablet with its own limit on and Smart charge limit would both switch charging.

**Changes**
- USB tablet's Settings now shows Smart charge limit's state, or asks you to install it.
- Your old "Charge limit" setting is not carried over.
- If an older version left charging paused, this one switches it back on once.

**Behaviour differences**
- The limit can now apply outside tablet sessions too, if you turn it on in Smart charge limit.
- After unplugging while paused, charging stays paused until the battery drops to 40 %.

Tested on a PC only; this version hasn't been run on a Kindle yet.

# v0.4.0 · 2026-12-10

A new, simpler screen design.

**New**
- **Mouse & draw:** one screen for both. Slide to move, tap to click, hold **DRAW** (or tap to lock it) to draw. Upright or sideways.
- **Pen tablet:** now moves without drawing until you hold DRAW, and keeps your monitor's shape so nothing is stretched.
- New start, setup, "plug in" and settings screens that fit the display.
- EXIT needs two taps.

**Install:** download `usbtablet.koplugin.zip`, copy the folder to `koreader/plugins/`, restart KOReader. If a session was run since the last reboot with an older version, reboot the Kindle first.

**Known limitations**
- The Right button in Mouse & draw does nothing yet.
- No pressure sensitivity or palm rejection (the screen can't sense them).
- Tried on a device: Mouse & draw. Pen tablet, Absolute mouse and rotation after sleep have only been tested on a PC.

# v0.3.0 · 2026-12-10

Experimental: read the warnings in the README before using it.

New
- One-tap start: pick a mode under Tools > USB tablet mode, wait, plug in. No terminal needed.
- Pen mode: Windows sees a pen (Windows Ink). No pressure sensitivity.
- Mousepad speed setting; the Kindle no longer adds its own acceleration.
- The PC now shows the device as "Kindle Tablet".

Tested on a Kindle Paperwhite Signature Edition (firmware 5.19.2, Windows 11): one-tap start and Pen mode.

Known limitations
- In Pen mode every touch presses the pen down; there is no hover.
- The portrait screen is stretched over the whole monitor, and landscape is not supported yet.
- Some setup messages run off the screen.

Install: copy the whole usbtablet.koplugin folder, including helper/, to koreader/plugins/.

# v0.2.0 · 2026-12-10

Experimental: read the warnings in the README before using it.

New
- Charge limit (USB only, on by default): while a session runs, charging pauses at 80% and resumes at 40%.
- Mousepad mode and tap to click.
- Sessions are no longer cut off after 10 minutes while connected.

Tested on a Kindle Paperwhite Signature Edition (firmware 5.19.2, Windows 11): Mousepad mode with tap to click, the charge limit pausing at 80% over USB, a 20-minute session, and restoring normal USB afterwards. Tablet mode was tested as of v0.1.0.

Not yet tested on a Kindle: charging resuming at 40%, and tap to click in Tablet mode (tested on a PC only).

Copy both the plugin and the helper files from this download; setup.sh and restore.sh changed.
