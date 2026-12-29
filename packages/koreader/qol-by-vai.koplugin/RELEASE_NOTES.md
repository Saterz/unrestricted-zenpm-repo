# v1.4.1 · 2026-12-12

Fixes "Can't write in the plugins folder" when updating. If you're on 1.4, install this by USB once (replace koreader/plugins/qol.koplugin), and updates will work over Wi-Fi from then on.

# v1.5 · 2026-12-12

## QoL by Vai 1.5

### Wi-Fi drop page
- **Cards fold up.** Every card can be folded to its title, so the page no longer scrolls forever. *Send books* and *On this device* start open; your browser remembers which ones you open.
- **Crop sleep screen images.** Adding an image opens a cropper with a frame shaped like your screen: drag to move, zoom with the slider or a pinch, rotate, and choose *Fill screen* or *Fit whole image*. QoL saves it at exactly your screen's size (1072×1448 on a Paperwhite 3), in grayscale if you like, which is what the e-ink screen shows anyway and makes the file smaller. *Use as is* keeps the original, and images already on the reader have a *Crop* button.
- **Sleep screen settings.** The Sleep screen card now has KOReader's image settings: background fill (black, white or none), *Fit to screen*, *Stretch to fill* or *Crop to fill*, *rotate for the best fit*, and *random* or *in order*. They're KOReader's own settings, so they change on the reader too.
- **Wallpapers for SimpleUI and ZenOS.** The Sleep screen card has a second tab for your home screen wallpapers. They go to the UI plugin's own wallpaper folder (SimpleUI: `settings/simpleui/sui_wallpapers`, ZenOS: `resources/wallpapers`), never the sleep screen folder, so they don't turn up in the sleep screen slideshow. Named wall_001, wall_002… (the prefix can be turned off), cropped like sleep screen images, and only in the formats your UI can show. *To wallpapers* / *To sleep screen* moves an image between the two. Without SimpleUI or ZenOS the tab doesn't appear.
- **Numbered names.** Tick *number new images* and new images are saved as 001, 002…, with an optional prefix (type `wall_` for wall_001, wall_002…). *Renumber all* renames the ones already there, keeping their order, and ↑ ↓ on each image changes it. Handy with *in order*.
- **Fonts card tells you more.** It shows the folder your fonts are saved in, and if KOReader has restarted but didn't load a font, that font is listed under *Not loaded by KOReader* instead of waiting forever.
- **Download fonts from the reader.** Every font family in the Fonts card has a *Download* button: the font file, or a zip when the family has several files. Only fonts KOReader itself has found can be downloaded.

### Install / update
From 1.4: QoL tab → Updates → Check for updates. Or replace the `qol.koplugin` folder in `koreader/plugins/` with the one from the zip below and restart KOReader. Your settings are kept.

# v1.4 · 2026-12-12

## QoL by Vai 1.4

### New: sleep screen images over Wi-Fi
The Wi-Fi drop page has a new **Sleep screen** card for the images KOReader shows when the reader sleeps ("Show random image from folder on sleep screen").

- **Add images from your phone or computer**, and download or delete the ones already there. Thumbnails show what's in the folder.
- **Uses your folder on every device.** It's the folder you chose in KOReader under Sleep screen → Custom images → Choose random image folder, whether that's on a Kindle, a Kobo or a phone.
- **No folder yet?** Tap *Create a sleep screen folder* and QoL makes one inside the KOReader folder. Tap *Show these on the sleep screen* to switch the sleep screen to random images. QoL only changes these settings when you tap these buttons.
- **Tells you the best size.** The card shows your screen's resolution (1072×1448 on a Paperwhite 3).
- Accepts the image types KOReader can show: JPG, PNG, GIF, WebP, SVG and TIFF, up to 50 MB each. KOReader picks from up to 256 images, and the card tells you if you have more.

As with books, the page can't reach anything outside that folder, and SVG images are opened with scripts blocked.

### New: fonts over Wi-Fi
The Wi-Fi drop page has a new **Fonts** card.

- **See every font on the reader**, grouped by family with its styles: fonts you added, the reader's own fonts, and the ones KOReader ships with (folded away).
- **Get fonts from Google Fonts.** Tap *Get fonts from Google Fonts*, pick a font, tap *Get font → Download all*, and add the zip on the card. Works offline too, with any .ttf, .otf or font zip you have.
- **Clean font menu.** From Google zips, QoL keeps Regular, Italic, Bold and Bold Italic, which show up as one entry in KOReader's font menu. Tick *keep all weights* if you want Light, Medium, Black and the rest. License files and variable-font files are skipped.
- **Restart from the page.** New fonts show up after KOReader restarts; *Restart KOReader* asks on the reader.
- Fonts you add go into their own folder (`fonts/qol`) and can be deleted again. KOReader's and the device's fonts can't be touched.

### New: updates over Wi-Fi
- **QoL tab → Updates → Check for updates** shows what's new and installs the latest release over Wi-Fi.
- **Only two versions are kept**: the one you run and the one before it. *Go back to x.y* swaps them.
- **Safe to interrupt.** The download must match GitHub's size and SHA-256 checksum and contain a QoL plugin, or nothing changes. If installing stops part-way, the running version and the backup are put back.
- **Optional daily check** (on by default): only when Wi-Fi is already on, at most once a day, and it never installs without asking.
- **Install from the drop page**: drop a QoL release zip on the new *QoL by Vai* card to install it, handy for testing a build.

### Install / update
Replace the `qol.koplugin` folder in `koreader/plugins/` with the one from the zip below and restart KOReader. Your settings are kept. From now on, updates can come over Wi-Fi (QoL tab → Updates).

If you're updating by copying files, delete the old `zenos.lua` from the folder (it's no longer used).

# v1.3.1 · 2026-12-09

## QoL by Vai 1.3.1
 
### Fixed
- **"Exit for USB" didn't exit with ZenOS.** ZenOS's Home stayed open, so KOReader kept running and the Kindle never became a USB drive until you replugged. QoL now exits the way ZenOS's own Exit button does (closing its screens first). As a safety net with any UI plugin, if KOReader is still running 2 seconds after "Exit for USB", QoL makes it quit.
 
### Removed
- **The ZenOS Home widget.** Its taps didn't reach it reliably on real devices. Use the Controls or Launcher button instead (see "Using with ZenOS" in the README).
 
### Install / update
Replace the `qol.koplugin` folder in `koreader/plugins/` with the one from the zip below and restart KOReader. Your settings are kept. If you're updating by copying files, delete the old `zenos.lua` from the folder (it's no longer used).

# v1.3 · 2026-12-09

## QoL by Vai 1.3

### For everyone
- **Fixed: no QR code button when Wi-Fi had only just come on.** The Wi-Fi drop window appeared before the reader had its address. It now says it's getting the address and redraws with the address and QR button as soon as it arrives.
- **Three new actions**, for gestures, SimpleUI quick actions and ZenOS buttons:
  - **QoL: Open QoL menu**: opens KOReader's menu straight at the QoL tab, from anywhere, even while reading.
  - **QoL: Automatic Wi-Fi on/off**: switches it and briefly says which.
  - **QoL: Screenshots**: opens the screenshot list.

### SimpleUI, Project: Title and plain KOReader
Your QoL tab stays where it is, in KOReader's top menu. What 1.3 adds for you is faster ways to get there:

- **On a gesture:** Settings (gear) → Taps and gestures → Gesture manager → pick a gesture (for example a two-finger swipe up or a corner tap) → General → **QoL: Open QoL menu**. One swipe opens the QoL tab, no need to open the top menu and switch tabs.
- **As a SimpleUI quick action:** add **QoL: Open QoL menu** or **QoL: Wi-Fi drop** to SimpleUI's quick actions for one-tap access from its home screen.
- **Wi-Fi drop on a gesture:** assign **QoL: Wi-Fi drop** the same way to start sending books with one swipe.

Nothing else changes for you. The ZenOS parts below only switch on when ZenOS is installed.

### ZenOS
ZenOS hides KOReader's top menu, so 1.3 makes QoL easy to reach there:

- **Controls and Launcher.** QoL now shows up as **QoL by Vai** under *Add → Plugin Menu* in Zen Settings → Interface → Controls and → Launcher, with its heart icon. See "Using with ZenOS" in the README for the steps.
- **New Wi-Fi drop icon.** A heart with Wi-Fi bars, used automatically when you add *QoL: Wi-Fi drop* as a Controls or Launcher button.
- **Home widget.** Turn on **QoL by Vai** under Zen Settings → Home → Widgets. It shows what QoL is doing right now (e.g. "Wi-Fi drop running · Wi-Fi off in 2 min") and opens the QoL menu when tapped.

### Install / update
Replace the `qol.koplugin` folder in `koreader/plugins/` with the one from the zip below and restart KOReader. Your settings are kept.
