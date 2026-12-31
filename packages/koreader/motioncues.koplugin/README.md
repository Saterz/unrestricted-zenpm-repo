# Motion Cues for KOReader

**Current release: v0.4.0 (experimental)**

An experimental KOReader reading accessibility plugin for Kobo Libra Colour
(Kobo_monza) and Kobo Clara Colour (Kobo_spaColour). It displays small
motion-responsive black dots at the left and right edges of reflowable book
pages. The goal is to provide peripheral visual information about apparent
acceleration, not to reproduce a proprietary interface or claim a treatment.

## What's new in 0.4.0

- **Advanced options → Phone setup / download** opens an in-app, scrollable
  guide to connecting phyphox to Motion Cues.
- The guide includes a **Download phyphox (QR code)** button. Scan the code
  with your phone camera to open https://phyphox.org/download/ and choose
  the App Store or Google Play. The black-and-white QR image is bundled,
  requires no Kobo internet connection, and was independently scan-verified.
- Refresh limit has one **High rates drain more battery** warning. Selecting
  it still explains both increased battery drain and the recommendation
  to connect to power for longer sessions.

### Changes carried forward from 0.3.0

- A brief on-screen **Motion Cues: calibration complete** notification appears
  when actual sensor calibration succeeds. It does not appear in test mode.
- The master enable preference is saved globally across books and KOReader
  restarts. Motion Cues automatically starts in supported books when enabled.
  The file browser, menus, dialogs, unsupported pages and suspend do not
  animate. Closing a book stops its tasks but retains the preference.
- Simplified main menu, with source setup, simulation, dot count, waveform,
  direction/mounting and About under **Advanced options**.
- Refresh limit now includes visible battery/charging guidance: higher refresh
  rates increase battery drain; connect to power for longer sessions.
- First upgrade from an older release: enable Motion Cues once to establish
  the new remembered preference. Simulation is a temporary per-book override
  and is not automatically enabled in the next book.

### Changes carried forward from 0.2.0

- Motion Cues is now located in Tools (the wrench icon).
- The simulated movement switch no longer disables Motion Cues. It stays on
  until manually switched off; the master switch remains checked in test mode.
- Refresh limit options now include 8, 10, 12, 15 and 20 Hz (in addition to
  2, 4 and 6 Hz). Higher rates are experimental, not guaranteed display FPS.
- Extra large dots (up to 12 px radius, 24 px diameter) and revised margin
  fitting make large sizes more usable without covering text.
- Existing preferences are retained via the same KOReader settings key.

To upgrade from an earlier version, exit KOReader, connect via USB, replace the
motioncues.koplugin folder in .adds/koreader/plugins/ with the new folder,
safely eject, and restart KOReader. Do not install two versions simultaneously.

## Install on either Kobo

**Storefront:** When the repository is listed, search for Motion Cues in
Storefront's Plugins section and install the published release. For manual
installation, download the installable `motioncues.koplugin-v0.4.0.zip`
asset from GitHub Releases (not the repository source code ZIP).

1. Connect the Kobo to a computer via USB and choose Connect on the Kobo.
2. Extract the ZIP. Copy the **motioncues.koplugin** directory (not the enclosing
   ZIP or this README) into **.adds/koreader/plugins/** on the Kobo's USB drive.
   Enable display of hidden files if necessary (macOS: Cmd+Shift+Period).
   The final path must be:
   ```
   .adds/koreader/plugins/motioncues.koplugin/main.lua
   ```
3. Eject safely. Restart KOReader completely.
4. Open an EPUB or other CRengine reflowable book. Open the top menu, look under
   the **Tools (wrench icon)** section for **Motion Cues**. It may be on
   a later page of Tools depending on other installed plugins. If absent,
   check Plugin management and restart.
5. Choose **Advanced options → Simulated movement (test mode)** and close the menu. You should
   see four dots per edge drifting in the reading margins. This is a display
   diagnostic only, not vehicle motion. The main Enable motion cues setting
   stays checked. Simulation continues until you turn it off. Turn simulation
   off to switch back to the selected real motion source; the main enable
   setting remains on if the chosen source is available. Alternatively,
   turn Enable motion cues off to stop everything.
6. If the plugin says to increase horizontal margins, widen both left and right
   margins in KOReader's book settings and retry. No page geometry is changed
   automatically. The plugin reserves at most 8% of the screen width per edge
   and will shrink dots when a margin is narrow. It draws nothing if one
   margin is too narrow. PDF, comics and fixed-layout books are not supported.
   If Motion Cues is enabled but paused because of narrow margins, widen them
   and select Calibrate to retry; the preference is not turned off.

## Libra Colour: built-in accelerometer (no Wi-Fi)

1. Motion Cues > Advanced options > Motion source > **Onboard accelerometer (offline)** (default).
2. Select **Enable motion cues**, close the menu, and keep the reader relatively
   still for about 1–2 seconds until the "Motion Cues: calibration complete"
   notification appears. Four stationary dots should appear per side.
3. Tilt or gently move the reader while seated, observing the cues. Recalibrate
   after changing your holding posture. The device's own motion will also be
   reflected in the cues; it cannot distinguish every vehicle and hand motion.
4. If status says no readable onboard accelerometer, check your KOReader
   version and device. The plugin scans for a readable vendor sysfs xyz
   attribute on an accelerometer input device; it does not write sensor
   settings, intercept auto-rotation, or require firmware modification.
   Phone mode is available as a fallback.

## Clara Colour: free phyphox app on phone

Clara Colour has no onboard accelerometer. It needs a separate sensor source
for real motion cues. The free phyphox app exposes a local HTTP API.
No custom app, account, subscription, cloud relay, or mobile data service is
needed by the plugin itself.

1. In the Kobo's Motion Cues > Advanced options > Phone setup / download,
   open the guide and tap **Download phyphox (QR code)** to show the code.
   Scan it with your phone camera to open the official download page. Or install
   phyphox directly on your phone:
   - iPhone: https://apps.apple.com/us/app/phyphox/id1127319693
   - Android / more information: https://phyphox.org/
2. Connect the Kobo and phone to the **same trusted Wi-Fi network**. For car
   use, try your iPhone Personal Hotspot (Kobo joins the iPhone's Wi-Fi);
   whether the app is reachable from a joined device must be checked in
   practice. A separate travel router or another phone's hotspot can also
   provide a shared local network. Internet is not required by the protocol.
3. Open phyphox and find **Acceleration with g** in the raw sensors category.
   Do not select the acceleration *without* g experiment. Tap Play to start
   the measurement. In the experiment menu (three dots), enable **Remote
   access**, and note the displayed HTTP address. Allow local-network access
   if iOS asks. Keep phyphox in the foreground and prevent the phone from
   sleeping during the trip if needed.
4. On Kobo, open a reflowable book > Motion Cues > Advanced options > Motion source >
   **Phone (phyphox)** (Clara default).
5. Select **Phone address**, and enter the exact private IPv4 address displayed
   by phyphox (for example, http://192.168.1.20:8080 or
   http://172.20.10.1). The latter is an example, not a guaranteed hotspot
   address. An omitted port means 80; Android often uses 8080.
6. Select **Enable motion cues**. Close the menu. Keep the phone relatively
   still for 1–2 seconds once connected (ideally secured in a stable position
   parallel to the Kobo, with the screen facing the same direction).
   Wait for the calibration-complete notification. If the status shows
   "Connected to phyphox", motion data is being received.
7. When finished, turn off Motion Cues in KOReader, stop the measurement, and
   disable Remote access in phyphox. You can turn Kobo Wi-Fi off afterward.

The plugin reads the latest acceleration and time buffers with
`GET /get?accX&accY&accZ&acc_time`. It never sends remote control commands.
It uses one nonblocking connection at a time, with a timeout and automatic
retry; the dots disappear if readings stop arriving for about one second.
The plugin does not turn Wi-Fi on automatically or change your phone's settings.

**Privacy:** phyphox remote access is plain HTTP, not password protected.
Use it only on your own trusted network/hotspot, not public Wi-Fi. The plugin
rejects non-private IPv4 addresses and does not follow redirects or send data
to a cloud server. It stores settings (including the private phone address)
locally in KOReader and does not store sensor samples.

## Settings

| Setting | Default | Purpose |
| --- | --- | --- |
| Enable motion cues | Off initially | Global preference, remembers enabled across books and restarts; only renders while reading supported books. |
| Phone setup / download (Advanced) | — | Scrollable instructions and offline download QR code. |
| Source (Advanced) | Onboard on Libra; phone on Clara | Select sensor. |
| Refresh limit | 4 Hz | Choose 2, 4, 6, 8, 10, 12, 15 or 20 Hz. Higher rates increase battery drain; connect to power for longer sessions. Actual speed may be lower. |
| Dot size | Medium (5 px radius max) | Small (3), Medium (5), Large (7), Extra large (12 px radius max). Clamped to available margins; widen margins for full size. |
| Dots per edge (Advanced) | 4 | Set 3, 4 or 5. |
| Sensitivity | Normal | Low reduces motion; high amplifies it. |
| Refresh mode (Advanced) | Fast | Fast monochrome partial update; UI mode may improve ghosting but may be slower. |
| Calibrate | Automatic at start | Estimates gravity/resting posture; a 2-second notice appears when calibration succeeds. Rerun after changing posture. |
| Direction / phone mounting (Advanced) | Default sign / 0° | Correct sensor axis signs and adjust for the phone's orientation. |
| Simulated movement (Advanced) | Off | Temporary test mode with no sensor or network needed. Stops on closing book; real mode is used for the next book if enabled. |

## Troubleshooting

- **Nothing visible:** Test Simulated movement first. Close the menu, make sure a
  reflowable book is open, check both horizontal margins, and check Status.
- **Phone disconnected / timeout:** Confirm phyphox is running, remote access
  is enabled, local-network permission is allowed, and both devices can
  communicate. Recheck the address after reconnecting. Use a second device on
  the same Wi-Fi to open the app's displayed HTTP address to verify reachability.
- **Phone data not changing:** Select Acceleration with g, press Play and keep
  phyphox foregrounded. Stale samples are rejected by their timestamp.
- **Phone unable to calibrate:** The right experiment includes gravity
  (~9.8 m/s²). Hold the phone still and retry.
- **Cues move the wrong way:** Use the invert horizontal/vertical/depth
  options or phone orientation offset. Try a gentle known movement in each
  direction while stationary before using in a vehicle.
- **Too distracting or too much ghosting:** Lower refresh to 2 Hz, change
  Fast to UI, decrease sensitivity or disable entirely. Normal page turns or
  a manual full refresh can help clear residual ghosting.
- **Battery:** Active polling prevents deep standby while reading with cues.
  Higher refresh rates cause more battery drain. For longer sessions, plugging
  the Kobo into a power source is recommended. Opening a menu pauses sensor
  sampling and releases the standby lock; normal suspension also stops polling.
  Phone mode uses Wi-Fi, and the phone may need its screen awake. Turn the
  plugin off when not needed; this is now remembered globally.
- **Crash/error:** Motion Cues catches tick errors, stops polling and writes
  a warning to KOReader's existing crash.log. If KOReader fails to start,
  connect by USB and remove the motioncues.koplugin directory, then restart.
  No firmware files are modified.

### Design notes and limitations

- Native sampling target: 20 Hz. Phone requests are rate-limited to roughly
  5–8 Hz on a responsive LAN. UI refresh is independently capped (up to
  20 Hz) and only requested when integer dot positions change. The scheduler
  aligns wakeups with the next display deadline while keeping onboard sensing
  near 20 Hz, rather than rounding high display targets to the sensor interval.
  Faster display targets do not invent extra phone samples.
- The filter estimates a stationary gravity baseline, uses low-pass
  smoothing, removes a small deadband, and gradually follows posture
  changes. Static and sustained acceleration are not perfectly separable
  from tilt using one accelerometer.
- X/Y acceleration displaces cues horizontally and vertically. Z
  (perpendicular to the display) makes the rows spread or converge; this
  is an experimental design heuristic, not an established clinical method.
- Actual e-ink refresh is managed by KOReader; two narrow dirty regions cover
  old and new cue positions. The page is still repainted into memory before
  display updates, so CPU time and panel behavior need device testing.
- Phone positioning, sensor-axis conventions, filtering, network jitter and
  Kobo waveform behavior all require real-world calibration.
- Cues are suspended while menus/dialogs cover the reader and on suspend.
  On closing the book or disabling the feature, the plugin releases its
  socket, scheduled tasks and standby lock. The global preference is preserved
  on book close and automatically applied after the next ReaderReady event.
  The calibration-complete toast is specifically allowed above the reader;
  it does not trigger a new calibration when it disappears.
- This plug-in is not a medically validated motion-sickness intervention.

## Developer files / tests

The Lua files in motioncues.koplugin are the complete plugin source. There is
no build step. KOReader supplies LuaSocket and rapidjson. From the extracted
ZIP root, run `python3 tests/run_tests.py` (requires LuaJIT, Lua 5.1, or a
system Lua 5.4 library; alternatively `lua tests/test_motioncues.lua`).
The tests exercise filter math, sysfs parsing, private address constraints,
HTTP framing, phyphox snapshot parsing, stale data, mock TCP state machine,
margin bounds, refresh timing, menu pause, calibration-complete notification
without a loop, and enable persistence across mocked book transitions,
including unsupported books. They do not test actual KOReader rendering,
hardware sensor calibration or a live phone.
The included QR asset was generated and independently decoded by
`tests/generate_qr.py` using libqrencode, Pillow and zbar; this script is
for development only and is not required on Kobo.

API / technical references used:
- KOReader device definitions: https://github.com/koreader/koreader/blob/master/frontend/device/kobo/device.lua
- KOReader ReaderView: https://koreader.rocks/doc/modules/apps.reader.modules.readerview.html
- KOReader UI manager: https://koreader.rocks/doc/modules/ui.uimanager.html
- Libra accelerometer sysfs behavior: https://github.com/lolwierd/flickturn.koplugin
- phyphox API: https://phyphox.org/docs/remote-interface/
- Experiment buffer names: https://github.com/phyphox/phyphox-experiments/blob/master/accelerometer.phyphox
