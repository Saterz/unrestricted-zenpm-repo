# OLED Darker (`darker.koplugin`)

An Android plugin for [KOReader](https://koreader.rocks/) that extends screen brightness seamlessly below `0` (`-50` to `100` by default) using native C pixel darkening—built for reading on OLED phones and tablets in total darkness.

No custom APK, no root, and no core KOReader patches required: just drop `darker.koplugin` into your KOReader plugins directory.

---

## Why?

On many Android OLED devices, Android's lowest hardware brightness (`0%` / `screenBrightness = 0.0f`) is still blinding in a pitch-black bedroom. Android's built-in "Extra Dim" isn't integrated with KOReader's gestures, and KOReader's default Android brightness dialog is an external OS popup that doesn't dim with the page.

**OLED Darker** makes sub-zero dimming completely transparent:

- **Unified `[-50 .. 100]` scale:**
  - **`1 .. 100`:** Maps directly to Android's per-window hardware brightness (`0%` pixel darkening).
  - **`0`:** Pins Android hardware brightness at its minimum (`0.0f`) with `0%` pixel darkening.
  - **`-1 .. -50`:** Keeps hardware brightness pinned at minimum and darkens lit pixels up to **`99%`** at `-50` (`alpha = 252/255`). Pure `#000000` OLED pixels (such as Night Mode backgrounds) stay strictly `RGB(0, 0, 0)` so subpixels remain off.
- **Dimmed In-App Slider:** Replaces Android's undimmed Java `AlertDialog` with a KOReader-native dialog (`DarkerLightWidget`) that dims right alongside the page:
  - Tick mark indicating the `0` hardware-to-pixel boundary.
  - **`Min`** jumps to `0` (slide left or tap `−` to go below `0`).
  - **`Max`** jumps to `100`.
  - **`Toggle`** switches directly between your last `>= 0` daytime brightness (default `20`) and your last `< 0` dark-room brightness (default `-25`).
  - **Blind-safe panning:** Horizontal drags started on the brightness bar clamp smoothly to `[0.0, 1.0]` even if your finger overshoots the bar edges, making recovery from `-50` reliable in total darkness.
- **Continuous Edge Swipes & Footer:** Left-edge and two-finger brightness swipes glide across `0` without turning off, and notifications / the status bar footer show negative values directly (e.g., `☼ -25`).
- **Active Everywhere:** Runs in both the File Browser and the Reader (`is_doc_only = false`), with persistence across restarts and resume.

---

## Installation

### Option 1: Download from Releases (Recommended)

1. Download `darker.koplugin.zip` from the [Releases](https://github.com/bkruggel/koreader-darker/releases) page.
2. Extract it so that `darker.koplugin/` (containing `main.lua`, `_meta.lua`, etc.) sits inside your Android KOReader plugins directory:
   - `/sdcard/koreader/plugins/darker.koplugin`
   - *(or `Android/data/org.koreader.launcher/files/plugins/darker.koplugin` depending on your Android version and storage setup)*
3. Restart KOReader.

### Option 2: From Source

```bash
git clone https://github.com/bkruggel/koreader-darker.git
cp -r koreader-darker/darker.koplugin /path/to/koreader/plugins/
```

Verify installation under **Settings (`⚙`) → Screen → OLED Darker** (or **Tools → Plugin management → User plugins**).

---

## Configuration

Open **Settings (`⚙`) → Screen → OLED Darker**:

- **Brightness slider...** — Opens the `[-50 .. 100]` in-app brightness dialog.
- **Toggle day / sub-zero** — Switches between your last `>= 0` and `< 0` brightness levels.
- **Sub-zero minimum level** — Configures the lower slider bound (`-100 .. -10`, default `-50`).
- **Darkening at minimum** — Configures pixel darkening percentage at the minimum level (`50% .. 100%`, default `99%`).

---

## How It Works

Every Android frame update passes through `Screen:_updateWindow()` in KOReader's `ffi/framebuffer_android.lua`, which locks `ANativeWindow_Buffer`, blits (and optionally Night-Mode-inverts) KOReader's shadow framebuffer (`Screen.bb`), and posts the frame to SurfaceFlinger.

When brightness is `< 0`, `darker.koplugin` intercepts `_updateWindow()` right before `ANativeWindow_unlockAndPost` and calls KOReader's compiled C blitter (`BlitBuffer:darkenRect` / `BB_blend_rect` in `libblitbuffer.so`) across the transient window surface:

- **Zero idle CPU overhead:** Only runs on screen refreshes.
- **Pure `#000000` stays off:** Blending black (`0`) scales RGB channels proportionally, so `(0, 0, 0)` remains `(0, 0, 0)` on OLED panels.
- **Shadow buffer stays clean:** `Screen.bb` is never mutated, preventing double-darkening across partial UI redraws or screenshots.

---

## Running Tests

The test suite runs against KOReader's LuaJIT binary and compiled `libblitbuffer.so` from a built KOReader emulator directory (with the Android NDK/JNI bridge mocked):

```bash
KOREADER_EMU_DIR=/path/to/koreader-emulator-x86_64-linux-gnu-debug/koreader \
  /path/to/luajit spec/darker_spec.lua
```

---

## Contributing & Collaboration

Contributions, bug reports, and ideas are very welcome! If you try this on your Android device, opening an issue with your device model and how it behaves (especially devices with hardware warmth sliders, E-Ink Android tablets, or different Android versions) helps a lot.

Ideas for future improvements if anyone wants to collaborate or open a PR:

- **Device compatibility reports:** Testing across Pixel, Samsung, OnePlus, Boox, etc., and `RGB_565` vs `RGBA_8888` window surfaces.
- **Perceptual / gamma dimming curve:** An optional non-linear (exponential/gamma) curve in the negative range for finer control near the darkest levels.
- **Optional warm/amber night filter:** Using `cblitbuffer`'s `multiplyRectRGB` for devices without hardware warmth.
- **Translations (`l10n`):** Localizing the menu and dialog strings.
- **Plugin index packaging:** Metadata/release polishing for KOReader community plugin managers.

---

## License

GNU Affero General Public License v3.0 — see [LICENSE](LICENSE).
