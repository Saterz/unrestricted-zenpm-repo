# Papermug for KOReader

A calmer, tactile look for [KOReader](https://github.com/koreader/koreader) on e-ink: menus like sheets of paper, keys you can see are keys, real switches, and a bookshelf that quietly follows the seasons.

![Home screen, quick menu and top menu](docs/img/overview.png)

It began as a skin for the one Kobo my partner and I share. That is why there are two mugs on the shelf: one for each of us. Now it is here for anyone who likes it, with our names taken out and a short guide that asks for yours.

> **Made with AI.** The code, the drawings and most of this page were made by Claude, Anthropic's AI, in [Claude Code](https://claude.com/claude-code). The ideas, the choices and the trying-out on a real device are ours. It has automatic tests behind it, but no programmer has read the code line by line. Please look through it yourself if that matters to you, and make a backup first.

It is one add-on, `papermug.koplugin`. KOReader's own files are not changed. Switch it off or remove it, restart, and everything is as it was.

> **Status:** made for, and used on, one device: a **Kobo Clara BW** (1072 × 1448) with **KOReader v2026.07.1**. Sizes follow the screen, but other devices and versions are untested. This public copy has been tested on a computer, but not yet as a fresh installation on a device. If a drawing fails, that part is meant to fall back to KOReader's own.

## What you get

### A quick menu with real switches

Light, night mode and Wi-Fi are switches that show how things are right now. Brightness and warmth follow your finger. Everything else is one tap away, and every page has the same Back key in the same corner.

![Quick menu by day, in dark mode, and the page behind "More"](docs/img/quick-menu.png)

- Tap a switch and the menu stays open, so you can do several things in a row.
- With a Bluetooth or read-along add-on installed, the menu gets keys for them. Without one, they are not there.
- Any page behind the menu can have a gesture of its own.
- A corner you hold does the same thing everywhere, also over an open menu, whichever way you hold the reader.

### The same look in the rest of KOReader

The top menu, the bottom sheet, lists, questions and messages are all drawn the same way. What is in them, and what each line does, is still KOReader's.

![Top menu, a page of the quick menu, and the bottom sheet](docs/img/menus.png)

### A home screen worth coming back to

For [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin): flat paper spines, a ribbon on books you are reading, a tick on those you have finished, and a mug that moves along the line as you read.

![Home screen by day, and at Halloween in dark mode](docs/img/home.png)

### Seasons

The calendar decides. Snow settles on the keys in winter, leaves fall in autumn, and there is something small on the shelf for the special days. The pictures lie on top of the ordinary look, so no words are covered and nothing moves.

![The shelf in eight different seasons](docs/img/seasons.png)

Choose under **Add-ons** in the quick menu: no themes, only the festive days, or the long seasons too, each with its own switch. From a new installation, winter, autumn and the festive days are on.

Some Scandinavian days are in there too: 17 May, Fastelavn, Lucia, Sámi National Day, Waffle Day and Fårikål Day.

On a few occasions the light sliders dress up as well: candles on birthdays, lanterns at Halloween, firewood in winter.

![Light and warmth sliders with candles, lanterns and firewood](docs/img/lights.png)

### A short welcome guide

The first time KOReader starts with it, a guide asks a few questions on the device: your name and birthday (both may be left empty), a cup, the seasons, which corner opens the quick menu, and which parts you want. It takes about a minute. Nothing is saved before the last page, and everything can be changed later.

![Four pages of the welcome guide](docs/img/welcome.png)

### "Who's reading?", for a device you share

This part is an extra for [MultiUser](https://github.com/artemartemenko/KOReader_MultiUser.koplugin) by **artemartemenko**, the add-on that makes it possible for several people to share one KOReader. The profiles, their separate settings and the switching are all that add-on's work. You get it from its own page, and it works fine without Papermug.

What Papermug adds is a page that asks who is reading, eight pictures to choose from (or a photo of your own), and a switch for asking each time KOReader starts.

![The question, choosing a picture, and the same page with five readers](docs/img/readers.png)

### Small things

- **Dark mode is drawn, not just inverted.** Grey letters get stronger, pictures keep their own colours, and the screen is cleaned more often so old menus do not shine through.
- **Time left** counts pages left of the story, not notes and index, at the pace of your last pages.
- **Light sliders on the screen edges:** slide slowly or quickly, and the light follows until you lift your finger.
- **Light that saves battery:** it dims and later goes out when nobody is reading. The first touch brings it back.
- **Books from a catalogue arrive in the background.** *Download* in KOReader's own OPDS catalogue puts a book in line, and you can go on reading. A download that was cut off starts again by itself, and a half book never reaches the shelf.
- **Hide a book from your shelf.** Hold it in Bookshelf, then **Edit → Hide from my shelf**. The file is untouched, and with MultiUser the other readers still see it.
- **The plain list of files** gets the same keys, and a way back to the shelf.
- **English and Norwegian** for the words this project adds, following KOReader's language. Other languages get those words in English.

## Install

**On the device, with [Storefront](https://github.com/ultimatejimmy/storefront.koplugin):** search for *Papermug* among the plugins, and install it.

**By hand:** press **Code → Download ZIP** at the top of this page and unpack it. Copy the folder `papermug.koplugin` to `koreader/plugins/`. On a Kobo that is `.adds/koreader/plugins` (`.adds` is a hidden folder).

Then:

1. Restart KOReader. Papermug says it is in place, and asks for one more restart.
2. After that, answer the welcome guide, or choose **Not now**. It is found again under **Tools → More tools → Papermug**.

A backup of your `koreader` folder first is always a good idea.

The guide gives the corner you choose to the quick menu, both in books and in the file browser. If that corner did something else, the guide says so first, and the corner gets its old job back if you choose another one. For any other gesture: **Settings → Taps and gestures → Gesture manager**, then **General → Papermug: quick menu**.

**Letters (recommended):** the look is drawn for [Literata](https://fonts.google.com/specimen/Literata). Put `Literata-Regular.ttf`, `Literata-Bold.ttf` and `Literata-Italic.ttf` in `koreader/fonts/`. Without them Noto Serif is used.

**Yours:** name, birthdays, cup and choices are kept in KOReader's own settings on your device. Papermug sends nothing about you anywhere. The only thing it fetches is a book you have asked for, from your own catalogue. Birthdays of others can be added under **Papermug** too. With MultiUser, every reader is asked and has their own.

## Add-ons it works with, and who made them

None are needed, and **none are included**: get them from their makers, at the links below. Each part of Papermug does its work only if its add-on is there. If you like what they do, a star on their page is a nice way to say so.

| Add-on | Made by | What Papermug does with it |
| --- | --- | --- |
| [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin) | AndyHazz | The whole home screen is Bookshelf. Papermug draws its books, board and top card differently, and puts the seasons on it. Books can be hidden from it |
| [MultiUser](https://github.com/artemartemenko/KOReader_MultiUser.koplugin) | artemartemenko | the profiles are MultiUser's. Papermug draws another page for its question, with pictures |
| [Audiobook](https://github.com/stradichenko/audiobook.koplugin) | stradichenko | all sound and read-along is Audiobook's. Papermug draws its player, adds a key in the quick menu, and puts what you use most first in its menu; the rest is under More |
| [Kobo](https://github.com/OGKevin/kobo.koplugin) | OGKevin | a switch for its Bluetooth |
| [Reading Ruler](https://github.com/Syakhisk/readingruler.koplugin) | Syakhisk | a switch in the quick menu, and a small mend for a page without text |
| [KOAssistant](https://github.com/zeeyado/koassistant.koplugin) | zeeyado | its windows, choices and switches are drawn like the others |
| [Page Scrubber](https://github.com/lautaroelkin/page_scrubber.koplugin) | lautaroelkin | a line in the quick menu |
| [Reading Insights](https://github.com/peterboda236/readinginsights.koplugin) | peterboda236 | a line in the quick menu |
| [Word Wise](https://github.com/asxelot/wordwise.koplugin) | asxelot | a line in the quick menu. If you like, a word you have just met is not explained again for some pages |
| [Book Rewind](https://github.com/davydmaker/book_rewind.koplugin) | davydmaker | a line in the quick menu |
| [Glimpse](https://github.com/Fank1/glimpse) | Fank1 | a line in the quick menu |

**With MultiUser:** install it as its own page says. Papermug asks for its extra restart once for each reader, and nothing has to be copied by hand. Papermug's page with MultiUser as it comes from its maker has been tested on a computer only; on our own Kobo we use an adapted copy of MultiUser, which is not included here.

Papermug changes how these look by reaching into them, so a new version of an add-on can make a part fall back to its plain look.

## Leave something out

The easy way: **Papermug → Parts that are used**. There the menus, the home screen, the line at the bottom of a book, the light sliders, "Who's reading?" and the dimming light each have a switch. The audiobook player follows the menus.

The files themselves can be removed too. They lie in `papermug.koplugin/patches/`. Each does one thing, and its first lines say what. A new version puts them back. Three are needed by the others: `2-paper-0-yours.lua`, `2-paper-1-kit.lua` and `2-paper-6-shelf.lua`.

| File | |
| --- | --- |
| `2-paper-2-panel.lua`, `2-paper-2-quick.lua` | the quick menu, and what is in it |
| `2-paper-3-boxes.lua`, `2-paper-4-top.lua`, `2-paper-7-sheet.lua` | questions and lists, the top menu, the bottom sheet |
| `2-paper-5-foot.lua` | the line at the bottom of a book |
| `2-paper-6-shelf.lua`, `2-paper-9-books.lua`, `2-paper-9-hero.lua`, `2-paper-9-widgets.lua` | the home screen |
| `2-paper-8-player.lua` | the audiobook player |
| `2-paper-9-season.lua`, `2-paper-9-glow.lua` | the seasons, and the sliders that follow them |
| `2-paper-9-stay.lua`, `2-paper-9-switches.lua`, `2-paper-9-every.lua` | menus that stay open, switches everywhere, one kind of button |
| `2-paper-9-corners.lua`, `2-paper-9-turn.lua` | held corners that work everywhere, and a page drawn right after the screen is turned |
| `2-paper-9-hidden.lua` | hiding a book from your own shelf |
| `2-paper-9-tidy.lua`, `2-paper-9-wordwise.lua` | the audiobook menu with the everyday lines first, and Word Wise that rests a word |
| `2-paper-9-files.lua` | the plain list of files |
| `2-paper-9-fetch.lua` | books from the catalogue in the background |
| `2-paper-9-small.lua` | small mends for two add-ons |
| `2-paper-9-dimmer.lua` | the light that dims by itself |
| `2-paper-9-readers.lua` | the "Who's reading?" page and the pictures, for MultiUser |
| `2-paper-9-welcome.lua` | the welcome guide, and the page with your choices |
| `2-paper-1-words.lua` | the Norwegian words |
| `2-light-slider.lua` | the sliders on the screen edges (works on its own) |

**To switch all of it off:** the plugin manager in KOReader, then restart.

**To remove all of it:** delete `papermug.koplugin` (in Storefront or by hand), then restart. Papermug keeps one small file outside its folder, `koreader/patches/2-papermug.lua`, which starts it early enough. That file takes itself away when the add-on is gone. The first time it runs with Bookshelf, Papermug also saves its letters and sizes for the top card in Bookshelf's settings. Those stay, and can be changed back there.

## If something looks wrong

Look for lines with `paper` in `koreader/crash.log`. If KOReader stops twice while starting, the next start goes without Papermug, so you can switch it off. If that does not help, connect the device to a computer and delete `papermug.koplugin`.

## Thanks and licence

First of all, thanks to everyone behind [KOReader](https://github.com/koreader/koreader). Papermug is a coat of paint on their work.

Thanks to AndyHazz, artemartemenko, stradichenko, OGKevin, Syakhisk, zeeyado, lautaroelkin, peterboda236, asxelot, davydmaker and Fank1 for the add-ons in the table above. What they do is theirs. Papermug contains none of their code or pictures, and it is not made or endorsed by any of them. The same list is on the device, under **Papermug → Thanks to**, and each file that works on an add-on names its maker at the top.

If you made something mentioned here and want it described differently, or left out, please open an issue.

The code and drawings are under the [GNU AGPL v3](LICENSE), the same licence as KOReader. Literata is under the SIL Open Font License and is not included.

The pictures on this page were made on a computer with KOReader's own drawing code and put together for this page. The words on them come from books that are out of copyright, and the cover was drawn for this page.
