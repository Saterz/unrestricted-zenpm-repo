<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Comic Panel Zoom for KOReader

**Read comics and manga panel by panel.**<br>
With automatic panel detection.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-comic-panel-zoom?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-comic-panel-zoom/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-comic-panel-zoom/releases/latest/download/comicpanelzoom.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

> **Based on [Dynamic Panel Zoom](https://github.com/JorgeTheFox/koreader-dynamic-panelzoom) by [JorgeTheFox](https://github.com/JorgeTheFox)** (MIT license).
> The panel detection, the panel viewer and the basic idea all come from the original. This is an unofficial, renamed and extended version. All credit for the original plugin goes to its authors. If you like it, please star the original too.

## What it does

- **Panel by panel.** Long-press a panel and tap your way through the comic.
- **Page overview.** Swipe up to see the whole page with a frame around the current panel.
- **Comics and manga.** Reading direction per comic, with a default for new ones.
- **Less ghosting.** A refresh on every panel change, if you like.
- **All in one menu.** The settings are in KOReader's own panel zoom menu.
- **English and German:** the plugin follows KOReader's language.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/menu.png" width="260" alt="Panel zoom menu: reading direction, gestures, refresh on panel change, free zoom"><br><sub>Panel zoom menu: reading direction, gestures, refresh on panel change, free zoom</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/how-it-works.png" width="260" alt="Help text explaining the panel view and its taps"><br><sub>Help text explaining the panel view and its taps</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/panel-view.png" width="260" alt="Panel view settings: surroundings, background, full page, small panels, padding"><br><sub>Panel view settings: surroundings, background, full page, small panels, padding</sub></td></tr>
</table>

</div>

<details>
<summary><b>What's different from the original</b></summary>

- It works with KOReader 2026.07.1 and later. The fix comes from the original project's code but was never released.
- It is renamed (folder, plugin name and internal module `cpz_panel_viewer.lua`), so it never collides with updates of the original.
- New features:
  - It starts at the panel you long-pressed.
  - A page overview by swiping, optionally with a frame around the current panel.
  - Mask on/off by swiping.
  - Black, white or automatic background.
  - Refresh on panel change against ghosting.
  - Reading direction per comic plus a default for new comics.
  - The full page can be shown before the first and/or after the last panel.
  - Adjustable minimum panel size.
  - KOReader's edge gestures and the [LiveLight](https://github.com/ironicsans/livelight.koplugin) plugin keep working in the panel view.
  - The menus can be opened from the panel view.
  - German menu texts.
- Bug fixes: an emergency exit (tapping the centre always closes the viewer), and panels are no longer skipped during preloading.

</details>

<details>
<summary><b>Settings (panel zoom menu)</b></summary>

- **Reading direction:** "This comic" is saved in the book, plus a "default for new comics".
- **Gestures:** overview, frame and mask swipe can each be switched off.
- **Refresh on panel change** (same layout as Comic Display): always KOReader's normal page-turn refresh, KOReader's dithering switch applies too. On top: *Clean* (second refresh: every panel, every 2nd/3rd/5th, first panel of each page) or *Fast* (automatic dithering), with automatic mode (only colourful panels, optionally dark black-and-white panels, experimental).
- **Panel view:** show surroundings, full page before and/or after the panels, minimum panel size (1/8 to 1/16 of the page), background (white, black, automatic), border.

The settings are stored in `koreader/settings/comicpanelzoom.json`, so updates of the plugin folder don't delete them.

</details>

<details>
<summary><b>More screenshots</b></summary>

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/refresh-menu.png" width="260" alt="Refresh on panel change: clean, fast, automatic, how often"><br><sub>Refresh on panel change: clean, fast, automatic, how often</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/refresh-help.png" width="260" alt="Help text on the two refresh modes"><br><sub>Help text on the two refresh modes</sub></td></tr>
</table>

</details>

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-comic-panel-zoom/releases/latest/download/comicpanelzoom.koplugin.zip) and unpack it. Older versions are under [Releases](../../releases).
2. The following must **not** be in KOReader's `plugins` folder: the original `dynamic_panelzoom.koplugin` and PanelsPlus. All three replace KOReader's panel zoom and would overwrite each other.
3. Copy the folder **`comicpanelzoom.koplugin`** to KOReader's `plugins` folder. On a Kobo, that is `.adds/koreader/plugins/`.
4. Restart KOReader.

## Usage

1. Open a comic and set zoom to "full page" and view to "page" (not continuous).
2. Go to: top menu → document tab → Panel zoom → turn on **Allow panel zoom**. All settings are there too.
3. To open the panel view, long-press a panel.

In the panel view:

| Action | Effect |
| --- | --- |
| Tap right or left edge | Next or previous panel. At the end of the page it goes on to the next page automatically. |
| Tap the centre | Back to the page |
| Long-press | Free zoom |
| Swipe up / down | Full-page overview / back to the panel |
| Swipe left / right | Mask on/off |
| Tap top centre / bottom centre | KOReader's main menu / settings menu |
| Drag along the left or right edge | Brightness or warmth, as in normal reading |

<details>
<summary><b>Works well with</b></summary>

- [Comic Display](https://github.com/Akrota/koreader-comic-display): refresh against ghosting and dark borders beside the page.
- [Comic Dual Page](https://github.com/Akrota/koreader-comic-dual-page): two pages side by side in landscape.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh against ghosting, dark borders and a clock for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tone curve for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Double pages with detection (fork of KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Convert comics, PDF and EPUB to CBZ on the device</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic folders to series with volume numbers</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive as a cloud library</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoiler-free AI recap for books</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Guitar tabs and chords for e-ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>Keep Wi-Fi on while charging</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Gesture for the ZenOS page browser</td></tr>
</table>

## Tested on

Kobo Libra Colour with KOReader 2026.07.1 (also with ZenOS).

## Who made this

- **Original plugin:** [JorgeTheFox](https://github.com/JorgeTheFox) and the contributors of [koreader-dynamic-panelzoom](https://github.com/JorgeTheFox/koreader-dynamic-panelzoom).
- **Changes in this version:** written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this repository suggested the features, tested on a Kobo and gave feedback, but did not write the code.

Please report problems with this version [here](../../issues), not to the original project. There is no warranty and no guaranteed support.

## License

[MIT](LICENSE). The original copyright notice is kept unchanged.

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

> **Basiert auf [Dynamic Panel Zoom](https://github.com/JorgeTheFox/koreader-dynamic-panelzoom) von [JorgeTheFox](https://github.com/JorgeTheFox)** (MIT-Lizenz).
> Die Panel-Erkennung, die Panel-Ansicht und die Grundidee stammen vom Original. Dies ist eine inoffizielle, umbenannte und erweiterte Fassung. Alle Credits für das Original-Plugin gehören seinen Autoren. Wenn es dir gefällt, gib bitte auch dem Original einen Stern.

Eine Panel-für-Panel-Ansicht für Comics und Manga mit automatischer Panel-Erkennung. Alle Einstellungen stehen im normalen Panel-Zoom-Menü von KOReader.

### Was anders ist als im Original

- Es läuft mit KOReader ab 2026.07.1. Der Fix stammt aus dem Code des Original-Projekts, wurde aber nie veröffentlicht.
- Es ist umbenannt (Ordner, Plugin-Name und internes Modul `cpz_panel_viewer.lua`) und kollidiert deshalb nie mit Updates des Originals.
- Neue Funktionen:
  - Start beim angetippten Panel.
  - Seitenübersicht per Wischen, auf Wunsch mit Rahmen um das aktuelle Panel.
  - Maske an/aus per Wischen.
  - Schwarzer, weißer oder automatischer Hintergrund.
  - Refresh beim Panelwechsel gegen Ghosting.
  - Leserichtung pro Comic plus Standard für neue Comics.
  - Ganze Seite vor dem ersten und/oder nach dem letzten Panel.
  - Einstellbare Mindestgröße für Panels.
  - KOReaders Rand-Gesten und das Plugin [LiveLight](https://github.com/ironicsans/livelight.koplugin) funktionieren auch in der Panel-Ansicht.
  - Menüs lassen sich aus der Panel-Ansicht öffnen.
  - Deutsche Menütexte.
- Fehlerbehebungen: ein Notausgang (Tipp in die Mitte schließt immer) und keine übersprungenen Panels mehr beim Vorladen.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
