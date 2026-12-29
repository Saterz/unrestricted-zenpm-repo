<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Zen page browser gesture for KOReader

**Open the ZenOS page browser with any gesture.**<br>
Only useful with ZenOS.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-zen-page-browser-gesture?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-zen-page-browser-gesture/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-zen-page-browser-gesture/releases/latest/download/zenbrowsergesture.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Setup guide**](#setup) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

## What it does

ZenOS opens its page browser (the overview with page previews, slider and view switcher) only by swiping up. If you switch that off in ZenOS so that swiping up opens KOReader's bottom menu again, you can no longer reach the page browser. This plugin adds a gesture action for it, which you can put on any gesture you like.

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-zen-page-browser-gesture/releases/latest/download/zenbrowsergesture.koplugin.zip) and unpack it. Older versions are under [Releases](../../releases).
2. Copy the folder **`zenbrowsergesture.koplugin`** to KOReader's `plugins` folder. On a Kobo, that is `.adds/koreader/plugins/`.
3. Restart KOReader.

## Setup

1. In ZenOS (Settings → Reading mode), switch "Zen page browser" off and "Enable swipe from bottom" on. Swiping up then opens KOReader's bottom menu again.
2. Open a book or comic, then go to: top menu → gear icon → Taps and gestures → Gesture manager. Pick a gesture, and in the reader actions choose **"Zen page browser"**.

The action only works while reading, not in the library.

<details>
<summary><b>How it works</b></summary>

The plugin calls ZenOS' own function for opening the page browser. It doesn't change any ZenOS settings. If a ZenOS update changes this internal function, the gesture shows "The Zen page browser was not found" instead of crashing. In that case, please open an [issue](../../issues).

ZenOS is a separate project. This plugin is not affiliated with it.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh against ghosting, dark borders and a clock for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tone curve for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-by-panel view (fork of JorgeTheFox's plugin)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Double pages with detection (fork of KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Convert comics, PDF and EPUB to CBZ on the device</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic folders to series with volume numbers</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive as a cloud library</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoiler-free AI recap for books</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Guitar tabs and chords for e-ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>Keep Wi-Fi on while charging</td></tr>
</table>

## Tested on

Kobo Libra Colour with KOReader 2026.07.1 and ZenOS.

## Who made this

The code was written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this repository came up with the idea, tested the plugin on a Kobo and gave feedback, but did not write the code.

There is no warranty and no guaranteed support. Bug reports are welcome as [issues](../../issues). Please attach `crash.log` from the KOReader folder.

## License

[MIT](LICENSE)

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

**Nur mit ZenOS sinnvoll.**

ZenOS öffnet seinen Seitenbrowser (die Übersicht mit Seitenvorschau, Schieberegler und Ansicht-Umschalter) nur über „Wischen nach oben“. Schaltet man das in ZenOS aus, damit Wischen nach oben wieder KOReaders unteres Menü öffnet, kommt man nicht mehr an den Seitenbrowser heran. Dieses Plugin fügt dafür eine Gesten-Aktion hinzu, die du auf eine beliebige Geste legen kannst.

### Einrichten

1. In ZenOS (Einstellungen → Lesemodus) „Zen-Seitenbrowser“ aus- und „Wischen von unten aktivieren“ einschalten. Dann öffnet Wischen nach oben wieder KOReaders unteres Menü.
2. Ein Buch oder einen Comic öffnen, dann: oberes Menü → Zahnrad → Tippen und Gesten → Gestenverwaltung. Eine Geste wählen und bei den Aktionen für den Lesemodus **„Zen-Seitenbrowser“** auswählen.

Die Aktion funktioniert nur beim Lesen, nicht in der Bibliothek.

### Wie es funktioniert

Das Plugin ruft ZenOS' eigene Funktion zum Öffnen des Seitenbrowsers auf. ZenOS-Einstellungen werden nicht verändert. Ändert ZenOS in einem Update diese interne Funktion, meldet die Geste „Zen-Seitenbrowser wurde nicht gefunden“, statt abzustürzen. Dann bitte ein [Issue](../../issues) anlegen.

ZenOS ist ein eigenständiges Projekt. Dieses Plugin gehört nicht dazu.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
