<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Folder to Series for KOReader

**Turn comic folders into series with volume numbers.**<br>
One stack per series instead of a pile of folders.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-folder-to-series?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-folder-to-series/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-folder-to-series/releases/latest/download/ordnerzureihe.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

> **Status: prototype / beta.** It moves and deletes files. Read "Important" first and try it on a small folder.

## What it does

- **Sorts itself.** The folder name becomes the series, the volume number comes from the file name.
- **Tidies up.** Comics move one level up and the empty folder is removed.
- **Also for loose comics.** Finds the series in mixed folders.
- **Preview first.** You see what will happen, and nothing happens without your tap.
- **Keeps your place.** Reading position and notes move along.
- **English and German:** the plugin follows KOReader's language.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/folder-dialog.png" width="260" alt="Long-press dialog on a folder with the added buttons"><br><sub>Long-press dialog on a folder with the added buttons</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/preview.png" width="260" alt="Preview before combining a folder as a series"><br><sub>Preview before combining a folder as a series</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/menu.png" width="260" alt="Tools menu entries for the open folder"><br><sub>Tools menu entries for the open folder</sub></td></tr>
</table>

</div>

<details>
<summary><b>All features in detail</b></summary>

- **Combine as series:** the folder name becomes the series, the volume number comes from the file name (`#22`, `Vol. 105`, `Band 7`, `v01`, `Volume 2` and so on). Brackets such as years are skipped.
- **Combine subfolders as series:** for a parent folder like `comics`: every subfolder becomes its own series. Folders whose file names look like different titles (not one series) are skipped as collections.
- **Detect series in loose comics:** for mixed folders. The series comes from the comic file (ComicInfo.xml) or the file name. Either "Set + move" (one level up) or "Only set" (comics stay where they are).
- **Bring a series here:** pick a series from the list the library knows, and all its comics from all folders are moved into the current folder.
- **Preview first:** every action shows what will happen, and nothing happens without your tap. "Choose …" lets you deselect single series.
- **Existing series are respected:** comics that already have a series are skipped. If a series already exists (for example "Batman"), it is extended with the same spelling.
- Reading position, notes and the library entry move along with each comic.
- Menus and texts are in German or English, following KOReader's language.

</details>

<details>
<summary><b>More screenshots</b></summary>

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/preview-subfolders.png" width="260" alt="Preview for combining several subfolders"><br><sub>Preview for combining several subfolders</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/preview-loose.png" width="260" alt="Series found among loose comics"><br><sub>Series found among loose comics</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/how-it-works.png" width="260" alt="Help text"><br><sub>Help text</sub></td></tr>
</table>

</details>

## Important

- **Files are moved.** Comics are renamed into the folder one level up, like KOReader's cut and paste. Reading position and notes (the `.sdr` data), history and collections are moved along, and the library database row (including the cover) goes with the comic.
- **Nothing is overwritten.** If a file with the same name already exists at the target, the comic stays where it is.
- **Only empty folders are deleted,** and only after a move. A folder that still contains anything stays.
- **"Never delete this folder"** protects a folder: series inside are still moved up, but the folder itself is kept. Use it for folders you want to keep, for example your main comics folder.
- A series needs at least 2 comics. Single comics stay as they are.
- The series is stored like KOReader's "Book information" edit (custom metadata). The original comic files are not changed.
- Try it on a copy or a small folder first. There is no undo.

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-folder-to-series/releases/latest/download/ordnerzureihe.koplugin.zip) and unpack it. Older versions are under [Releases](../../releases).
2. Copy the folder **`ordnerzureihe.koplugin`** to KOReader's `plugins` folder. On a Kobo, that is `.adds/koreader/plugins/`.
3. Restart KOReader.

## Usage

**In the library, long-press a folder.** The plugin adds these buttons: "Combine as series", "Combine subfolders as series" (only if the folder has subfolders), "Detect series in loose comics", "Bring a series here …" and "Never delete this folder" (or "Allow deleting this folder again").

**Or through the menu,** for the folder that is currently open in the library: top menu → tools icon (wrench) → **Folder to series**:

- **Combine "…" as series**
- **Combine subfolders of "…" as series**
- **Detect series in loose comics in "…"**
- **Bring a series to "…" …**
- **Never delete "…"** (checkbox)
- **How does it work?** (short explanation)

In the preview, "Change name" lets you type another series name. In multi-series previews, "Choose …" lets you tick or untick each series.

<details>
<summary><b>ZenOS</b></summary>

- The plugin reads series from the library database, which ZenOS uses for its series view, and refreshes ZenOS' saved folder view after changes.
- ZenOS shows buttons from plugins in the long-press menu only if **ZenOS settings → Library → Context menu → "Plugin actions"** is switched on (off by default). The menu entry **Folder to series** in the tools menu works without it.
- ZenOS does not stack a folder that contains only one series and no loose books. That is ZenOS' own behaviour, not a plugin error.
- After moving many comics, the library may take a moment to read the covers and stack the series.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh against ghosting, dark borders and a clock for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tone curve for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-by-panel view (fork of JorgeTheFox's plugin)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Double pages with detection (fork of KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Convert comics, PDF and EPUB to CBZ on the device</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive as a cloud library</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoiler-free AI recap for books</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Guitar tabs and chords for e-ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>Keep Wi-Fi on while charging</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Gesture for the ZenOS page browser</td></tr>
</table>

## Tested on

Kobo Libra Colour with KOReader 2026.07.1 and ZenOS.

The `tests` folder holds the automated test used during development (`2-ozr-test.lua`). It needs a KOReader test environment.

## Who made this

The code was written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this repository came up with the idea, tested the plugin on a Kobo and gave feedback, but did not write the code.

There is no warranty and no guaranteed support. Bug reports are welcome as [issues](../../issues). Please attach `crash.log` from the KOReader folder.

## License

[MIT](LICENSE)

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

Ein KOReader-Plugin, das Comic-Ordner zu **Reihen mit Bandnummern** macht. Liegen deine Comics in Ordnern wie `Akira/Akira 01.cbz`, trägt das Plugin für jeden Comic Reihe und Nummer ein, schiebt die Comics eine Ebene höher und löscht den leeren Ordner. Bibliotheken, die Reihen als Stapel zeigen (zum Beispiel ZenOS), zeigen dann einen Stapel pro Reihe statt eines Ordners.

**Status: Prototyp / Beta.** Das Plugin verschiebt und löscht Dateien. Lies zuerst „Wichtig“ und probiere es an einem kleinen Ordner aus.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
