# <img src="docs/nagi.svg" width="100%" alt="Nagi for KOReader">

**A reading dashboard for Kindle.** Pick up your last book, browse your shelf and see how much you’ve read this week. Nagi runs inside KOReader and works on its own, without SimpleUI.

[![Latest release](https://img.shields.io/github/v/release/someshfengde/nagi-koreader?label=release&color=315e59)](https://github.com/someshfengde/nagi-koreader/releases/latest)
[![Verification](https://github.com/someshfengde/nagi-koreader/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/someshfengde/nagi-koreader/actions/workflows/verify.yml)
[![Downloads](https://img.shields.io/github/downloads/someshfengde/nagi-koreader/total?color=315e59)](https://github.com/someshfengde/nagi-koreader/releases)

**[↓ Download nagi.koplugin.zip](https://github.com/someshfengde/nagi-koreader/releases/latest/download/nagi.koplugin.zip)** · [Install](#install) · [Guide](docs/guide.md) · [Benchmarks](benchmark/README.md) · [What’s new](CHANGELOG.md)

| [![Current book, shelf and today's reading time](docs/home.png)](docs/home.png) | [![Seven days of reading and battery history](docs/stats.png)](docs/stats.png) | [![Reading timer with four presets](docs/timer.png)](docs/timer.png) |
| :---: | :---: | :---: |
| **Home** | **Reading stats** | **Timer** |

*Captured in KOReader’s emulator with sample covers and data. Select a screenshot to enlarge it.*

## Install

You’ll need a Kindle that already runs [KOReader](https://github.com/koreader/koreader).

1. Download **[nagi.koplugin.zip](https://github.com/someshfengde/nagi-koreader/releases/latest/download/nagi.koplugin.zip)** and extract it. Choose the plugin ZIP from the release assets.
2. Exit KOReader, connect your Kindle over USB and copy the **nagi.koplugin** folder into **koreader/plugins/**. Check that the path ends in `koreader/plugins/nagi.koplugin/main.lua`.
3. Eject the Kindle, start KOReader and choose **Tools → Nagi** in the file browser.

Want Nagi every time you start KOReader? Turn on **Tools → Open Nagi at startup**. To return to the native file browser, tap **Library → Files**.

[Upgrading, troubleshooting and uninstalling](docs/guide.md#updating-or-removing-nagi)

## On your Kindle

- **Read** · Tap your current book to resume. Swipe the shelf for more books. Turn on **Nagi reading bars** for a quieter header and a thin progress line above the chapter and page count.
- **Track** · Tap the chart strip to see seven days of reading and 24 hours of battery readings. The filled dot marks today.
- **Focus** · Set a reading timer before opening a book. Take a break with Mini Sudoku, Lanterns or Crest Pairs.
- **Rotate** · In landscape, titles and progress move beside the book covers. [View the landscape screenshot](docs/landscape.png).

<details>
<summary><strong>See landscape, power modes and puzzles</strong></summary>

[![Landscape layout](docs/landscape.png)](docs/landscape.png)

| [![Power modes](docs/power.png)](docs/power.png) | [![Lanterns](docs/lights.png)](docs/lights.png) | [![Mini Sudoku](docs/sudoku.png)](docs/sudoku.png) |
| :---: | :---: | :---: |
| Power modes | Lanterns | Mini Sudoku |

</details>

## Choose a power mode

Tap the battery percentage or open **Tools → Nagi power mode**. Start with **Balanced**.

| Mode | What changes |
| --- | --- |
| **Balanced** | Keeps up to four extra thumbnails so you can swipe back one shelf. |
| **Power save** | Uses text covers and updates the idle clock on interaction. Timers still run. |
| **Performance** | Starts loading covers sooner and keeps up to twelve extra thumbnails. |

Nagi leaves your device’s sleep, Wi-Fi and CPU settings alone. [How the modes work](docs/guide.md#power-and-battery)

## Performance

With 2,000 generated EPUBs, Nagi 3.5 reached its first screen **23% sooner than Nagi 3.4**. It waits to build the native file list until you need it.

| Interface | First screen | Library ready | Live Lua heap |
| --- | ---: | ---: | ---: |
| Stock KOReader | 434 ms | 617 ms | 11.46 MiB |
| CyberUI 1.6.2 | 342 ms | 442 ms | 10.79 MiB |
| Nagi 3.4 | 452 ms | 488 ms | 11.43 MiB |
| **Nagi 3.5** | **348 ms** | **398 ms** | **9.01 MiB** |

Medians from nine emulator launches per configuration after setup. Both times start at launch. Each interface opens its own screens, and the timing differences with CyberUI fall within the study’s noise threshold. These tests don’t measure Kindle battery life. [Full results, samples and reproduction steps](benchmark/README.md)

## Help and development

Nagi targets Kindle with KOReader v2026.07.2. Tests cover Lua on a Kindle and navigation in the desktop emulator. Physical touch targets and other firmware versions still need verification.

[User guide](docs/guide.md) · [Report a bug](https://github.com/someshfengde/nagi-koreader/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/someshfengde/nagi-koreader/issues/new?template=feature.yml) · [Build and test](CONTRIBUTING.md)

Built for [KOReader](https://github.com/koreader/koreader). Thanks to [CyberUI](https://github.com/EmirErtorer/CyberUI.koplugin) for inspiration and [kindle_benchmark](https://github.com/d1-m4ss/kindle_benchmark) for the comparison harness.
