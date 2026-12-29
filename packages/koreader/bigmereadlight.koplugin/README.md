# Bigme Read Light for KOReader

This plugin is based on [`bigmelight.koplugin`](https://github.com/right9code/bigmelight.koplugin). Since Bigme Read 6 runs android 8.1 with selinux in permissive mode, this plugin, unlike the original, does not require root access

This port adds independent cool and warm frontlight controls to KOReader on the Bigme Read running Android 8.1. KOReader talks directly to the stock frontlight driver from its regular app account.

1. Copy the `bigmereadlight.koplugin` folder into KOReader's `plugins` folder. On Android this is usually `/sdcard/koreader/plugins/`.
2. Restart KOReader and open **Tools → Bigme Read Light**. If the menu is missing, enable **Bigme Read Light** in Plugin management and restart.
3. Use **Check frontlight access** to check if KOReader can open the driver, then use **Adjust cool and warm light** to choose each level. The first **Apply** checks whether the driver accepts the request.

The levels match the stock panel's 0–36 scale. The dialog shows the last level KOReader successfully applied for each channel. Its initial value for an unset channel is zero. Applying a change to one channel leaves the other channel alone. **All off** sets both channels to zero. The gesture manager can assign actions for each channel, the dialog, or the frontlight toggle.

## Android wake brightness (0.1.11)

On the original Android 8.1 Bigme Read, the firmware restores two public Android settings before KOReader resumes. Wake brightness sync is always enabled, including after upgrades from versions where it was switched off. The plugin writes the last successfully applied levels to those settings using KOReader's Android activity. No root, helper APK or background service is required.

1. Save the original settings and permission mode from an authorized ADB shell on your computer.

   ```sh
   adb shell settings get system screen_brightness_cold
   adb shell settings get system screen_brightness_warm
   adb shell appops get org.koreader.launcher WRITE_SETTINGS
   ```

2. Allow **Modify system settings** for KOReader in Android's special app access menu. If the stock settings screen is unavailable, use `adb shell appops set org.koreader.launcher WRITE_SETTINGS allow`. This grants the whole KOReader app and its plugins access to writable system settings. The package name here matches the supplied firmware logs.
3. Restart KOReader with the new plugin, select the Reading preset (5 cool, 6 warm), then open **Tools → Bigme Read Light → Check frontlight access**. Expect `cold=50, warm=60`. These raw values follow the same conversion table as the light driver. Repeat the two settings reads above for independent verification.
4. Sleep for 15 seconds and wake. Check both channels, then repeat with **All off**. **Check frontlight access** reports the last sync result. After fixing permissions, reapply a preset to retry.

Sync runs on startup and after light adjustments. Continuous drags are batched. Each saved channel is checked independently, so an unset channel stays untouched and one channel can succeed even if the other fails. Android values persist after exiting KOReader. The stock panel can overwrite them and has separate slider preferences.

To undo, disable the plugin and restart KOReader, then run `adb shell settings put system KEY ORIGINAL_VALUE` for each saved key (use `adb shell settings delete system KEY` if originally null). Restore the prior permission mode with `adb shell appops set org.koreader.launcher WRITE_SETTINGS MODE`, using `default` if there was no previous override.

## Live edge drag

Start near the left edge and drag up or down for warm light. Start near the right edge for cool light. The brightness changes as you move your finger, and reversing direction reverses the adjustment. Live edge drag is always enabled and uses KOReader's existing edge zones. A drag handled by Bigme Read Light takes priority over an assigned swipe on that edge.

## Gesture Manager bindings

Open a book and go to **Settings → Taps and gestures → Gesture manager → One-finger swipe**. For each edge swipe, open **Screen and lights** and choose its Bigme Read action.

| Swipe | Action |
| --- | --- |
| Left edge up | Increase Bigme Read warm light |
| Left edge down | Decrease Bigme Read warm light |
| Right edge up | Increase Bigme Read cool light |
| Right edge down | Decrease Bigme Read cool light |

Set a fixed step or choose **Use gesture distance** for a larger change on a longer swipe. KOReader stores separate assignments for reading and file browsing.

## SimpleUI quick actions

Open **SimpleUI Settings → Bars → Quick Settings Bar → Quick Actions → Add Action**. Add **Bigme Read frontlight** for the adjustment panel. Add **Bigme Read Daytime preset**, **Bigme Read Reading preset**, **Bigme Read Bedtime preset**, or any of your saved Bigme Read presets for one-tap control. These actions work from Quick Settings while reading and are also available in the Home Screen's Quick Actions Row.

If your SimpleUI version uses the custom-action picker, go to **Quick Actions → Custom Quick Actions → Create Quick Action → System Actions**. Pick a Bigme Read action, save it, and add it to your bar. [SimpleUI Quick Actions](https://github.com/doctorhetfield-cmd/simpleui.koplugin#quick-actions)

## ZenOS Controls

With ZenOS and Bigme Read Light enabled, the sliders in ZenOS Controls use the Bigme Read's 0–36 scale. **Brightness** controls the cool LEDs and **Warmth** controls the warm LEDs. If you use ZenOS's unified slider, use its brightness and warmth icons to switch channels. For two sliders, turn off **Unified brightness/warmth slider** and enable both under **Zen Settings → Interface → Controls**. [ZenOS Controls](https://github.com/xZenLabs/zen-os/blob/main/docs/controls.md)

The sliders use the same saved levels as Bigme Read Light's panel, presets, edge gestures, and Android wake brightness sync. While this integration is active, KOReader's frontlight API uses the same channel mapping. In ZenOS, the **Light** button switches the cool channel. Use **All off** in Bigme Read Light to switch off both channels.

The port uses the two setter requests recovered from the Bigme Read's `libHANVONEBK_jni.so`, `0x7901` for cool and `0x7902` for warm. Each request receives a pointer to a 32-bit integer. The original library is already part of the firmware. This plugin consists of Lua files and uses KOReader's LuaJIT FFI.

The Read-specific changes replace the hardware interface, match the stock brightness levels, and use KOReader's two-value picker. [Bigme Light Control by right9code](https://github.com/right9code/bigmelight.koplugin/tree/4a288a27cfa2e2992aefa4fc1602e75e637aa52c) · [CC BY-NC 4.0](LICENSE)
