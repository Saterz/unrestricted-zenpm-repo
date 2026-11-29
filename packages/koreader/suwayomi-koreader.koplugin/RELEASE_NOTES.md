# v0.1.3 · 2026-11-26

## What's new

**The series screen now shows what a series is about.** The beginning of the description your Suwayomi server has flows around the cover: beside it under the title, then across the whole width below it. Tap it to read all of it.

<img src="https://raw.githubusercontent.com/sas-web/suwayomi-koreader/v0.1.3/docs/series.png" width="300" alt="The series screen with the summary flowing around the cover">

*(KOReader emulator, made-up series.)*

- The summary arrives with the chapter list, in the same request: no extra wait.
- What sources add after the story (associated names, trackers, related series), Markdown links and HTML are removed. A series without a description simply has no summary.
- To make room, the buttons moved to the bottom of the screen, and your progress (unread chapters, last chapter read, total) is now one line under them.

## Downloads

- **`suwayomi.koplugin-v0.1.3.zip`**: unzip it into KOReader's `plugins/` folder and restart KOReader. **To upgrade, copy the new files over your existing `suwayomi.koplugin` folder** (this release adds one file, `suwayomi_summary.lua`). Your settings are kept. If you use the VPN add-on, do not delete the old folder first: it holds the add-on's `suwayomi_vpn.lua`.
- **`suwayomi-vpn-addon-v0.1.3.zip`** (optional): the VPN add-on, unchanged since v0.1.2. It does not include `wireproxy`; its README explains where to get it.

## How well tested is it?

- On the author's **PocketBook InkPad X** (KOReader v2026.07.2): the new series screen was checked after updating.
- The new request and the description cleanup against a real **Suwayomi v2.4.2373** server (read-only): the descriptions of its 70 library series all come out clean, none empty.
- Unit tests (including 20 new ones for the cleanup) and the KOReader emulator against a fake server: short and very long titles, French with large chapter numbers, a short summary, a series without one, and taps.
- The wrapping around the cover relies on how KOReader's text box records where its lines start; it is the same in v2025.10 and v2026.07.2. **Not tried on other devices.** Bug reports are welcome.

See [CHANGELOG.md](https://github.com/sas-web/suwayomi-koreader/blob/main/CHANGELOG.md) for the details.

# v0.1.2 · 2026-11-13

## What's new

This release fixes the screen **freezing for 10 to 40 seconds, often when a new chapter starts**, with nothing on screen. It also fixes a crash.

**The cause** (found in a log from a real reading session): on PocketBook, waking the Wi-Fi up blocks the whole e-reader until the connection is made (4 to 17 s measured). The e-reader turns its Wi-Fi off again within two minutes, so this happened for almost every chapter. On top of that, a failed home test right after a wake-up could start the VPN tunnel, which froze the screen for 25 more seconds.

### Fixed or changed
- **The Wi-Fi is woken up far less often**: only when the chapters ready ahead run low, then the whole window is filled in one go. The default window grows from 3 to 6 chapters (`prefetch_ahead`). A message explains the wait before the call that blocks.
- **Background checks never start the VPN tunnel** and never wake the Wi-Fi up. Away from home the tunnel starts when you need it (library opening, or a failed series load or chapter download), with a message on screen, then stays up for the background prefetching.
- **Saving the reading progress** at the end of a chapter gives up after 3 s instead of 10 s when the Wi-Fi is half asleep. Pending progress no longer wakes the Wi-Fi up by itself.
- **A crash** when the library could not be loaded (seen when going back to the library after the last chapter of a series, right after the Wi-Fi woke up) is fixed.

### VPN add-on
- The **home network is recognised by its router** (address and hardware address read from the kernel, learned the first time the server is reached directly): never a tunnel at home, no useless home test elsewhere.
- The **cost of the tunnel is measured**: the network diagnostic and the log line written when the tunnel stops show how long it ran and the CPU time and memory it used.

## Downloads

- **`suwayomi.koplugin-v0.1.2.zip`**: unzip it into KOReader's `plugins/` folder and restart KOReader. To upgrade, replace the `suwayomi.koplugin` folder (your settings are kept).
- **`suwayomi-vpn-addon-v0.1.2.zip`** (optional): the VPN add-on. To upgrade it, copy its `suwayomi_vpn.lua` next to the plugin's `main.lua`. It does not include `wireproxy`; its README explains where to get it.

## How well tested is it?

- On the author's **PocketBook InkPad X** with a real server, from the logs of two reading sessions: the freeze fix (no Wi-Fi wake-up and no save time-out after the update), the router recognition, and the prefetching of 6 chapters through the VPN tunnel away from home. The tunnel used 4.8 s of CPU and 23 MB of memory over about 27 minutes.
- **Not yet run on the e-reader**: the crash fix and the corrected tunnel age (emulator and unit tests only), and the message shown before a Wi-Fi wake-up (no wake-up happened in the second log).
- Unit tests (prefetching, waiting for the server, VPN route choice, translations) and the KOReader emulator against a fake server. **Not tried on other devices.** Bug reports are welcome.

See [CHANGELOG.md](https://github.com/sas-web/suwayomi-koreader/blob/main/CHANGELOG.md) for the details.

# v0.1.1 · 2026-11-03

## What's new

- **Chapters the server does not have are now requested from it.** When you open a chapter that Suwayomi has not downloaded, the plugin asks the server to download it (the chapter jumps to the front of the server's queue, and the download manager is started if it was stopped), shows its progress, and opens the chapter when it is ready. Tap the message to cancel: the server carries on by itself.
- **The prefetcher does the same quietly** for the next chapters of the window: it asks the server for the missing ones in a single request, fetches the ones that are ready, and checks again every 30 seconds. It never wakes the Wi-Fi up just for that.
- A new line in the gear menu (and the `server_download` setting) turns this off. With it off, the plugin behaves as in v0.1.0.
- New unit tests for the waiting logic and the prefetching scenarios.

## Downloads

- **`suwayomi.koplugin-v0.1.1.zip`**: unzip it into KOReader's `plugins/` folder and restart KOReader. To upgrade from v0.1.0, replace the `suwayomi.koplugin` folder (your settings are kept).
- **`suwayomi-vpn-addon-v0.1.1.zip`** (optional): lets the e-reader reach your server away from home through WireGuard. Unchanged since v0.1.0. It does not include `wireproxy`; its README explains where to get it.

## How well tested is it?

- Developed and used on a **PocketBook InkPad X** (KOReader v2026.07.2) against Suwayomi v2.4.2366. This build, including the new feature, was tried there against a real server.
- It was also verified in the KOReader emulator against a fake server, and with the unit tests in `tests/`.
- It has **not been tried on other devices yet**: bug reports are welcome.

AGPL-3.0. `suwayomi_reader.lua` is adapted from [Rakuyomi](https://github.com/hanatsumi/rakuyomi) (AGPL-3.0).

# v0.1.0 · 2026-10-26

First public release of the Suwayomi plugin for KOReader: a cover mosaic of your library, one-tap resume, automatic chaining of chapters, background prefetching of the next chapters, and reading progress kept in sync with your Suwayomi server (and kept on the device while offline). English and French interface.

## Downloads

- **`suwayomi.koplugin-v0.1.0.zip`**: unzip it into KOReader's `plugins/` folder and restart KOReader. The first launch asks for your server address.
- **`suwayomi-vpn-addon-v0.1.0.zip`** (optional): lets the e-reader reach your server away from home through WireGuard. It does not include `wireproxy`; its README explains where to get it.

## How well tested is it?

- Developed on a **PocketBook InkPad X** (KOReader v2026.07.2) against Suwayomi v2.4.2366.
- **This exact build was verified in the KOReader emulator** against a fake server, and with the unit tests in `tests/`. It has **not been tried on other devices yet**: bug reports are welcome.

## Good to know

- The chapters must be downloaded on the Suwayomi server; the plugin only reads what the server already has.
- AGPL-3.0. `suwayomi_reader.lua` is adapted from [Rakuyomi](https://github.com/hanatsumi/rakuyomi) (AGPL-3.0).
