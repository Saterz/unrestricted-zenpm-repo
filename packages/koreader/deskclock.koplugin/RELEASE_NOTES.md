# v1.16.0 · 2027-01-02

**New face: Classic Big,** for reading the clock from across the room. It is Classic with the time as wide as the screen allows and the date twice the size. Made by @minhnpham ([#11](https://github.com/athrvk/deskclock.koplugin/pull/11)), thank you!

![Classic, and Classic Big beside it](https://raw.githubusercontent.com/athrvk/deskclock.koplugin/v1.16.0/docs/classic-big.png)

- **Where to find it:** right after Classic, in the face menu under *Digits* or with `‹ face ›` on the clock.
- **In your day's plan,** its name is `classic-big`.
- **The other 24 faces are unchanged.**

**Testing:** @minhnpham tried the face on a Kindle 8th gen (firmware 5.13.3). This release was checked with the plugin's tests and in the KOReader emulator, not yet on a Kindle.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

# v1.15.1 · 2027-01-02

**Syncing by hand no longer uses up the day's 24 checks.** The limit is there to save battery, and now it covers only the checks the clock makes by itself. Tap **Sync** as often as you like: the planned checks still come.

- **Sync also works after the 24 are used up.** Before, the button disappeared until the next day. The strip now says *next check tomorrow*, and you can still sync by hand.
- **The other limits are the same:** one check a day below 15 % battery, without the Sync button on the clock, and none by itself during Quiet at night.

**Testing:** checked with the plugin's tests on a PC, not yet on a Kindle.

Install: update from Storefront or the AppStore plugin, or unzip into `koreader/plugins/`, replacing the old `deskclock.koplugin` folder, and restart KOReader.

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
