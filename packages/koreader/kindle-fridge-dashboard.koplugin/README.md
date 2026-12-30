# Fridge

Turn an old Kindle into an e-ink fridge display: weather with a Pokémon of the day, a grocery list, and your week.
Everything is edited on the Kindle's touch screen. Optional two-way sync with Todoist puts the grocery list on your phone.

| Weather | Groceries | This week |
|---|---|---|
| ![Weather](docs/weather.png) | ![Groceries](docs/groceries.png) | ![Week](docs/week.png) |

## What it does

- **Weather** from [Open-Meteo](https://open-meteo.com) (free, no key): now, today's range, five-day forecast, sunset.
- **Big clock** that changes on the minute without flashing the screen.
- **Pokémon of the day**, picked to fit the day. Rain brings Water types, storms Electric, fog Ghost, snow Ice.
  Your plans count too: "dinner" in today's events brings Snorlax, "gym" a Fighting type. Holidays have their own
  picks. No repeats until all 1025 have shown. Tap it for a short animation with rain, sparkles or snow.
- **A speech bubble** with the most useful tip for the day: "Umbrella day: 92% rain", "Rain tomorrow", "Brr, grab a jacket".
- **Grocery list**: add items with the on-screen keyboard, tap to tick, hold to edit or delete.
- **This week**: Monday to Sunday at a glance. Type "dentist tue 3pm" and it lands on the right day.
- **Phone sync (optional)**: the grocery list syncs both ways with a free [Todoist](https://todoist.com) project.
- **Battery**: Wi-Fi is on only for a few seconds each hour, never 11 PM–6 AM. Between updates the Kindle sleeps.

## Requirements

- A Kindle with **KOReader** and **KUAL** installed.
- Built and tested on a Kindle Paperwhite 3 (1072 × 1448), firmware 5.16.2.1.1, KOReader v2026.07.1.
  Other models may work; other screen sizes are untested.
- Kindle software updates must be blocked. Fridge refuses to turn on Wi-Fi until they are, so an update can't undo your setup.

## Install

1. Download `fridge.koplugin.zip` from [Releases](../../releases) and unzip it.
2. Plug in the Kindle. If KOReader is open, exit it so the Kindle shows up as a drive.
3. Copy the `fridge.koplugin` folder into `koreader/plugins/` on the Kindle.
4. Eject, then open KOReader. Fridge opens by itself (you can turn that off in the menu).
5. Set your city: **Tools → Fridge → City**.

To update, replace the folder. Your list, events and settings are kept.

## Using it

- **Swipe left/right**: weather → groceries → week.
- **Tap the bottom bar**: update now.
- **Tap the Pokémon**: play its animation.
- **Hold an empty spot**: close Fridge.
- **Menu (Tools → Fridge)**: city, °F, animation, live clock on battery, phone sync, open on start.

### Phone sync with Todoist (optional)

1. Make a free Todoist account and copy your API token: Settings → Integrations → Developer.
2. On the Kindle: **Tools → Fridge → Phone sync**, paste the token. Or save it as `koreader/fridge-todoist.txt` over USB.
3. Tap the bottom bar. A **Groceries** project appears in Todoist (Browse → My Projects).

Add or tick on either side; changes cross over at the next hourly sync. Share the project in Todoist to let others add too.
Your token stays on your Kindle. Treat it like a password.

## Battery

On battery the Kindle wakes once an hour for the weather. The live clock wakes it every minute; turn off
**Live clock on battery** if you want the longest battery life (the time then hides while it sleeps, rather than
showing a wrong time). On a charger it stays awake and costs nothing extra.

## Development

The plugin is plain Lua in `fridge.koplugin/main.lua`. `tests/run.sh` runs it headless inside KOReader's desktop
build at Paperwhite resolution, plays through every page and gesture, and saves screenshots:

```sh
KO=/path/to/koreader tests/run.sh /tmp/fridge-out
```

The sync tests use a fake Todoist server, and the sprite tests use an original stand-in image.

## Credits

Power management adapted from [aimrao/kindle-dashboard](https://github.com/aimrao/kindle-dashboard) (MIT).
Pokémon data from [PokeAPI](https://pokeapi.co); sprites are downloaded by each Kindle from PokeAPI's sprite
repository and are not part of this project. Fonts: Anton and Fira Sans (OFL). See [NOTICE.md](NOTICE.md).

Pokémon and character names are trademarks of Nintendo, Creatures Inc. and GAME FREAK inc. This is a fan project,
not affiliated with or endorsed by them.

## License

MIT. See [LICENSE](LICENSE).
