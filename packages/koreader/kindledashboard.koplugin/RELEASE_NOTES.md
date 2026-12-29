# v2.3.1 · 2026-12-28

## E-Ink Dashboard Pro `v2.3.1`

Stable release verified on **Kindle Paperwhite 11th Gen (PW5)** and designed for all **KOReader**-compatible E-Ink devices (Kindle, Kobo, PocketBook, Onyx Boox, Tolino).

### What's New in `v2.3.1`
- **Universal UI Naming (`E-Ink Dashboard Pro`):** Neutral cross-device title in menus and Gesture Manager while preserving `kindledashboard.koplugin` folder compatibility.
- **11-Frame 8-Bit Arcade Boot Splash:** Pixel-assembly animation paired with a synchronized 24-segment quarter-shaded progress bar, left-to-right light wave across the quote, 3-step terminal cascade transition, and an in-settings **`PLAY INTRO SPLASH`** button.
- **Dual Quarter-Shaded Progress Bars:** 24-block **Life** progress bar (`DD.MM.YYYY` birth date input) + toggleable **Year / Day** progress bar (`SECOND BAR: YEAR / DAY` option & horizontal swipe).
- **Smart Sync & Night Pause:** Real-time `os.time()` 30-minute sync checks, wake-up redraw + 4.0s network sync delay on resume, and `Night pause · HH:MM` status indicator during `23:00–07:00`.
- **Reverse Geocoding & Auto-Translation:** Automatic city lookup from `lat,lon` coordinates via OpenStreetMap Nominatim with automatic `EN` ↔ `RU` city name translation.
- **Clean Public Defaults:** Out-of-the-box English default (`1990-01-01`, `Auto (IP)`).

### Quick Install
Extract `kindledashboard.koplugin.zip` into `koreader/plugins/` so that `koreader/plugins/kindledashboard.koplugin/main.lua` exists, then restart KOReader.
