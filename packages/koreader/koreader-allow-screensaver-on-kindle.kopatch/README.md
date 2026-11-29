# KOReader: Allow Screensaver on Kindle

User patch that forces the screensaver (sleep screen / cover image) to engage on Kindle devices where it does not trigger by default.

## What it does

- Overrides `Device.supportsScreensaver` to always return `true`
- Re-initialises the device wakeup manager (`powerd:initWakeupMgr()`) so the screensaver engages on suspend

## Install

1. Copy `2-AllowScreensaverOnKindle.lua` into `koreader/settings/patches/` on the device
2. Restart KOReader, then enable it via **Tools → Patches**
3. The `2-` filename prefix controls where the toggle appears in the Patches menu
