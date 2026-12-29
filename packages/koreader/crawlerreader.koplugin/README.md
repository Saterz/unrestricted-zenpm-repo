# Crawler Reader

**Reading as a dungeon crawl – a small, silly KOReader plugin.**
Every page you read earns XP. Level up, fight bosses, descend floors, open loot boxes and unlock achievements.

> **Heads-up:** This plugin was written entirely by **Claude**, an AI by Anthropic, as a joke for one reader who didn't want to keep it to himself. It works, but it is a fun side project and **will most likely not be developed further**. Issues and pull requests may not get an answer – feel free to fork it.

🇩🇪 [Deutsche Version weiter unten](#deutsch)

<p align="center">
  <img src="docs/status-mockup.png" alt="Status window (mockup)" width="420"><br>
  <sub>Mockup of the status window – the real one uses your KOReader fonts.</sub>
</p>

## Features

- **XP per page** – 1 XP for every page you actually read. Page turns faster than 3 seconds, jumps and going backwards don't count.
- **Levels** – each level needs a few more pages than the last. Every level-up drops a loot box.
- **Bosses** – every 50 pages a boss appears (*The Footnote Hydra*, *The Spoiler Goblin*, …). Every page is a hit. Beat it within one reading session – close the book or let the device sleep and it heals back to full.
- **Floors** – a weekly page goal (150 / 300 / 500 / 800). Reach it and you find the stairs to the next floor, where bosses are tougher. Miss it and the floor "collapses" – no penalty, new week.
- **Loot boxes** – Bronze, Silver, Gold and Platinum. They contain XP, sometimes a title (*"Page Turner Without Pants"*), and always a useless item (*"A rock. It is a very good rock."*). Finishing a book drops a Platinum box.
- **19 achievements** – Night Owl, Marathon, A Week in the Dungeon, Series Addict, …
- **Followers** – a meaningless number that goes up as you read. Very important.
- English and German, picked automatically from your KOReader language.
- Colour accents on colour e-readers (stays correct in night mode), plain black on B/W screens.

## Installation

1. Download `crawlerreader.koplugin.zip` from the [Releases](../../releases) page.
2. Unzip it and copy the `crawlerreader.koplugin` folder into KOReader's `plugins` folder:
   - Kobo: `.adds/koreader/plugins/`
   - Kindle: `koreader/plugins/`
   - Android: `koreader/plugins/`
3. Restart KOReader.

## Usage

- **Menu:** Tools (🔧) → **Crawler Reader** → status, achievements, open loot box, weekly goal, notifications, reset, about.
- **Gesture:** Settings → Taps and gestures → Gesture manager → pick a gesture → General → **Crawler status**.
- Small events (level-ups, achievements) show as a short notification at the top; big ones (boss, new floor, finished book) as a popup that closes itself after 5 seconds. Both can be turned down in the menu.

Progress is stored in `koreader/settings/crawlerreader.lua`, so it is included in any backup of your settings folder.

## License

MIT – see [LICENSE](LICENSE).

---

<a name="deutsch"></a>
## 🇩🇪 Deutsch

**Lesen als Dungeon-Crawl – ein kleines, albernes KOReader-Plugin.**
Jede gelesene Seite bringt XP. Steig Stufen auf, besiege Bosse, steig Ebenen hinab, öffne Lootboxen und schalte Erfolge frei.

> **Hinweis:** Dieses Plugin wurde komplett von **Claude** geschrieben, einer KI von Anthropic – als Gag für einen Leser, der es nicht für sich allein behalten wollte. Es funktioniert, ist aber ein Spaßprojekt und **wird vermutlich nicht weiterentwickelt**. Issues und Pull Requests bekommen eventuell keine Antwort – forken ist ausdrücklich erlaubt.

### Features

- **XP pro Seite** – 1 XP für jede wirklich gelesene Seite. Unter 3 Sekunden pro Seite, Sprünge und Zurückblättern zählen nicht.
- **Stufen** – jede Stufe braucht etwas mehr Seiten. Jeder Aufstieg bringt eine Lootbox.
- **Bosse** – alle 50 Seiten erscheint ein Boss (*Die Fußnoten-Hydra*, *Der Spoiler-Goblin*, …). Jede Seite ist ein Treffer. Besiege ihn in einer Lese-Session – klappst du das Buch zu oder schläft das Gerät ein, heilt er sich vollständig.
- **Ebenen** – ein wöchentliches Seitenziel (150 / 300 / 500 / 800). Schaffst du es, findest du die Treppe zur nächsten Ebene, wo die Bosse zäher sind. Sonst „stürzt die Ebene ein“ – ohne Strafe, neue Woche.
- **Lootboxen** – Bronze, Silber, Gold und Platin. Drin sind XP, manchmal ein Titel (*„Seitenwender ohne Hose“*) und immer ein nutzloses Item (*„Ein Stein. Es ist ein sehr guter Stein.“*). Ein beendetes Buch bringt eine Platin-Box.
- **19 Erfolge** – Nachteule, Marathon, Eine Woche im Dungeon, Serienjunkie, …
- **Follower** – eine bedeutungslose Zahl, die beim Lesen wächst. Sehr wichtig.
- Englisch und Deutsch, automatisch nach deiner KOReader-Sprache.
- Farbakzente auf Farb-E-Readern (auch im Nachtmodus korrekt), schlichtes Schwarz auf S/W-Displays.

### Installation

1. `crawlerreader.koplugin.zip` unter [Releases](../../releases) herunterladen.
2. Entpacken und den Ordner `crawlerreader.koplugin` in den `plugins`-Ordner von KOReader kopieren (Kobo: `.adds/koreader/plugins/`).
3. KOReader neu starten.

### Bedienung

- **Menü:** Werkzeuge (🔧) → **Crawler Reader**
- **Geste:** Einstellungen → Tippen und Gesten → Gestenmanager → Geste wählen → Allgemein → **Crawler-Status**

Der Fortschritt liegt in `koreader/settings/crawlerreader.lua` und ist damit in jedem Backup des Settings-Ordners enthalten.

### Lizenz

MIT – siehe [LICENSE](LICENSE).
