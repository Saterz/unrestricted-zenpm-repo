# Scheduled Light Control

Automatically sets frontlight brightness, warmth, and night mode according to the device's local time. The current slot is reapplied whenever KOReader resumes from sleep.

The interface follows KOReader's language: English by default and Simplified Chinese when KOReader is set to Chinese. See [README.zh-CN.md](README.zh-CN.md) for Chinese instructions.

## Installation

1. Extract `scheduledlightcontrol-koplugin.zip`.
2. Copy the extracted `scheduledlightcontrol.koplugin` folder to `koreader/plugins/` on the Kindle.
3. Restart KOReader.
4. Open **Settings → Screen → Scheduled Light Control**.

Do not copy the ZIP itself into `plugins/`; KOReader needs the `.koplugin` folder.

## Using and editing the schedule

Choose **Edit schedule**, then add as many time slots as you need or open an existing one. Time, brightness, and warmth use KOReader's native controls: use the up/down arrows for small adjustments or tap the centred value to enter it directly. Night mode is a checkbox.

- Time uses a 24-hour clock, for example `07:00`.
- Brightness and warmth each use a 0–24 scale. `24` is the device's full level for that setting.
- Saved slots are sorted automatically. The final slot remains active until the next day's first slot.

## Default schedule

| Start time | Brightness | Warmth | Night mode |
|---|---:|---:|---|
| 07:00 | 10 | 2 | Off |
| 18:00 | 18 | 10 | Off |
| 21:00 | 12 | 19 | Off |
| 23:00 | 6 | 24 | On |

On devices without a warm frontlight, the plugin skips warmth while still applying brightness and night mode.

