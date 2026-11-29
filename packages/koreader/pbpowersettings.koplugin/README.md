# PocketBook Power Settings

A KOReader plugin that sets the PocketBook system's **sleep (screen lock)** and **power-off** timeouts from inside KOReader, with the stock menu's values shown as labels ("10 min", "60 min", and so on).

Built for the PocketBook Era Lite (PB710, firmware 6.11). Other PocketBook models share the same
configuration keys but are untested.

> **Status:** written from KOReader's sources and from observations on an Era Lite. The settings file format and the sleep choices are confirmed on the device. The plugin's own write path (the InkView config API) has had one test on an Era Lite: the stock Settings screen picked up a value set by the plugin, but a change only reaches the running timer after KOReader is restarted, so the plugin offers a restart. See [Limitations](#limitations-and-whats-unverified).

## Why this exists

On the Era Lite, KOReader runs through PocketBook's InkView library, so KOReader's built-in autosuspend plugin is disabled (`Device:canSuspend()` is false). The PocketBook system owns the sleep and power-off timers, and its own Settings screen only offers a few choices. This plugin changes the same system settings from inside KOReader.

## Install

**With the App Store plugin:** if you use the community [App Store](https://github.com/omer-faruq/appstore.koplugin) plugin, search it for PocketBook Power Settings and install from there; it also tells you about updates.

**By hand:**

1. Download `pbpowersettings.koplugin.zip` from the [latest release](https://github.com/apastuszak/pbpowersettings/releases/latest) and unzip it. Copy the `pbpowersettings.koplugin` folder to `/mnt/ext1/applications/koreader/plugins/` on the device (`applications/koreader/plugins/` over USB). To build the zip yourself, run `tools/package.sh`.
2. Restart KOReader.
3. Open it from the top menu: **Settings (gear) > Device > PocketBook Power Settings**.

If you have an older copy under a different name (for example `pbtimeouts.koplugin`), delete it first.

## Using it

The menu has these entries:

| Entry | What it does |
| ----- | ------------ |
| **Sleep timeout** | Choose how long before the screen locks, from the same choices as the stock Settings screen. The menu line shows the current value, e.g. `Sleep timeout: 10 min`. |
| **Power-off timeout** | Choose how long before the device switches off, e.g. `Power-off timeout: 60 min`. |
| **Show current values** | Shows both values as the system has them saved. It also shows the number the system stores for each, e.g. `10 min (index 2)`, for checking against the settings file. |

After a change, the plugin reads `global.cfg` back and tells you whether the value really changed. If it did not, it says so rather than claiming success. If it did, it offers **Restart now / Restart later**: the system only picks up a new timeout when KOReader starts (see [How it works](#how-it-works)). KOReader's restart takes a few seconds and reopens the book you were reading.

## The choices

The plugin offers the same choices as the stock Settings screen, and nothing else.

**Sleep (screen lock):** off, 5 min, 10 min. All three are confirmed on an Era Lite.

**Power off after:** off, 10 min, 20 min, 30 min, 60 min, 2 hours, 4 hours, 8 hours, 24 hours, 48 hours. Only 60 min is confirmed on an Era Lite. The others are assumed to work the same way because they follow the stock list in order, and 24 hours also agrees with a forum report from another model.

## How it works

- **How the values are stored.** The system keeps both settings in `/mnt/ext1/system/config/global.cfg` as `keylock` (sleep) and `poweroff`. Each is stored as the choice's position in the stock list, counting from 0, not as minutes: sleep off = 0, 5 min = 1, 10 min = 2; power-off off = 0, 10 min = 1, and so on up to 48 hours = 9. The plugin shows the labels and converts. A position the firmware doesn't list is untested and could upset the stock Settings screen, so the plugin doesn't offer one. For experiments, setting `pbpowersettings_allow_unlisted_index = true` in KOReader's settings file adds positions up to 15, shown as `index N`.

- **Write path.** Changes go through the InkView config API on the global config (`WriteInt`, then `SaveConfig`), and the plugin then reads `global.cfg` back to check the value changed. It also compares every other setting in the file before and after, in case the system saved an old copy of its settings (see Troubleshooting).

- **No hand edits by default.** `global.cfg` carries a checksum line that changes whenever a value does, and the firmware keeps a matching `global.cfg.back`. A hand edit updates neither, so the firmware may reject or restore it. Hand-editing is available only as an experiment: set `pbpowersettings_allow_file_edit = true` in KOReader's settings file. Each hand edit first copies the file to `global.cfg.pbpowersettings-bak`, writes a temporary file and renames it into place; if any step fails, `global.cfg` is left as it was.

- **Applying a change needs a KOReader restart.** On an Era Lite (firmware 6.11) a new sleep value reached the running timer only when KOReader started. None of these applied it while KOReader kept running: the config-changed events sent to `taskmgr.app` (delivered, ignored), to the core `./pocketbook` process or to KOReader's own process, InkView's `NotifyConfigChanged()`, switching auto-lock off and on, or switching to the library and back. So after a change the plugin offers KOReader's own restart. Only the sleep timer was observed; the power-off timer is assumed to behave the same.

- **Nothing is remembered.** The plugin changes the system setting and keeps no copy of its own, so the stock Settings screen and the plugin always agree. (Earlier versions re-applied their values at every start; a `pbpowersettings` entry left in KOReader's settings by them is ignored.)

### Settings keys

Stored in KOReader's `settings.reader.lua`.

| Key | Default | Meaning |
| --- | ------- | ------- |
| `pbpowersettings_allow_file_edit` | unset = off | Allow editing `global.cfg` by hand if the API fails |
| `pbpowersettings_allow_unlisted_index` | unset = off | Offer extra positions beyond the stock list, up to 15, shown as `index N` (for experiments) |

## Troubleshooting

- **"Could not change ... through the system API".** The InkView write did not change `global.cfg`, so nothing was touched. Please report this with the contents of KOReader's `crash.log`.
- **The screen still locks at the old time.** The new value applies when KOReader starts: choose **Restart now** after a change, or exit and reopen KOReader. If it still uses the old value after that, check the stock Settings screen and try rebooting the device.
- **"Saving it also changed other system settings".** The system API seems to keep a copy of the settings from when KOReader started and saved that copy, writing old values back over settings you changed in the stock Settings screen since. The message names those settings; set them again in the stock Settings screen. Unverified whether this happens on any device; please report it if you see it.
- **Putting things back.** Choose the values you want in the stock Settings screen; the plugin won't change them again unless you use it. Removing the plugin folder removes it entirely.

## Limitations and what's unverified

- The InkView write path has been tested once, on an Era Lite: the stock Settings screen showed a value set by the plugin. Whether the checksum and `global.cfg.back` updated with it is not yet checked.
- A change only reaches the running timer when KOReader starts (see How it works). No way to apply it while KOReader keeps running has been found. Exiting KOReader and starting it again is confirmed to apply it; KOReader's own **Restart now** is expected to do the same but has not yet been tried.
- Only the Era Lite on firmware 6.11 has been observed. Other models and firmware may differ, for example in the list of timeouts or whether the firmware resets edited values.
- On models where KOReader reads input directly (rooted setups such as the InkPad 3 Pro), KOReader's own autosuspend plugin handles timers and the system timers may not apply while KOReader has focus. This plugin is not aimed at those setups.

## Development

See [AGENTS.md](AGENTS.md) for the architecture, device facts and conventions. Quick start:

```
pip install -r requirements-dev.txt     # lupa, to run the Lua under Python
python3 tests/run_tests.py              # behaviour tests against a stubbed KOReader
tools/package.sh                        # builds pbpowersettings.koplugin.zip
```

`tools/pbpower.sh` is a read-only helper for checking which stored value each stock choice uses: run it on the device, change one setting in PocketBook's menu, run it again, and read `/mnt/ext1/pbpower.txt`. `tools/pbps.sh` saves the full process list to `/mnt/ext1/pbps.txt`.

## Sources

- KOReader's PocketBook device code and autosuspend plugin: `frontend/device/pocketbook/device.lua`, `plugins/autosuspend.koplugin/main.lua`
- koreader-base `ffi/inkview_h.lua` (the InkView functions KOReader declares)
- MobileRead: [Pocketbook Configuration](https://wiki.mobileread.com/wiki/Pocketbook_Configuration) and the "Extending power off after" thread for the PB632
- The author's cover-image plugin project, for the `taskmgr.app` reload event (tried here; it does not apply the timers)

## Credits

By Andy Pastuszak, written with [Claude Code](https://claude.com/claude-code) (Claude Opus 5.5, by Anthropic). Claude wrote the code, tests and docs, researched KOReader's and PocketBook's sources, and designed the on-device experiments; Andy tested everything on the device.

## License

GNU Affero General Public License v3.0 (AGPL-3.0), the same license as KOReader. See [LICENSE](LICENSE).
