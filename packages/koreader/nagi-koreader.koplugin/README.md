# <img src="docs/nagi.svg" width="100%" alt="Nagi for KOReader">

**A reading dashboard for Kindle.** Pick up your last book, browse your shelf and see how much you’ve read this week. Nagi runs inside KOReader and works on its own, without SimpleUI.

[![Latest release](https://img.shields.io/github/v/release/someshfengde/nagi-koreader?label=release&color=315e59)](https://github.com/someshfengde/nagi-koreader/releases/latest)
[![Verification](https://github.com/someshfengde/nagi-koreader/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/someshfengde/nagi-koreader/actions/workflows/verify.yml)
[![Startup benchmark](https://github.com/someshfengde/nagi-koreader/actions/workflows/benchmark.yml/badge.svg)](https://github.com/someshfengde/nagi-koreader/actions/workflows/benchmark.yml)
[![Downloads](https://img.shields.io/github/downloads/someshfengde/nagi-koreader/total?color=315e59)](https://github.com/someshfengde/nagi-koreader/releases)

**[↓ Download nagi.koplugin.zip](https://github.com/someshfengde/nagi-koreader/releases/latest/download/nagi.koplugin.zip)** · [Install](#install) · [Guide](docs/guide.md) · [Benchmarks](benchmark/README.md) · [What’s new](CHANGELOG.md)

| [![Current book, shelf and today's reading time](docs/home.png)](docs/home.png) | [![Seven days of reading and battery history](docs/stats.png)](docs/stats.png) | [![Reading timer with four presets](docs/timer.png)](docs/timer.png) |
| :---: | :---: | :---: |
| **Home** | **Reading stats** | **Timer** |

[![Landscape layout](docs/landscape.png)](docs/landscape.png)

| [![Power modes](docs/power.png)](docs/power.png) | [![Lanterns](docs/lights.png)](docs/lights.png) | [![Mini Sudoku](docs/sudoku.png)](docs/sudoku.png) |
| :---: | :---: | :---: |
| Power modes | Lanterns | Mini Sudoku |

*Captured in KOReader’s emulator with sample covers and data. Select a screenshot to enlarge it.*

## Install

You’ll need a Kindle that already runs [KOReader](https://github.com/koreader/koreader).

1. Download **[nagi.koplugin.zip](https://github.com/someshfengde/nagi-koreader/releases/latest/download/nagi.koplugin.zip)** and extract it. Choose the plugin ZIP from the release assets.
2. Exit KOReader, connect your Kindle over USB and copy the **nagi.koplugin** folder into **koreader/plugins/**. Check that the path ends in `koreader/plugins/nagi.koplugin/main.lua`.
3. Eject the Kindle, start KOReader and choose **Tools → Nagi** in the file browser.

Want Nagi every time you start KOReader? Turn on **Tools → Open Nagi at startup**. To return to the native file browser, tap **Library → Files**.

[Upgrading, troubleshooting and uninstalling](docs/guide.md#updating-or-removing-nagi)

## Quick settings

**Swipe down from the top edge** on Home, in Library or inside a book. Tap a light bar or drag and release. Swipe up or tap outside to close. A top tap in a book keeps KOReader’s normal behavior.

Tap the **book title** to resume from the shelf or open page previews while reading. **Edit shortcut** changes the bottom-left tile separately for the shelf and reader.

| [![Quick settings while reading](docs/quick-reader.png)](docs/quick-reader.png) | [![Quick settings on Home in landscape](docs/quick-home.png)](docs/quick-home.png) |
| :---: | :---: |
| In a book | Home and Library |

[Controls and gesture settings](docs/guide.md#quick-settings) · Inspired by [QuickMenu](https://github.com/jbreizh/quickmenu.koplugin), [KindleUI](https://github.com/nessnos/KindleUI.koplugin) and [ZenOS](https://github.com/xZenLabs/zen-os).

## Reading bars

Tap **‹ Home** to save your place and return to the shelf. Tap **Menu** for the table of contents, bookmarks or a page jump. The 30 px title and clock stay the same size when you rotate the screen.

| [![Portrait reading bars](docs/reader.png)](docs/reader.png) | [![Reading shortcuts](docs/shortcuts.png)](docs/shortcuts.png) |
| :---: | :---: |
| Reading | Menu |

[![Landscape reading bars](docs/reader-wide.png)](docs/reader-wide.png)

### Back to Home from a book

KOReader saves your place when you leave a book. If the footer is hidden, tap the top of the page and choose **Tools → Nagi Home**. With Nagi set to open at startup, the **house icon** in the top menu also takes you home.

## On your Kindle

- **Read** · Tap your current book to resume. Swipe the shelf for more books. Turn on **Nagi reading bars** for a quieter header and a thin progress line above the chapter and page count.
- **Track** · Tap the chart strip to see seven days of reading and 24 hours of battery readings. The filled dot marks today.
- **Focus** · Set a reading timer before opening a book. Take a break with Mini Sudoku, Lanterns or Crest Pairs.
- **Rotate** · In landscape, titles and progress move beside the book covers.

## Choose a power mode

Tap the battery percentage or open **Tools → Nagi power mode**. Start with **Balanced**.

| Mode | What changes |
| --- | --- |
| **Balanced** | Keeps up to four extra thumbnails so you can swipe back one shelf. |
| **Power save** | Uses text covers and updates the idle clock on interaction. Timers still run. |
| **Performance** | Starts loading covers sooner and keeps up to twelve extra thumbnails. |

Nagi leaves your device’s sleep, Wi-Fi and CPU settings alone. [How the modes work](docs/guide.md#power-and-battery)

## Performance

### 2,000 generated EPUBs

| Interface | First screen | Library ready | Live Lua heap |
| --- | ---: | ---: | ---: |
| Stock KOReader | 446.19 ms | 628.89 ms | 11.421 MiB |
| CyberUI 1.7.1 | 360.78 ms | 438.40 ms | 10.422 MiB |
| Nagi 3.9.0 | 355.52 ms | 400.75 ms | 9.150 MiB |

Nagi checks the folder for changes and reuses the saved shelf order on repeat launches. Medians cover 15 emulator launches per interface after setup. Both times start at launch. Each interface opens its own library view. Small timing differences can vary between runs. These tests don’t measure Kindle battery life.

[50 and 2,000 books, samples and methodology](benchmark/README.md) · [Automated release benchmarks](https://github.com/someshfengde/nagi-koreader/actions/workflows/benchmark.yml)

## Help and development

Nagi targets Kindle with KOReader v2026.07.2. Tests cover Lua on a Kindle and navigation in the desktop emulator. Physical touch targets and other firmware versions still need verification.

[User guide](docs/guide.md) · [Report a bug](https://github.com/someshfengde/nagi-koreader/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/someshfengde/nagi-koreader/issues/new?template=feature.yml) · [Build and test](CONTRIBUTING.md)

Built for [KOReader](https://github.com/koreader/koreader). Thanks to [CyberUI](https://github.com/EmirErtorer/CyberUI.koplugin) for inspiration and [kindle_benchmark](https://github.com/d1-m4ss/kindle_benchmark) for the comparison harness.

**Co-authors** · [Somesh Fengde](https://github.com/someshfengde) and OpenAI Codex (AI coding assistant).
