<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Levels (Tonwerte) for KOReader

**Your own tone curve for comics.**<br>
Adjust shadows, midpoint and lights, like in an image editor.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-comic-levels?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-comic-levels/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-comic-levels/releases/latest/download/tonwerte.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

> **Status: prototype / beta.** It runs on a Kobo Libra Colour, but the settings are still being tuned.

## What it does

- **Full control.** Lighten or darken shadows, lights and mid-tones separately.
- **More contrast in one tap.** Let the plugin suggest an S-curve.
- **Ready to use.** It ships with values tried out on a Kobo Libra Colour.
- **Quick comparison.** Switch it on and off with a gesture.
- **Works with [Comic Panel Zoom](https://github.com/Akrota/koreader-comic-panel-zoom)** and survives updates, because it doesn't change any KOReader files.
- **English and German:** the plugin follows KOReader's language.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/menu.png" width="260" alt="Levels menu: shadows, midpoint, lights, mid-tones"><br><sub>Levels menu: shadows, midpoint, lights, mid-tones</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/protect-shadows.png" width="260" alt="Protect shadows: off, light, strong"><br><sub>Protect shadows: off, light, strong</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/how-it-works.png" width="260" alt="Help text for midpoint, shadows, lights, mid-tones"><br><sub>Help text for midpoint, shadows, lights, mid-tones</sub></td></tr>
</table>

</div>

<details>
<summary><b>Ready to use</b></summary>

The plugin ships with settings that the owner tried on a Kobo Libra Colour and likes: **midpoint 160, shadows -45, lights +10, mid-tones 0.9, protect shadows light**. They apply as soon as the plugin is installed. Screens differ, so adjust them to taste, or choose "Reset all to neutral" for no effect.

</details>

<details>
<summary><b>All features in detail</b></summary>

- **Midpoint** (30 to 225, default 160): splits shadows and lights. The midpoint itself keeps its brightness.
- **Shadows** (-100 to +100): lightens (above 0) or darkens (below 0) the tones between black and the midpoint.
- **Lights** (-100 to +100): lightens or darkens the tones between the midpoint and white.
- **Suggest an S-curve (more contrast):** one tap sets shadows -30, lights +30, midpoint 128.
- **Mid-tones** (0.5 to 1.6, default 0.9): lightens or darkens everything in between evenly (below 1.0 darker).
- **Protect shadows** (off / light / strong): the darkest tones don't block up.
- **On/off switch** and a **gesture** "Levels on/off" for a quick before/after comparison.
- **Recommended values (default):** back to the values the plugin ships with.
- **Reset all to neutral.**
- The settings apply to all comics alike (not per comic), so pages don't look different from each other.

</details>

<details>
<summary><b>Settings</b></summary>

Open a comic, then go to: top menu → tools icon (wrench) → **Levels** (in a German KOReader: **Tonwerte**).

- **Levels on** (main switch; off = pages as without the plugin, the values are kept)
- **Shadows**
- **Midpoint**
- **Lights**
- **Suggest an S-curve (more contrast)**
- **Mid-tones**
- **Protect shadows** (off, light, strong)
- **Reset all to neutral**
- **How does it work?** (short explanation)

Long-press an entry for its help text. For the gesture: Settings → Taps and gestures → Gesture manager → "Levels on/off".

KOReader's own sliders (for example contrast) apply first, so it is best to leave KOReader's contrast at 1.0.

</details>

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-comic-levels/releases/latest/download/tonwerte.koplugin.zip) and unpack it. Older versions are under [Releases](../../releases).
2. Copy the folder **`tonwerte.koplugin`** to KOReader's `plugins` folder. On a Kobo, that is `.adds/koreader/plugins/`.
3. Restart KOReader.

<details>
<summary><b>How it works</b></summary>

All settings are combined into **one lookup table** with 256 entries (one per brightness value). Each freshly drawn page is run through this table once, colour channel by colour channel. That is fast: there is no per-pixel calculation, only a lookup. Order: curve (midpoint, shadows, lights), then mid-tones, then protect shadows.

If a page ever takes unusually long (more than 3 seconds), the plugin resets LuaJIT's compiler and writes a note to the log. The time of each page is logged as "Tonwerte: page ... s".

</details>

<details>
<summary><b>Known limitation</b></summary>

If only one side is bent (for example only the shadows), the curve has a slight kink at the midpoint. With soft gradients it may be visible; with a symmetrical S-curve it is not. A smoother transition is possible if it turns out to matter.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh against ghosting, dark borders and a clock for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-by-panel view (fork of JorgeTheFox's plugin)</td></tr>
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

Kobo Libra Colour with KOReader 2026.07.1 and ZenOS.

## Who made this

The code was written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this repository came up with the idea, tested the plugin on a Kobo and gave feedback, but did not write the code.

There is no warranty and no guaranteed support. Bug reports are welcome as [issues](../../issues). Please attach `crash.log` from the KOReader folder.

## License

[MIT](LICENSE)

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

Ein KOReader-Plugin mit einer eigenen Tonwertkurve für Comics, wie in einer Bildbearbeitung. Schwarz bleibt Schwarz, Weiß bleibt Weiß. Dazwischen lässt sich ein Mittelpunkt verschieben, und Schatten und Lichter lassen sich getrennt heller oder dunkler machen, zum Beispiel für eine S-Kurve mit mehr Kontrast.

- Gedacht für Farb- und Graustufenseiten von Comics. Beides wird umgerechnet.
- Es ändert keine KOReader-Dateien und übersteht daher Updates.
- Es arbeitet mit [Comic Panel Zoom](https://github.com/Akrota/koreader-comic-panel-zoom) zusammen: Das Plugin lässt den Aufruf zum Zeichnen der Seite in der Form, die Panel Zoom erwartet.

**Stand: Prototyp / Beta.** Es läuft auf einem Kobo Libra Colour, die Einstellungen werden aber noch abgestimmt.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
