# Goodnight Book

A [KOReader](https://koreader.rocks) plugin that replaces the plain **"Closing book…"** notice with rotating goodnight messages themed on your favorite book series.

> *Mischief Managed* · *Camp Half-Blood Lights Out* · *Winter Is Coming* · *Etc...*

<img width="318" height="424" alt="FileManager_2026-12-08_082205" src="https://github.com/user-attachments/assets/1d67d7af-8f4b-46ed-b275-b646b5c99d23" />

Pick one series or mix as many as you like, choose how they rotate, and set how long each message stays on screen. Twenty-two series are included, with up to 50 messages each. No message is repeated across series.

> **Requires the [SimpleUI plugin](https://github.com/doctorhetfield-cmd/simpleui.koplugin).**
> Goodnight Book works through the "Closing book…" notice that SimpleUI draws. It does not change KOReader's stock behavior on its own.

## Features

- 22 book-series themes with up to 50 messages each, and no line repeated across series
- Choose any combination of series from a checklist in the menu
- Three rotation modes: **Interleaved**, **One Series at a Time**, and **Shuffle**
- Adjustable display time, from SimpleUI's own timing up to 5 seconds
- **Preview Message** to see a random message from your selected series without closing a book
- Built-in **Check For Update**
- Your series, rotation mode, and place in each series are saved between restarts and survive updates
- No SimpleUI files are edited. Disable or remove the plugin and everything goes back to normal

## Series included

| | | |
|---|---|---|
| Artemis Fowl | The Baby-Sitters Club | The Chronicles of Narnia |
| Diary of a Wimpy Kid | Discworld | Dune |
| Dungeon Crawler Carl | Ender's Game | A Game of Thrones |
| Harry Potter | The Hitchhiker's Guide to the Galaxy | The Hunger Games |
| Keeper of the Lost Cities | The Last Kids on Earth | The Lord of the Rings |
| The Mysterious Benedict Society | The Penderwicks | Percy Jackson & the Olympians |
| Redwall | A Series of Unfortunate Events | Warriors |
| The Wheel of Time | More to Come... | Requests Welcome... |

## Requirements

- The latest version of KOReader
- The **SimpleUI** plugin ([v3.1.1](https://github.com/doctorhetfield-cmd/simpleui.koplugin) was used for development), installed and enabled
- In SimpleUI's Home Screen settings, **Closing Book Notice** turned on (set to *Always*, or *Gesture only* if you close books with a gesture)
- SimpleUI's option to show the book cover when closing turned **off**, because the cover replaces the notice

## Installation

1. Download `goodnightbook.koplugin.zip` from the [Releases](https://github.com/WBlack79/goodnightbook.koplugin/releases) page and extract it. You get a folder named `goodnightbook.koplugin`.
2. Connect your e-reader and open the `koreader` folder.
3. Copy the **`goodnightbook.koplugin` folder** into `koreader/plugins/`.
4. Restart KOReader.

The folder must sit directly inside `plugins/`. If your extraction tool creates a folder inside a folder, move the inner `goodnightbook.koplugin` up so the path is `koreader/plugins/goodnightbook.koplugin/main.lua`.

If you previously used any standalone "closing messages" patch files from `koreader/patches/`, delete them first. A patch and this plugin would both try to change the same notice.

## Getting started

Goodnight Book is **off by default**. After installing:

1. Open the main menu and go to **Tools → Goodnight Book**.
2. Open **Series** and tick the series you want.
3. Turn on **Enable Goodnight Book**.
4. Close a book. You should see a message from your series.

Want a taste first? Tap **Preview Message** to see a random message from your selected series.

## Menu guide

Everything is under **Tools → Goodnight Book**:

| Item | What it does |
|---|---|
| **Enable Goodnight Book** | The on/off switch. Turning it off keeps all your choices and brings back SimpleUI's plain "Closing book…". |
| **Series** | A checklist of every series, with **Select All** and **Select None** at the top. The menu line shows how many are selected. |
| **Rotation** | How messages are chosen when more than one series is ticked. See below. |
| **Display Time** | How long the message stays on screen. See below. |
| **Preview Message** | Shows a random message from your selected series, a different one each time you tap it. It doesn't affect the rotation. |
| **Check For Update** | Looks for a newer release on GitHub. |
| **About** | Version, GitHub link, and license. |

If you enable the plugin without ticking any series, it does nothing and the normal notice keeps showing.

### Rotation modes

- **Interleaved** (default): one message from each selected series in turn. With Harry Potter, Redwall, and Discworld ticked, you get one from each, then back to Harry Potter, and so on.
- **One Series at a Time**: every message from one series in order, then the next series, and so on.
- **Shuffle**: random order across every message in your selected series, with no repeats until all of them have been shown.

Each series remembers its own place. Adding or removing a series later doesn't make you lose your spot in the others. Messages within a series always play in order, and a series starts over after its last message.

### Display Time

Choose **0, 1, 2, 3, or 5** seconds. This is how long the message stays on screen after SimpleUI would normally have dismissed it. The default is **2 seconds**. **0** keeps SimpleUI's own timing. Tapping the screen dismisses the message early.

## Removing a series

To stop seeing a series, you don't need to delete anything: open **Tools → Goodnight Book → Series** and untick it.

To remove a series from the plugin completely, **delete its `.lua` file** from `koreader/plugins/goodnightbook.koplugin/themes/` and restart KOReader. Each file is named after its series, such as `harry-potter.lua` or `lord-of-the-rings.lua`. If you're not sure which file is which, open one in a text editor: the series name is on the first line. The series disappears from the Series list, and every other series keeps working as before.

- Untick the series first, then delete the file. Otherwise, if the file ever comes back, the series would be ticked again.
- Updating the plugin replaces its whole folder, so a deleted series returns after an update. To keep it gone for good, leave it unticked.

## Updating

Connect to Wi-Fi and open **Tools → Goodnight Book → Check For Update**. If a newer release is available, you can read the release notes and install it from the same screen, then restart KOReader. Your settings are kept.

You can also update manually by replacing the `goodnightbook.koplugin` folder with the one from a new release.

## Troubleshooting

**Goodnight Book isn't in the Tools menu**
- Check that the path is `koreader/plugins/goodnightbook.koplugin/main.lua`, with no extra folder level.
- Restart KOReader after copying the folder.

**I still see "Closing book…"**
- Make sure **Enable Goodnight Book** is ticked and at least one series is selected. The Series line should not say "none selected".
- Check that SimpleUI's **Closing Book Notice** is on and its show-cover-on-close option is off.
- Make sure the SimpleUI plugin is installed and enabled, then restart KOReader.
- Delete any old closing-message patch files from `koreader/patches/`.

**The message disappears too quickly**
Raise **Display Time**. Tapping the screen dismisses the message early.

**The message blinks**
A faint e-ink refresh as the notice hands off is normal. If you see a blank frame, please open an issue.

**I want to reset everything**
Close KOReader and delete `koreader/settings/goodnightbook.lua`. The plugin goes back to off, with no series selected.

## How it works

SimpleUI shows the "Closing book…" notice through a function in its core module. Goodnight Book waits for SimpleUI to load, then wraps that function so the text is swapped for the next goodnight message. Just before SimpleUI dismisses the notice, an identical message is shown for the extra display time, so it lingers over the Home Screen without flickering. Each series lives in a small data file in the plugin's `themes/` folder, so adding or fixing messages never touches the code.

## Compatibility

The plugin hooks two internal SimpleUI functions (`Notify.sticky` and `Notify.close`). A SimpleUI update that renames them could stop Goodnight Book from working, in which case the plain "Closing book…" would come back. If that happens, please open an issue and include your SimpleUI version.

## Planned

- Custom themes: drop in your own series file

## Disclaimer

Fan-made and unofficial. This project is not affiliated with or endorsed by the authors, publishers, or rights holders of any series listed above. All series names belong to their respective owners. The messages are original text written for this project.

## Credits

Written by Walter Black, working with [Claude](https://claude.ai).

## License

[AGPL-3.0](LICENSE), the same license as KOReader.
