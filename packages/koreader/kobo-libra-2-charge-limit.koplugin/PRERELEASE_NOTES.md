# v2.2.0 · 2026-12-25

## Kobo Libra 2 Charge Limit v2.2.0

A persistent battery charge limiter for the Kobo Libra 2,
with support for both NickelMenu and KOReader.

Designed to help preserve long-term battery health by
automatically stopping charging at a configurable percentage.

### Features

- Persistent charging limit across restarts and charging sessions
- Configurable 70%, 80% and 90% limits through KOReader
- Automatic charging resumption 5% below the chosen limit
- Charging control during standby
- Temporary override to charge to 100%
- Automatic monitoring when a charger is connected
- Battery resting-state assessment
- Charging activity history and diagnostic reports
- Independent recovery watchdog
- No direct hardware register modifications

### What's new in v2.2

- 10-second stabilization period after charging is interrupted
- Improved charging activity messages
- Battery resting-state assessment using six consecutive
  low-current measurements
- Improved handling of delayed battery status updates

### Compatibility

Tested on:

- Kobo Libra 2 (N418)
- Firmware 4.38.23852
- ROHM BD71828 power management chip

Other hardware revisions remain unverified.

### Installation

| File | Purpose |
|---|---|
| KoboRoot.tgz | Required system service and NickelMenu integration |
| libracharge.koplugin.zip | Optional KOReader integration |
| SHA256SUMS | File integrity verification |

1. Connect your Kobo to your computer.
2. If using KOReader, extract the plugin folder into
   .adds/koreader/plugins/.
3. Copy KoboRoot.tgz into the .kobo/ directory without extracting it.
4. Safely eject your Kobo and allow it to restart.
5. Check hardware compatibility and enable your preferred limit.

See the README for detailed installation and removal instructions.

### Disclaimer

This is an experimental, independent community project.
Back up your device before installation. Use at your own risk.
Charging limits cannot be enforced while the device is fully
powered off.

### Acknowledgements

Inspired by the work of:

- [André Cheng](https://github.com/chengandre/ereader-charge-limit)
- [Clara BW Charge Limit](https://github.com/jopidovba-a11y/Charge-Limit-For-Kobo-Clara-BW-Koreader-Plugin)

Released under the MIT License.
