# Motion Cues for KOReader

I developed Motion Cues to make reading in moving vehicles more comfortable. The plugin displays motion-responsive dots along the margins of a book using acceleration data from the Kobo or a connected phone.

## Compatibility

| Device | Motion source |
| --- | --- |
| Kobo Libra Colour | Built-in accelerometer (offline) or phone via Wi-Fi |
| Kobo Clara Colour | Phone via Wi-Fi using [phyphox](https://phyphox.org/download/) |

Supports reflowable books such as EPUB. PDF, comics and fixed-layout books are not supported.

## Features

- Quick-settings popup with Simple and Dynamic cue patterns, adjustable refresh rate, dot size and sensitivity.
- Assignable gestures to toggle cues or open settings.
- Automatic calibration and persistent preferences across books and restarts.
- Integrated phone setup guide, download QR code and address editor.
- Simulated movement for testing without a sensor.
- Cues pause in menus and when the device suspends.
- Automatic quiet-motion sensor polling and targeted display updates reduce unnecessary work.

## Installation

Install through KOReader Storefront if available, or install manually:

1. Download `motioncues.koplugin-v0.6.0-final.zip` from GitHub Releases.
2. Extract the `motioncues.koplugin` folder into `.adds/koreader/plugins/` on your Kobo. Replace the existing plugin folder when upgrading.
3. Restart KOReader, open a book and select **Tools (wrench) → Motion Cues**.

## Setup

### Libra Colour

Select **Advanced options → Motion source → Onboard accelerometer (offline)**. Enable Motion Cues, close the settings window and hold the reader still until calibration completes.

### Phone via Wi-Fi

1. Install [phyphox](https://phyphox.org/download/) on your phone. A download QR code is available under **Advanced options → Phone setup / download**.
2. Connect both devices to the same trusted Wi-Fi network or compatible hotspot.
3. In phyphox, start **Acceleration with g**, enable **Remote access** from the experiment menu and note the displayed HTTP address.
4. In Motion Cues, select **Advanced options → Motion source → Phone (phyphox)**, then enter the displayed address under **Phone address**.
5. Keep the phone stable, aligned with the reader and phyphox in the foreground. Enable Motion Cues, close the window and wait for calibration.

Phone mode uses local HTTP without a cloud relay. Use a trusted network because phyphox remote access is not password protected. Disable remote access when finished.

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

**Dynamic (default):** Exactly four dots per edge at rest. During movement, additional dots appear at dispersed positions. Horizontal motion staggers dots across the edge area; vertical-dominant motion aligns them in single columns. Dots resize and appear or disappear in response to motion. Density adjusts automatically (up to nine dots per edge), and the selected dot size sets the maximum radius. There are no clusters or adjustable dot counts in this mode.

**Simple:** The original single-column dot pattern, recommended if you prefer fewer visual cues or want to minimize display work.

**Keep in Margins:** On restricts dots to book margins. Off is recommended for unrestricted cue movement and allows both patterns to move within the outer 10% of each screen edge, including books with no horizontal margins. Dots may overlap text and require larger display updates. The quiet dots still rest near the physical screen edges.

The selected pattern and margin setting are remembered across books. Refresh rates are maximum animation update rates. Higher rates and Dynamic Mode may consume more power. Actual display speed may vary. Advanced options also include direction and phone mounting adjustments.

### Gestures

Open **Settings (gear) → Taps and gestures → Gesture manager**, choose a gesture and select a Reader action:

- **Motion Cues: toggle**
- **Motion Cues: open settings**

No gestures are assigned automatically.

## Troubleshooting

- **No dots or motion cues barely visible:** Try simulated movement, close the menu and widen both horizontal book margins or turn off Keep in Margins if necessary.
- **Phone not connecting:** Check the address, shared network, remote access and local-network permissions. Keep phyphox running.
- **Incorrect motion:** Recalibrate or adjust direction and mounting settings.
- **Ghosting or battery drain:** Switch to Simple, lower the refresh rate or try UI refresh mode.

## Development

The plugin is written in Lua. No build step is required. Run `python3 tests/run_tests.py` or `luajit tests/test_motioncues.lua` from the repository root to run the desktop tests. Use `python3 tests/run_tests.py --benchmark` to compare simulated workloads (not battery measurements).

References: [KOReader](https://github.com/koreader/koreader), [FlickTurn](https://github.com/lolwierd/flickturn.koplugin), and the [phyphox remote interface](https://phyphox.org/docs/remote-interface/).

## Note

Motion Cues is experimental and its effectiveness in reducing motion sickness has not been clinically validated. Use only as a passenger and stop if discomfort increases.

I developed this plugin with AI assistance and personally tested and verified v0.6.0 on Kobo hardware.
