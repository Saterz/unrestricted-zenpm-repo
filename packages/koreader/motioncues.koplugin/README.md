# Motion Cues for KOReader

I developed Motion Cues to make reading in moving vehicles more comfortable. The plugin displays motion-responsive dots along the margins of a book using acceleration data from a built-in sensor or a connected phone.

## Compatibility

| Device | Motion source |
| --- | --- |
| Kobo Libra Colour | Confirmed native accelerometer support (offline) or phone via Wi-Fi |
| Other KOReader-compatible e-readers | Phone-based motion sensing via Wi-Fi using [phyphox](https://phyphox.org/download/) |

I have personally verified native motion sensing on the Kobo Libra Colour. Community members have also confirmed that phone-based motion sensing works on other e-readers. Compatibility may vary by device and plugin build.

### Potential native support

Other Kobo devices with automatic screen rotation may be candidates for native motion sensing:

- Kobo Libra 2
- Kobo Libra H2O
- Kobo Forma
- Kobo Sage
- Kobo Elipsa
- Kobo Elipsa 2E

These models have automatic screen rotation ([Kobo screen orientation guide](https://help.kobo.com/hc/en-us/articles/360019141453-Lock-your-eReader-s-screen-orientation); [Elipsa 2E user guide, p. 30](https://readingtrolls.com/wp-content/uploads/2023/07/Kobo_Elipsa_2E_Stylus_2_EN.pdf#page=30)), but native Motion Cues support has not been verified on them. Device-specific sensor access and plugin changes may be needed. I welcome community forks and contributions to expand native support.

Supports reflowable books such as EPUB. PDF, comics and fixed-layout books are not supported.

## Features

- Quick-settings popup with Simple and Dynamic cue patterns, adjustable refresh rate, dot size and sensitivity.
- Assignable gestures to toggle cues or open settings.
- Automatic calibration and persistent preferences across books and restarts.
- Integrated phone setup guide, download QR code and address editor.
- Native Wi-Fi prompt when selecting the phone motion source.
- Cues pause in menus and when the device suspends.
- Automatic quiet-motion sensor polling and targeted display updates reduce unnecessary work.

## Installation

Install through KOReader Storefront if available, or install manually:

1. Download `motioncues.koplugin-v0.6.1-final.zip` from GitHub Releases.
2. Extract the `motioncues.koplugin` folder into your KOReader plugins directory (`.adds/koreader/plugins/` on Kobo). Replace the existing plugin folder when upgrading.
3. Restart KOReader, open a book and select **Tools (wrench) → Motion Cues**.

## Setup

### Native motion sensing (Kobo Libra Colour)

Select **Advanced options → Motion source → Onboard accelerometer (offline)**. Enable Motion Cues, close the settings window and hold the reader still until calibration completes.

### Phone-based motion sensing via Wi-Fi

1. Install [phyphox](https://phyphox.org/download/) on your phone. A download QR code is available under **Advanced options → Phone setup / download**.
2. Connect both devices to the same trusted Wi-Fi network or compatible hotspot.
3. In phyphox, start **Acceleration with g**, enable **Remote access** from the experiment menu and note the displayed HTTP address.
4. In Motion Cues, select **Advanced options → Motion source → Phone (phyphox)**. Enable Wi-Fi if KOReader prompts you, connect to the shared network, then enter the displayed address under **Phone address**.
5. Keep the phone stable, aligned with the reader and phyphox in the foreground. Enable Motion Cues, close the window and wait for calibration.

Phone mode waits for Wi-Fi without repeated prompts if you decline or disconnect. Phone mode uses local HTTP without a cloud relay. Use a trusted network because phyphox remote access is not password protected. Disable remote access when finished.

## Settings

| Setting | Default | Options |
| --- | --- | --- |
| Cue pattern | Dynamic | Dynamic, Simple |
| Keep in Margins | On | On, Off |
| Refresh rate | 4 Hz | 2, 4, 6, 8, 10, 12, 15, 20 Hz |
| Dot size | Medium | Small, Medium, Large, Extra large |
| Sensitivity | Normal | Low, Normal, High |
| Dots per edge (Simple only) | 4 | 3, 4, 5 |
| Refresh mode | Fast | Fast, UI |

**Dynamic (default):** Four dots per edge at rest. A repeating, virtually unbounded staggered field extends beyond both boundaries of each edge band, so dots remain visible on both edges during horizontal motion. The field moves together and reverses along the same paths; stronger motion sweeps through more columns. Vertical-dominant motion keeps dots in single aligned columns. Only visible dots are generated, and both sizes share a motion-dependent scaling factor. There are no clusters or adjustable dot counts in this mode.

**Simple:** The original single-column dot pattern with fixed-size dots, recommended if you prefer fewer visual cues or want to minimize display work.

**Dot size:** Both patterns use the same primary resting diameters when space permits: Small 12 px, Medium 20 px, Large 28 px and Extra large 40 px. Dynamic increases the primary and smaller staggered dots together during movement. Narrow margins can limit the actual size.

**Keep in Margins:** On restricts dots to book margins. Off is recommended for unrestricted cue movement and allows both patterns to move within the outer 10% of each screen edge, including books with no horizontal margins. Dots may overlap text and require larger display updates. The quiet dots remain within the screen-edge bands; wider bands increase the spacing between staggered columns. If book margins differ in width, Dynamic uses the narrower width on both edges to keep the motion synchronized.

The selected pattern and margin setting are remembered across books. Refresh rates are maximum animation update rates. Higher rates and Dynamic Mode may consume more power. Actual display speed may vary. Continuous fields draw more cues during motion; lower the refresh rate or select Simple to reduce display work. Motion follows detected acceleration rather than autonomous scrolling; the accelerometer does not measure every form of rotation. Advanced options also include direction and phone mounting adjustments.

### Gestures

Open **Settings (gear) → Taps and gestures → Gesture manager**, choose a gesture and select a Reader action:

- **Motion Cues: toggle**
- **Motion Cues: open settings**

No gestures are assigned automatically.

## Troubleshooting

- **No dots or motion cues barely visible:** Close the menu, calibrate while still and use a real sensor. Widen both horizontal book margins or turn off Keep in Margins if necessary.
- **Phone not connecting:** Check that your e-reader’s Wi-Fi is enabled and connected to the shared network, the address is correct, and phyphox remote access and local-network permissions are enabled. Keep phyphox running.
- **Incorrect motion:** Recalibrate or adjust direction and mounting settings.
- **Ghosting or battery drain:** Switch to Simple, lower the refresh rate or try UI refresh mode.

## Development

The plugin is written in Lua. No build step is required. Run `python3 tests/run_tests.py` or `luajit tests/test_motioncues.lua` from the repository root to run the desktop tests. Use `python3 tests/run_tests.py --benchmark` to compare simulated workloads (not battery measurements).

References: [KOReader](https://github.com/koreader/koreader), [FlickTurn](https://github.com/lolwierd/flickturn.koplugin), and the [phyphox remote interface](https://phyphox.org/docs/remote-interface/).

## Note

Motion Cues is experimental and its effectiveness in reducing motion sickness has not been clinically validated. Use only as a passenger and stop if discomfort increases.

I developed this plugin with AI assistance and personally tested and verified Motion Cues on Kobo hardware.
