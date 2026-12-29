# v0.1.1 · 2026-12-19

KOweb bundles an independent Chromium 156.0.8078.149 ARMHF runtime for local browsing on a jailbroken Kindle.

This update names the KOReader menu entry and plugin display name **Web Browser**.

Install: extract `KOweb.koplugin-0.1.1.zip`, copy the entire `KOweb.koplugin` directory into `koreader/plugins/`, and restart KOReader. Open **Web Browser → Open a website…**.

Chromium rendered a local test page under QEMU. Testing on a physical Kindle is pending.

**Security:** Chromium uses `--no-sandbox` and `--single-process`, reducing browser isolation. Use trusted sites and avoid sensitive information.

SHA-256: `9b4398ef0d12e2e3f8671f1d539878ff157977060d4105f014aef920a9a21148`

# v0.1.0 · 2026-12-19

KOweb bundles an independent Chromium 156.0.8078.149 ARMHF runtime and a KOReader plugin for local browsing on a jailbroken Kindle.

Download `KOweb.koplugin-0.1.0.zip`, extract it, and copy the entire `KOweb.koplugin` directory into `koreader/plugins/`. Restart KOReader and open KOweb from the menu.

Chromium rendered a local test page under QEMU. A physical Kindle test has not yet been performed. `KOweb-QEMU.png` shows that emulated test, not a Kindle.

**Security:** Chromium is launched with `--no-sandbox` and `--single-process`, disabling the normal Chromium security sandbox and reducing browser isolation. Use trusted websites and avoid sensitive information.

SHA-256: `4273613756edd480eab9bb52120009f09b49f95c44608d527ea33611858e2b36`
