# v0.2.1 · 2026-12-29

**Switching the plugin off now works right away, and charging is better protected.** Your settings are kept.

- **Switched off in Plugin management:** charging comes back on at once and nothing pauses it again. Before, the limit went on until KOReader was restarted.
- **If the Kindle refuses to switch charging back on,** the plugin now notices, keeps its safety net and tries again. Before, charging could have stayed off.

Tested on a PC with a simulated Kindle, not yet on a real one.

### Install
Update from Storefront or the AppStore plugin, or download `smartchargelimit.koplugin-v0.2.1.zip` below, unzip it into `koreader/plugins/` (replacing the old folder) and restart KOReader.

# v0.2.0 · 2026-12-20

**The limit now holds while the Kindle sleeps.** Your settings are kept.

- **Sleep:** before, every time KOReader went to sleep, charging switched back on, so a Kindle sleeping on a charger topped itself up to 100 %. Now the pause holds through sleep while the battery is at least 10 points above the resume level. On a Qi stand the charger stays idle, light off. Nearer the resume level, charging goes back on for the sleep, as before.
- **On Qi, mind long sleeps:** while paused on Qi the battery powers the sleeping Kindle, and nothing checks it until it wakes. A normal sleep uses very little (about 10 % in 3-4 days), but a Kindle left asleep on the stand for weeks can run flat. On USB this can't happen.
- **Waking on Qi:** right after waking, the stand takes a few seconds to restart. A pause that carries on now switches only the wireless receiver off again, never the battery switch alone.
- **No fighting:** if something else (such as Amazon's heat protection) keeps switching charging back on, more than 3 times in 10 minutes, the limit switches charging on and turns itself off until KOReader restarts. The menu says why.

### Install
Update from the AppStore plugin, or download `smartchargelimit.koplugin-v0.2.0.zip` below, unzip it into `koreader/plugins/` (replacing the old folder) and restart KOReader.

# v0.1.1 · 2026-12-11

**A clearer menu.** Nothing changes in how the limit works, and your settings are kept.

- Plainer names: **Limit charging**, **Pause charging at**, **Resume charging at** and **Charge to 100 % once**.
- Every item has a plain-language explanation: long-press it to read it. The resume level now explains that once charging is paused, it waits until the battery is down to that level, even if you unplug and plug in again.
- The one-off full charge sits apart from the everyday settings.

### Install
Update from the AppStore plugin, or download `smartchargelimit.koplugin-v0.1.1.zip` below, unzip it into `koreader/plugins/` (replacing the old folder) and restart KOReader.

# v0.1.0 · 2026-12-10

**Keep your Kindle's battery between 40 % and 80 % while it sits on a charger.**

First release. Works on **USB** and on **Qi / MagSafe** stands, while you read and while other plugins run.

### What it does
- Charging **pauses at 80 %** and **switches back on at 40 %**. Both levels can be changed.
- On a **Qi stand**, only the Kindle's wireless receiver is switched off, so the charger idles with its light off and starts again by itself later.
- **Charge to full once** goes to 100 % one time, then the limit comes back by itself.
- A status line shows the battery level, the charger and whether charging is paused.

### Safety
- Exiting or restarting KOReader, KOReader's own sleep, a crash and a reboot all switch charging back on.
- Amazon's thermal protection always wins: charging is never switched back on over a thermal cut.
- If the Qi receiver doesn't react, or the plugin can't set up its crash safety net, it doesn't pause and turns the limit off until KOReader restarts.

### Desk clock users
The [Desk clock](https://github.com/athrvk/deskclock.koplugin)'s charge limit moves into this plugin. On its first start this plugin takes over your old Desk clock setting.

### Install
Download `smartchargelimit.koplugin-v0.1.0.zip` below and unzip it into `koreader/plugins/`. Restart KOReader, then turn it on in **Settings › Device › Smart charge limit**.

Tested on a Kindle Paperwhite 5 Signature Edition (firmware 5.19.2, KOReader 2026.07) on USB and on a MagSafe stand.
