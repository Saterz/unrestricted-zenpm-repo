# Sleep screen cover for KOReader

A [KOReader](https://github.com/koreader/koreader) plugin that lets you use **any image inside a book as its sleep screen cover**, book by book.

It is made for omnibus editions: the file has one cover for the whole collection, but each book inside has its own cover page. With this plugin, the sleep screen can show the cover of the one you are reading.

## Usage

1. In the book, **long-press the image** to open it in KOReader's image viewer, as usual.
2. **Long-press the opened image** until the menu appears.
3. Tap **Use as sleep screen cover**.

If KOReader isn't set to show book covers on the sleep screen, the plugin offers to turn that on.

To go back, choose **Restore original cover** in the same menu, or use **Settings (gear icon) → Screen → Sleep screen → Sleep screen cover → Restore original cover**. In a book, that menu entry applies to the open book; in the library, it applies to the last book you read. It is greyed out when that book has no custom cover.

Good to know:

- The image is saved as KOReader's own *custom cover* for the book, so it is also used wherever custom covers are, such as the library and Simple UI. The book file is not modified.
- The choice is stored on the device, with the book's KOReader settings. Set it on each device you read on.
- To move around a zoomed-in image, drag without holding first: a long-press opens the menu.
- The plugin needs a touchscreen.

## Installation

> **Install from the latest release, not from _Code → Download ZIP_.** The repository download extracts to a folder named `sleepscreencover.koplugin-main`, which KOReader does not recognise as a plugin.

1. Open the [latest release](https://github.com/KevinCamacho/sleepscreencover.koplugin/releases/latest) page.
2. Under **Assets**, download **`sleepscreencover.koplugin.zip`** (ignore *Source code*).
3. Extract the ZIP on your computer. You should get a folder named exactly `sleepscreencover.koplugin`, with `main.lua` and `_meta.lua` directly inside.
4. Connect your device to your computer and copy that folder to the `plugins` folder of KOReader:
   - Kindle: `/koreader/plugins`
   - Kobo: `/.adds/koreader/plugins`
   - Android: `/koreader/plugins`
5. Eject the device and restart KOReader.

If **Sleep screen cover** does not show up under **Settings (gear icon) → Screen → Sleep screen**, check that the folder is not nested (`plugins/sleepscreencover.koplugin/sleepscreencover.koplugin`).

## Updates

The plugin updates itself, so you only need to install it by hand once. When Wi-Fi is on, it checks this repository at most once a day, installs any new release, and tells you to restart KOReader. It never turns Wi-Fi on by itself.

In **Settings (gear icon) → Screen → Sleep screen → Sleep screen cover** you can:

- tap **Update now** to check right away and install the new version if there is one, without waiting for the daily check;
- untick **Install updates automatically** to only update when you ask.

Updates do not affect the covers you have chosen.

## If a KOReader update breaks the plugin

The plugin is built to step aside. If it does not find what it needs in KOReader, it turns itself off: the image viewer and the sleep screen work as they normally do, and the menu shows *Not compatible with this KOReader version*. Updates still work in that state, so a fixed version can install itself.

Covers you have already chosen are a KOReader feature, and should keep showing even without the plugin.

Tested with KOReader v2026.07.2 and Simple UI v3.2.1, in KOReader's desktop build. Please [open an issue](https://github.com/KevinCamacho/sleepscreencover.koplugin/issues) if something does not work on your device.

## Development

The tests run the plugin inside a real KOReader, next to Simple UI (macOS only):

```bash
tests/setup.sh # downloads KOReader and Simple UI into tests/.cache
tests/run.sh
```

See [CLAUDE.md](CLAUDE.md) for how the plugin is organised, and how to test against other versions and plugins.

### Making a release

Change `version` in `_meta.lua`, commit, then push a matching tag:

```bash
git tag v1.0.1 && git push origin main v1.0.1
```

GitHub Actions builds the ZIP and publishes the release, which devices then pick up.

## License

[AGPL-3.0](LICENSE), like KOReader.
