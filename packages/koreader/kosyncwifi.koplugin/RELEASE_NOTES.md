# v0.2.1 · 2026-10-26

## Fix: another device's newer progress was not offered on open

When a book opens, KOReader restores the reading position before the plugin is ready, and that restore fires the same event as a page turn. The plugin counted it as reading "just now" and told KOSync so; KOSync's open pull then took another device's newer push for older and, with backward sync disabled (the default), showed nothing. A manual pull still moved the book. The same false turn could let a close or standby right after opening push the stale position over the other device's newer one.

A page turn is now a change of reading position, and nothing counts before the book is ready. The re-pagination when a large EPUB finishes rendering in the background is ignored for the same reason. Present since 0.1.4 on every device; worth installing on all of them.

Tested on a PocketBook Era Lite: opening a book read further on a Kobo now shows KOSync's forward prompt. 81 harness scenarios.

**Install:** unzip `kosyncwifi.koplugin.zip` into `koreader/plugins/` (Kobo: `.adds/koreader/plugins/`, PocketBook: `applications/koreader/plugins/`) and restart KOReader. SHA-256 in the `.sha256` file.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

# v0.2.0 · 2026-10-25

## PocketBook support

On PocketBook the firmware decides when the device sleeps or powers off and KOReader cannot hold it, so nothing was pushed at sleep before. Now the sync runs right inside the event, blocking: the position goes into KOSync's offline queue first, Wi-Fi comes up, the queue is sent (server asked first, as always), Wi-Fi goes down. The firmware draws its sleep screen only once that is done.

- **Standby** (power button): the push runs before the device sleeps, about 5 s on an Era Lite. Inkview's connect call gives up while the device is going to sleep, but the firmware joins the known network by itself a moment later; if it has not after 4 s, the plugin asks the firmware's own `netagent` to connect (10 s in all). The "Progress pushed at HH:MM" notice is shown on wake-up instead of on the sleep screen.
- **Power off / Exit from KOReader's menu** (main tab → Exit): the same push runs before KOReader quits, governed by the *close* toggle.
- **Power off with the button does not sync**: the firmware stops KOReader without telling it (its exit event never reaches KOReader's raw input mode). Put the device in standby first, or use KOReader's menu. The position is sent at the next open or wake-up at the latest.
- Open, close and wake-up work as before, through KOReader's normal connection; *Connect silently* has no effect on PocketBook.

## All devices

- A sleep or a close with nothing read since the server last had the book's position starts no Wi-Fi at all.

Tested on a PocketBook Era Lite (KOReader v2026.07.1) and unchanged on the Kobo Clara BW. 79 harness scenarios.

**Install:** unzip `kosyncwifi.koplugin.zip` into `koreader/plugins/` (PocketBook: `applications/koreader/plugins/`) and restart KOReader. SHA-256 in the `.sha256` file.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

# v0.1.10 · 2026-10-21

Progress sync on MTK Kobos (Clara BW, Clara Colour, Libra Colour) right after a reboot.

- On a boot where Kobo's own software never used Wi-Fi or Bluetooth, KOReader's Wi-Fi script crashes and reboots the device: it relies on Kobo's software having started the radio first. Before its first sync on such a boot the plugin now starts the radio itself, the way Kobo's software does (driver, chip loader, firmware daemon, chip handshake), then connects as usual. KOReader pauses for about 5 s while that runs, with a small box at the bottom; it happens once per boot. Each step has a time limit; if one fails, the sync is skipped ("radio did not start") and a position from closing a book stays queued.
- The plugin never touches the radio while something else is working on it: KOReader's Wi-Fi scripts, MediaTek's chip loader, Kobo's Bluetooth service, or [kobo.koplugin](https://github.com/glaucon1984/kobo.koplugin) (my fork's 0.4.1-touch.9 or later) starting it for Bluetooth, e.g. with *Enable on startup*. It waits for them and uses what they leave.
- A sync that only waited and then gave up no longer runs KOReader's Wi-Fi-off script.
- Turning Wi-Fi on from KOReader's own menu on such a boot still crashes the device; that is KOReader's script, not something a plugin can change. The plugin only covers its own syncs.

Tested on a Kobo Clara BW with KOReader v2026.07.2 and kobo.koplugin 0.4.1-touch.12, with *Enable on startup* on and off.

Install as before: unzip `kosyncwifi.koplugin.zip` into `koreader/plugins/` and restart KOReader. SHA-256 in `kosyncwifi.koplugin.zip.sha256`.

# v0.1.9 · 2026-10-15

The pop-up after closing a book names the book.

- When a book is closed while online, its position is pushed and the pop-up is drawn half a second later, above the file manager. If the next book is opened right away, that pop-up only appears once the new document has loaded, so a bare "Progress pushed." looked like a push of the new book. It now reads "Progress pushed: <title>."

Install as before: unzip `kosyncwifi.koplugin.zip` into `koreader/plugins/` and restart KOReader. SHA-256 in `kosyncwifi.koplugin.zip.sha256`.

# v0.1.8 · 2026-10-15

Queued sends now say which book they belong to.

- A position queued when a book was closed offline is sent the next time Wi-Fi comes up, often while the next book is being opened. The pop-up used to say only "Progress pushed.", which looked like a push of the book just opened. It now reads "Progress pushed: <title> (queued).", and the menu's status line names the book too.

Install as before: unzip `kosyncwifi.koplugin.zip` into `koreader/plugins/` and restart KOReader. SHA-256 in `kosyncwifi.koplugin.zip.sha256`.
