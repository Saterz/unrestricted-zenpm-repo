# Bigme Read standby

This bundle targets the original Allwinner Bigme Read with Android 8.1 (API 27) and stock `com.xrz.standby` 1.3.7. The KOReader plugin publishes a PNG to the shared file that Bigme opens on standby. Bigme handles sleep, wake and frontlight restoration.

## Upgrade to v0.1.10

Close KOReader, replace the entire `bigmereadstandby.koplugin` folder and reopen a book. Your saved power-state guard and image settings carry over.

## Full screen refresh on lock

Enable **Bigme Read standby → Full screen refresh on lock** to request one GC16 refresh of the visible standby overlay. The setting defaults to off. It works independently of **Publish standby image** and **Guard using Android power state**. You can keep Bigme Read Refresh installed for reading gestures, but this feature works on its own.

While KOReader is active, the option checks Android's interactive state every two seconds. Once the device becomes non-interactive, it waits one second for Bigme to draw the image, checks again, then calls `getWindow().forceGlobalRefresh(true)` directly. This avoids redrawing the book beneath the overlay. The delay is based on the supplied standby trace, where the first image commit took about 0.4 seconds and screen-off arrived after about nine seconds. The firmware provides no image-ready callback here.

Expect a flash roughly one to three seconds after lock if KOReader is running in the foreground. An ordinary app switch while Android is interactive should produce no flash. Resuming or disabling the option cancels a pending refresh. The checks use KOReader's scheduler and stop on pause after any pending lock check. They use no wake lock or helper app. Battery impact and panel timing still need testing on the reader.

To compare, lock the device on the same book page with this option off and then on. Check for less ghosting over the cover. With ADB connected, run `adb logcat -s 'KOReader:*' 'sunxihwc_eink:*'` and look for `Bigme Read standby: requested GC16 on lock`. This confirms that the Java call returned successfully. Verify the panel flash visually.

## Image rendering

Open **Bigme Read standby** to adjust the published image. Changes take effect immediately when publishing is enabled. The plugin keeps the current random image when possible so you can compare settings. The source file stays intact.

- **Render cover in grayscale** defaults to on, preserving the previous rendering. Turn it off to retain colors supplied by KOReader. The original Bigme Read panel displays shades of gray even when the PNG contains color.
- **Dithering** defaults to off. Enable it to open **Dithering settings**. The plugin processes the scaled cover or custom image before drawing statistics and text.
- **Floyd–Steinberg** spreads rounding error into nearby pixels. **Bayer (4×4)** uses a repeating grid. Both target 16 levels per channel.
- **Strength** blends the dithered image with the original at 25%, 50%, 75% or 100%. The default is 100%. Disable dithering for the original tones.

## Implementation plan

1. Use KOReader's existing cover, progress, statistics and image APIs to render a 758×1024 portrait image. Offer book covers, covers with reading stats, a single local file, a generated file and a random image from a local folder. **Fill screen** center-crops every image source to the screen edges. With a book cover and stats, it places the stats on an inset card over the cover. Turn the option off to fit the image with white or black margins.
2. Read the selected source on demand and write a complete PNG to a temporary file in `Pictures`. Check the PNG before atomically replacing `standy.png`. Keep the prior image on failure. Stock reads the path anew on every standby, with both caches disabled. Publish on book open and progress changes, and refresh a selected file on resume or **Publish now**. Random mode picks a new image on entering the reader, changing the source, or **Publish now**. It holds that choice across ordinary suspend and wake.
3. **Guard using Android power state** checks Android's [PowerManager.isInteractive()](https://developer.android.com/reference/android/os/PowerManager#isInteractive()) when a gesture arrives. KOReader drops gestures while Android reports a non-interactive state. Failed queries leave gestures available. This option works without ADB or an additional permission.

## Permissions and limits

- KOReader needs its ordinary Android 8.1 shared-storage access to read images and write `Pictures/standy.png`. The stock alias is `/mnt/sdcard/Pictures/standy.png`. On the primary user it normally points to `/storage/emulated/0/Pictures/standy.png`.
- Physical Power, cover close and timeout use the last published image. Select **Publish now** to refresh it immediately before sleep. The guard filters gestures inside KOReader. System gestures and hardware touch cutoff follow firmware behavior.
- The stock picture may remain from the last open book when KOReader goes to its file browser or another app. Disable publishing and restore the old image if you prefer the stock screen outside reading. Unreadable sources and missing or invalid images preserve the prior PNG. Stats mode shows progress and uses time-read and remaining estimates only when KOReader's Statistics plugin has recorded data. Portrait geometry, storage aliasing, rapid wake and actual deep suspend still need verification on the e-reader.
- Applying a new stock image or reapplying Default in the stock app can delete the override. Do that before enabling the plugin. Choose stock **Default** before enablement for a clean image without the stock signature. Use one writer for `standy.png` at a time.

## Install and use

1. In the stock standby settings, choose the desired original configuration. Use **Default** if you want to hide the stock signature when the override is active. If you already have `/mnt/sdcard/Pictures/standy.png`, keep a separate copy before changing stock settings. The plugin also saves the file it first replaces as `Pictures/.bigmeread-standby-original`.
2. Close KOReader. Copy `bigmereadstandby.koplugin` into the active `koreader/plugins/` directory, typically `/storage/emulated/0/koreader/plugins/`. Open KOReader, open a book and find **Bigme Read standby** in its menu. Pick a source and turn on **Publish standby image**. Enable **Fill screen** if you want the image to extend to all four edges. Use **Publish now** to check writes. For a selected file or folder, long-press its name in KOReader's picker.
3. Enable **Guard using Android power state** to block gestures during the standby transition. Press Power to sleep and wake.
4. To consume an existing KOReader exporter, set **Generated image** to its output, such as `/storage/emulated/0/cover.jpg`. The plugin opens the file fresh at preparation time. For a plugin-free, ordinary-button-only setup, an external exporter that atomically replaces its output can write `Pictures/standy.png` directly. Keep this bundle's publishing disabled in that setup.

### Local checks

Run the filesystem tests with LuaJIT and LuaFileSystem, then run the mocked KOReader lifecycle tests from this directory.

```sh
standby_test_dir=$(mktemp -d)
luajit tests/publisher_test.lua "$standby_test_dir"
luajit tests/plugin_test.lua
luajit tests/guard_bridge_test.lua
luajit tests/power_guard_test.lua
```

These tests cover publication, the plugin menu and lifecycle, lock and wake timing, JNI exception cleanup and gesture filtering.

## Device validation

Run the first two checks before enabling the guard. Use distinct test images marked A and B to make stale output apparent. Record the device build fingerprint and the original settings if comparing against these firmware captures.

| Check | Expected observation |
| --- | --- |
| Storage and replacement | The two aliases name the same primary-user file. Two atomic publishes of A and B at that path show A and then B after separate Power cycles, without restarting the stock app. |
| Sources and failures | Test cover, stats with and without reading history, PNG/JPEG/WebP, fit, crop, a random folder, a changed generated image, and a missing or corrupt image. The last valid frame survives a failed write. Test a new book and a progress change. |
| Android power state | Enable the option and press Power. Try taps and swipes during the nine-second transition. Verify that the page stays put and gestures work after wake. |
| Panel and frontlight | Watch for a complete image and check both warm and cool light levels before and after sleep and wake. Test landscape KOReader with the portrait standby output. |
| Hardware suspend | Capture `adb logcat -v threadtime -s PowerManagerService XrzNotifier POWERHINT` on device. Compare mode-2 transitions against stock. If the device exposes read-only suspend counters or kernel logs, compare them before and after a long unplugged cycle. Use unplugged battery and resume behavior to check for regressions. Screen-off broadcasts and `dumpsys power` alone cannot establish kernel suspend residency. |
| Process and persistence | If Android reclaims KOReader, confirm its normal last-book restore opens at the saved location. Relaunch the reader and check settings persistence. |

## Rollback

1. Turn off **Full screen refresh on lock**, **Guard using Android power state** and **Publish standby image** and exit KOReader. Remove the plugin directory if desired. Disable any other exporter writing the same file.
2. If a prior image existed, copy the saved original back to `Pictures/standy.png`. Otherwise remove the bundle's `Pictures/standy.png` to restore the stock style. If you changed the stock style before installation, reselect the original style. Check the next hardware standby cycle.

## References and attribution

- [EinkStandby by joemk88](https://github.com/joemk88/EinkStandby/tree/d7e29b468fb55bfab76c95e0a2854611f2e87c14), MIT. Its provider and fresh-image handling informed the investigation.
- [koreader-coverprogress by joemk88](https://github.com/joemk88/koreader-coverprogress/tree/9c3e73b4141b35d91ba23c03a1a5ccd3269e2522), whose README states MIT and credits KOReader's built-in `coverimage`. It can supply an externally rendered cover image. This bundle calls KOReader's built-in APIs directly.
- [Customisable Sleep Screen by pxlflux](https://github.com/pxlflux/customisablesleepscreen.koplugin/tree/feb29ac02bbafeac32ccc9ceb471869c233ea253), AGPL-3.0. It writes its export in place, so use a separate output file as the **Generated image** source if your KOReader build supports the exporter.
- [KOReader](https://github.com/koreader/koreader) supplies the cover, rendering and statistics APIs. The bundle contains original implementation code. External producers retain their original code, assets, attribution and licenses.
