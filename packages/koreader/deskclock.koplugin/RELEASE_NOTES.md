# v1.13.1 · 2026-12-29

**Switching the plugin off in Plugin management now works right away.** A running clock closes, none starts by itself any more, and the power button is KOReader's again. Before, that took a restart of KOReader.

Tested on a PC with a simulated Kindle, not yet on a real one.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

# v1.13.0 · 2026-12-19

**Use as lock screen** now covers the power button on Kindle. Press power and the desk clock shows instead of the screensaver, and it keeps the time updated. Press power again to go straight back to your page.

- **It works at any moment:** right after it appears, after a tap, or minutes later.
- **The cover still gives a full sleep.** Open it and you're back on your page.
- **Chargers and Qi stands don't close it.** Placing the Kindle on a stand lets the clock sleep on.
- **Reminders and timers:** a waiting reminder shows on the first press, and a running timer keeps the clock open.
- **Battery:** about 3 % a day while the clock shows. With *Deep sleep between minutes* off, the power button gives KOReader's normal sleep instead.

Install: unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

# v1.12.0 · 2026-12-17

**The date and AM/PM are readable from your desk**
- On most faces the date and AM/PM were 2–3 mm tall, and smaller still in landscape. Now they are 1.5–2× bigger, solid black, and the same size both ways up.
- AM/PM sits next to the time instead of at the end of the date line.
- Things that read wrong are fixed:
  - Poster now says "MINUTES PAST NINE · PM".
  - Quiet's 12 o'clock is one bar, not "II".
  - Calligraphy's stray dots are gone.
  - Lanky's date is one stack.
- Typewriter shows a big current time. Classic is bigger in landscape. The timer reads "FOCUS · PAUSED".
- Every face got a pass. [See all faces](https://github.com/athrvk/deskclock.koplugin/blob/main/docs/faces.md).

**Funhouse is removed:** it was too slow to draw. 24 faces now. If Funhouse was your face, the clock picks another.

**Not yet tried on a Kindle.** It passes the tests and every minute of 3 days on every face, and it was checked in the KOReader emulator.

# v1.11.0 · 2026-12-17

**One server entry, sideways or upright** (optional)
- Before, an upright screen needed a second entry on the server. Now one entry can do both: add `"turn": 0` to `deskclock-account.json`.
- The server must draw without rotation: on trmnl.com a `byod_custom` device with a custom size, elsewhere a device model with rotation 0. When you turn the Kindle, change that size on the server (an assistant can do it). The setup page has the steps.
- Without the line nothing changes, and `upright_key` works as before.

**Not yet tried on a Kindle or on trmnl.com.** It passes the tests and was checked in the KOReader emulator.

# v1.10.0 · 2026-12-15

**Upright screens** (Kindle only)
- Stand the Kindle upright and your TRMNL screen and the book cover follow: the clock sits on top (or at the bottom) instead of at the side.
- The server needs a second entry for the upright screen, with its own key. The account file takes it as `upright_key`; without it, upright behaves as before. The README shows how to set it up.
- The clock keeps one picture and one saved cover page for each way up, and fetches only the one it needs.

**2x2 grids**
- The clock's box can now be a half or a quarter of the screen, so TRMNL's 2x2 layout works with the clock in any quarter, sideways or upright.
- The box must be at least 40 % of the screen each way and not more than about 2.3 times as long as wide. Other shapes still show the plain clock.
- The date line now fits a low box.

Tested on a Kindle Paperwhite Signature Edition (11th gen) with KOReader v2026.07.1 and a self-hosted TRMNL server (LaraPaper). trmnl.com itself hasn't been tried yet.
