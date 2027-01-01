# v3.5.0 · 2027-01-01

Nagi can start without SimpleUI. The dashboard defers hidden browser work, reuses CoverBrowser thumbnails and loads weekly statistics after the initial view. Includes tests for returning to stock Files and respecting custom covers. See the [benchmark results and reproduction scripts](https://github.com/someshfengde/nagi-koreader/tree/v3.5.0/benchmark) for 72 measured emulator launches. This ZIP makes no changes to other plugins.

# v3.4.0 · 2027-01-01

Tap the battery percentage or open Tools → Nagi power mode. Balanced keeps one recent shelf. Power save uses text covers and refreshes the idle clock on interaction. Performance schedules covers sooner and retains up to three previous shelves. All modes cancel stale work on suspend. Tests cover request counts, timer precision, cache limits and cleanup. Battery endurance has not been measured.

# v3.3.0 · 2027-01-01

Centered clock, compact date and a battery gauge on the dashboard. Landscape puts book titles and progress beside the covers. Rotation tests cover touch regions, weekly charts and battery levels.

# v3.2.0 · 2027-01-01

Weekly reading time now uses a line on the dashboard and in Stats. A filled dot marks today. Missing data and zero-minute days display differently. Run `python3 verify.py` to test and build a release ZIP. The suite also runs on GitHub Actions with Lua 5.1 and LuaJIT.

# v3.1.0 · 2027-01-01

Download nagi.koplugin.zip below. Extract it into koreader/plugins and restart KOReader. Open Tools → Nagi in the file browser. The reading bars and startup dashboard are opt-in. See the README for setup and restoration steps. This release was tested with simulated UI events on Kindle LuaJIT.
