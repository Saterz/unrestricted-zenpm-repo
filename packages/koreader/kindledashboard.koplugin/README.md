# E-Ink Dashboard Pro (`kindledashboard.koplugin`)

![Version](https://img.shields.io/badge/version-v2.3.1-black?style=flat-square)
![Platform](https://img.shields.io/badge/KOReader-Kindle%20%7C%20Kobo%20%7C%20PocketBook%20%7C%20Boox-black?style=flat-square)
![Language](https://img.shields.io/badge/Lua-5.1%2B-black?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-black?style=flat-square)

> 🌐 **Language:** **English** | [Русская версия (README.ru.md)](README.ru.md)

A minimalist, travel-ready, full-screen 8-bit E-Ink desk clock, live weather station, multi-market financial & crypto ticker, and Life/Year/Day progress tracker built for **KOReader**.

Designed with **travelers and cross-border setups in mind**: works out of the box with **zero API keys**, automatically adapts to new cities/timezones when moving between countries, switches crypto endpoints if a regional exchange is blocked, and protects battery life on the road.

<p align="center">
  <img src="assets/dashboard-en.png" alt="E-Ink Dashboard Pro English UI" width="46%" />
  &nbsp;&nbsp;
  <img src="assets/dashboard-ru.png" alt="E-Ink Dashboard Pro Russian UI" width="46%" />
</p>

---

## Key Features (`v2.3.1`)

- **Always-On Desk Display Mode (Prevents Idle Auto-Sleep):** Suspends KOReader's inactivity standby timer while the dashboard is open, turning any spare or daily e-reader into a 24/7 desk monitor without manual wake-ups (hardware power button and magnetic sleep covers still put the device to sleep normally; standard idle sleep is restored on `[Close]`).
- **Zero-Dependency Out-of-the-Box UI:** Renders using KOReader's built-in system monospace font (`cfont`)—no custom fonts required for the plugin itself.
- **Travel-First & Zero-API-Key Design:** No accounts, tokens, or rate-limit keys needed—connect to any hotel/cafe Wi-Fi or mobile hotspot and get instant local weather, synced time, and live market quotes anywhere in the world.
- **Universal Cross-Device UI:** Neutral **`E-Ink Dashboard Pro`** title in KOReader menus and Gesture Manager while preserving `kindledashboard.koplugin` folder compatibility.
- **Bilingual Interface (`EN` / `RU`):** Defaults to English on first launch; switchable on the fly in `[ SYSTEM SETTINGS ]` (**tap the clock** to open) via **`LANGUAGE: EN / RU`** without restarting KOReader, including localized dates and automatic city name translation (`Rawai` ↔ `Равай`).
- **11-Frame 8-Bit Arcade Boot Splash:** Pixel-assembly animation paired with a synchronized 24-segment quarter-shaded DOS progress bar, left-to-right light wave across the quote, 3-step terminal cascade transition, and an in-settings **`PLAY INTRO SPLASH`** preview button.
- **Dual Quarter-Shaded DOS Progress Bars:** 24-block **Life** progress bar (`DD.MM.YYYY` birth date input via **`BIRTH DATE & LIFE SPAN`**) + toggleable **Year / Day** progress bar (`SECOND BAR: YEAR / DAY` option or horizontal swipe).
- **Multi-Market Data Sources & Regional Fallbacks:**
  - **Geolocation & Weather:** Automatic IP geolocation (`ip-api.com`), reverse geocoding from manual `lat,lon` coordinates (`CITY / COORDS`) via OpenStreetMap Nominatim (useful behind VPNs), and live weather from Open-Meteo.
  - **Crypto Spot (Binance + Bybit Fallback):** Uses keyless `data-api.binance.vision` (`binance:BTCUSDT`) with automatic fallback to `api.bybit.com` when traveling in regions where Binance is restricted.
  - **Stocks, ETFs, Indices & FX:** Real-time/intraday quotes via Yahoo Finance (`AAPL`, `GLD`, `^GSPC`, `CNYRUB=X`, `USDTHB=X`).
  - **MOEX ISS (`moex:` prefix):** Supports Russian stocks, indices, and OFZ bonds (`moex:SBER`, `moex:IMOEX`, `moex:SU26238RMFS4`). *Note: free unauthenticated MOEX ISS quotes carry a standard 15-minute exchange delay.*
- **Smart Battery, Sleep & E-Ink Care:**
  - **Real-Time Sync (`os.time()`):** Automatic 30-minute sync checks plus wake-up screen redraw and 4.0s delayed network sync on device resume.
  - **Auto Wi-Fi Cycling (`AUTO WI-FI (OFF AFTER)`):** Optional automatic Wi-Fi wake for sync and shutoff 5 seconds after completion.
  - **Low-Battery Guard:** Pauses background network sync when battery drops below `15%`.
  - **Night Mode (`NIGHT MODE (23-07)`):** Sets frontlight to `0`, pauses background network activity with a clear `Night pause · HH:MM` footer status (manual tap sync remains active), and restores brightness at `07:00`.
  - **Anti-Ghosting & Clock Sync:** Forces a full E-Ink refresh every 30 minutes and synchronizes system/hardware clocks via HTTP `Date` headers when crossing timezones or when drift exceeds 45 seconds.

---

## Customizing Tickers & Ready-to-Use Templates

To edit your watchlist: **tap the clock** → select **`TICKERS (|ALIAS)`** (tap **`TICKER FORMATS HELP`** right below it for an in-app cheat sheet) → enter comma-separated items using the format `TICKER|Alias` (the `|Alias` part is optional and replaces long symbols with clean short names on E-Ink).

| Market / Source | Format | Example with Alias | Platform Notes |
| :--- | :--- | :--- | :--- |
| **Crypto Spot** | `binance:<PAIR>` | `binance:BTCUSDT\|BTC` | Spot price; auto-switches to Bybit if blocked |
| **US Stocks & ETFs** | `<SYMBOL>` | `GLD\|GOLD` | Standard Yahoo Finance ticker (`AAPL`, `NVDA`, `SPY`) |
| **Indices** | `^<INDEX>` | `^GSPC\|S&P500` | Prefix with `^` (`^IXIC\|NASDAQ`, `^DJI\|DOW`) |
| **Forex Pairs** | `<PAIR>=X` | `CNYRUB=X\|CNY/RUB` | Append `=X` (`USDTHB=X\|USD/THB`, `EURUSD=X\|EUR/USD`) |
| **MOEX Stocks** | `moex:<SECID>` | `moex:SBER\|SBER` | Prefix with `moex:` (15-min free ISS delay) |
| **MOEX Indices & OFZ** | `moex:<SECID>` | `moex:IMOEX\|IMOEX` | Works for indices and bonds (`moex:SU26238RMFS4\|OFZ238`) |

### Copy-Paste Watchlist Presets
- **Global & Crypto (Default):** `binance:BTCUSDT|BTC, binance:ETHUSDT|ETH, ^GSPC|S&P500, GLD|GOLD`
- **Travel & FX Multi-Currency:** `binance:BTCUSDT|BTC, EURUSD=X|EUR/USD, USDTHB=X|USD/THB, CNYRUB=X|CNY/RUB`
- **MOEX + Macro:** `binance:BTCUSDT|BTC, moex:IMOEX|IMOEX, moex:SBER|SBER, CNYRUB=X|CNY/RUB`

*(Display limit: you can save any number of tickers in your list, while the dashboard renders the first **6 rows** on screen in portrait orientation and the first **3 rows** in landscape orientation to keep fonts large and readable.)*

---

## Installation & Quick Gesture Setup

1. Download **`kindledashboard.koplugin.zip`** from the [Latest Release](../../releases/latest).
2. Extract the archive so that the folder is named **`kindledashboard.koplugin`** (containing `main.lua`, `_meta.lua`, and `LICENSE`).
3. Copy `kindledashboard.koplugin` into your device's `koreader/plugins/` directory via USB or wireless transfer.
4. Restart **KOReader**.
5. **Recommended Quick-Launch Gesture (1-tap access from any book):**
   - Open top menu → **Gear icon (Settings) → Taps and gestures → Gesture manager**.
   - Pick a convenient gesture, e.g. **Tap corner → Bottom right** (or **Long-press on corner → Bottom right**).
   - Select **General → E-Ink Dashboard Pro**.
   - Alternatively, launch anytime via **Tools (wrench icon) → E-Ink Dashboard Pro**.

---

## Touch Controls on Dashboard

- **Top Area (City / Battery / Clock / Date):** Open `[ SYSTEM SETTINGS ]`.
- **Middle Area (Weather & Quotes):** Force immediate manual data sync.
- **Progress Bars (`Life` / `Year` / `Day`):** Tap or swipe left/right to toggle the secondary bar between `Year` and `Day` progress.
- **Bottom Right (`[ CLOSE ]`):** Exit dashboard and restore normal sleep timer & frontlight.

---

## Recommended Fonts & StarDict Dictionaries for KOReader

While **E-Ink Dashboard Pro** requires zero external fonts to run, adding the following font families and StarDict dictionaries makes everyday reading on E-Ink significantly sharper:

### Fonts (`koreader/fonts/`)
- **`Bookerly`** (`Regular`, `Italic`, `Bold`, `BoldItalic`) — crisp serif font designed specifically for high-contrast E-Ink fiction reading.
- **`Literata`** (full 7-weight family) — balanced editorial serif with outstanding Latin & Cyrillic legibility for long-form non-fiction.
- **`JetBrains Mono`** (`Regular`, `Italic`, `Bold`, `BoldItalic`) — high-legibility monospace font for technical books, API docs, and code snippets.

### StarDict Dictionaries (`koreader/data/dict/`)
- **`en-ru`** (e.g., Mueller / Lingvo English–Russian) — primary bilingual lookup for English technical and fiction books.
- **`ru-ru`** (`RU Max Clean` explanatory dictionary) — offline Russian definitions.
- **`en-foldoc`** (Free On-Line Dictionary of Computing) — essential computing, networking, and computer science terminology.
- **`en-jargon`** (The Jargon File) — classic hacker culture, Unix, and software engineering slang/terms.
- **Built-in / Pre-installed Dictionaries** (`Oxford`, `Webster's`, `LexitronEnTh`, `Eng Thai`) — keep enabled below specialized dictionaries for native English definitions and regional travel lookups.

---

## Tested Hardware & Compatibility

- **Verified On:** Kindle Paperwhite 11th Gen (`PW5`, firmware `>=5.16.3` hard-float).
- **Compatible With:** Any **touchscreen** E-Ink reader running KOReader (Kindle, Kobo, PocketBook, Onyx Boox, Tolino, Android E-Ink) across `6"` to `10.3"` displays in both portrait and landscape modes.

---

## Support the Project

If **E-Ink Dashboard Pro** is useful on your E-Ink device or travels, you can support ongoing development with a tip in **USDC** or **USDT** (low-fee networks **Base**, **Arbitrum**, **Polygon**, or **Optimism**):

- **EVM Address (`Base` / `Arbitrum` / `Polygon` / `Optimism`):**
  ```text
  0x25cF2b9D989B0cAe2735F46ff5e2fE3150cF6e21
  ```

<p align="center">
  <img src="assets/donate-qr.png" alt="EVM Donation QR Code" width="180" />
</p>

---

## License

Released under the [MIT License](LICENSE).
