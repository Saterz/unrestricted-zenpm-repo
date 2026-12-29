# v1.2.0 · 2026-12-10

### New
- Random highlight: the dashboard (and the sleep screen image) now shows one of the passages you highlighted, picked at random from your reading history, with the book title. Long passages are shortened with "...". The box is hidden if you have no highlights yet.

Restart KOReader after updating.

# v1.1.1 · 2026-12-10

### Fixed
- Android: the saved sleep screen image now shows up in the gallery and in the device's screensaver picker. The plugin asks Android to scan the file every time it saves it.

After updating, restart KOReader, then untick and tick **Save sleep screen image** once to register the image.

# v1.1.0 · 2026-12-10

## What's new

- **Any city**: go to **City → Search for a city…**, type a name and pick from the results. The built-in list of Vietnamese cities is still there.
- **Automatic weather refresh**: if you use the sleep screen image (or the sleep screen), weather older than 2 hours is refreshed after the device wakes up or connects to Wi-Fi. The plugin does not turn Wi-Fi on for this.
- Forecast days now follow the selected city's time zone.

## Notes

- Searching sends the city name you type to Open-Meteo's geocoding service.
- Tested on a Boox Palma (Android) with KOReader v2026.07.1.

# v1.0.1 · 2026-12-10

## What's new

- **English interface**: menus, weather descriptions, holiday names and book details are now in English. The plugin is now called **Calendar & Weather**. Can Chi names stay in Vietnamese.
- **Sleep screen on Android / Boox**: turn on **Save sleep screen image**, then choose `Pictures/CalendarWeather/calendar-weather.png` as the screensaver in your device settings. The image is redrawn when KOReader goes to sleep or to the background.

## Notes

- If you do not open KOReader for a while, the date on the sleep screen image will be out of date.
- Tested on a Boox Palma (Android) with KOReader v2026.07.1: the image is saved and redrawn on sleep.

# v1.0.0 · 2026-12-10

First release of **Calendar & Weather** (shown in the menu as "Lịch & thời tiết"), a one-screen dashboard for KOReader. The interface is in Vietnamese.

## Features

- **Weather**: current conditions and a 3-day forecast from Open-Meteo (no API key needed), for 10 cities in Vietnam.
- **Calendar**: monthly view with Vietnamese lunar dates, Can Chi names, public holidays and a countdown to the next one. Days with reading activity are outlined.
- **Current book**: large cover, progress, page number, time read, estimated time left, number of reading days and last read time.
- **Gesture support**: the screen can be assigned to a gesture. Tap anywhere to close it.
- **Sleep screen** (non-Android only, untested): optionally show the dashboard when the device sleeps.

## Install

Install it from Storefront, or copy the `lunarweather.koplugin` folder into `koreader/plugins/` and restart KOReader.

Then open **Tools → Lịch & thời tiết → Mở**.

## Notes

- Tested on a Boox Palma (Android) with KOReader v2026.07.1.
- Reading time and reading days require KOReader's built-in Reading statistics plugin.
- Only the coordinates of the selected city are sent to the weather service.
