# v1.15.0 · 2027-01-01

**A Kindle that stands upright can now get its own TRMNL screen from the menu.** Open *TRMNL › Advanced › Upright screen*. The clock connects a second device on the same server, and from then on it asks for that one whenever it stands upright, and for the first one on its side. Until now this needed a hand-edited account file.

- **The clock decides which way up.** Nothing has to be switched on the server when you turn the Kindle.
- **On the server,** set the new device to draw upright (taller than wide) and give it its screens. On trmnl.com a second device needs its own licence; the one-device way (`"turn": 0`) still works there.
- **Tap the item again to remove it.** The device stays on the server.

**A day list from an old server no longer fails in silence.** If you connect the clock to a different server and your Plugin ID pointed at the old one, the clock drops it and tells you to set it again, instead of saying at every check that the list didn't come. The same server written differently (http or https, capitals) keeps it.

**Testing:** checked with the plugin's tests and in the KOReader emulator (the menu and its messages). Connecting an upright screen has not yet been tried on a Kindle or against a real server; if your server refuses the second device, please open an issue.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

# v1.14.0 · 2027-01-01

**Any clock face can now show the battery,** drawn to match that face: hand-drawn on Handwritten, ten squares on Day Grid, chalk on Chalkboard. Turn it on with *Look › Show the battery*. It is off by default and works on every device. ([#9](https://github.com/athrvk/deskclock.koplugin/issues/9))

![Every face with the battery](https://raw.githubusercontent.com/athrvk/deskclock.koplugin/v1.14.0/docs/faces-battery.png)

- **It follows your font.** Pick another font, and the battery takes its size and line weight from it.
- **A lightning bolt means it is charging.**

**Better on other Kindles,** thanks to @minhnpham ([#10](https://github.com/athrvk/deskclock.koplugin/pull/10)):
- **Deep sleep works where the wake-up alarm starts switched off,** as on the Kindle 8th gen. There the clock stayed awake at about 24 mA; with the fix it measured about 3 to 4 mA.
- **The battery is found on other models,** so the battery log and the low-battery rules work there too.

**Testing:** the two Kindle fixes were tested by @minhnpham on a Kindle 8th gen (firmware 5.13.3). The battery on the faces was checked in the KOReader emulator, not yet on a Kindle.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

# v1.13.3 · 2027-01-01

**Your TRMNL server can now see which version of the clock you run.** The clock tells the server its version when it connects and each time it asks for a picture, so the device page shows it (on Terminus, "Firmware Version") instead of "None". Nothing else changes.

Tested on a PC against Terminus 0.91 and LaraPaper 0.51, not yet on a real Kindle and not on trmnl.com.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

# v1.13.2 · 2026-12-31

**Less battery used while your TRMNL server is away.** After four failed checks in a row, the clock leaves about 3 hours between them instead of trying (and trying again) every hour. As soon as one works, or you tap **Sync** and it works, it goes on as planned. So after a longer time away, your screen can take up to about 3 hours to come back by itself.

**Honest battery figures.** The clock uses about 4 % a day, or about 5 % with TRMNL checks, measured over two weeks on a Paperwhite 5. The help text and v1.13.0's notes said 3 %, which was too low.

Tested on a PC with a simulated Kindle, not yet on a real one.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

# v1.13.1 · 2026-12-29

**Switching the plugin off in Plugin management now works right away.** A running clock closes, none starts by itself any more, and the power button is KOReader's again. Before, that took a restart of KOReader.

Tested on a PC with a simulated Kindle, not yet on a real one.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.
