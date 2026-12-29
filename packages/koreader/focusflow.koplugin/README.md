# FocusFlow: speed reading for KOReader on Kindle

FocusFlow shows your book one word at a time, always on the same spot, so your eyes can stay
still. It times your own screen first, so it never promises a speed your Kindle can't show.

![One word at a time, with the bold letter always in the same place](assets/flash.gif)

*Recorded in KOReader on a computer. A real e-ink screen can show faint traces of old words.
Text: Alice's Adventures in Wonderland, public domain.*

## Install

Your Kindle needs [KOReader](https://github.com/koreader/koreader/wiki/Installation-on-Kindle-devices), which needs a jailbreak.

1. Download `focusflow.koplugin.zip` from [Releases](../../releases/latest), not from the green **Code** button.
2. Unzip it and copy the `focusflow.koplugin` folder into `koreader/plugins/` on your Kindle.
3. Restart KOReader.

## Use it

**Start:** open a book, then the Tools menu (the crossed tools) > *FocusFlow speed reading* >
*Start on this page*. Or long-press a word and choose *Speed read from here*.

**Pause:** touch the screen anywhere, or press any button. Your real page appears with your
place underlined. From there you can move your place, change the speed or style, or stop.

**Stop:** you stay on the page you were reading. Start again and you carry on from that word,
even days later or after changing the text size.

![The pause panel, and the Guide style](assets/pause_and_guide.png)

## Two styles

- **Flash** (the usual one): one word at a time. One bold letter, a little left of the middle,
  is always on the same spot, so your eyes never have to move.
- **Guide:** a line moves along your real page. Better for harder books, because you can
  glance back.

## How fast?

Most adults read about 240 words a minute. Go up a little at a time. Far above 400 you will
catch the gist, not the detail.

E-ink needs a moment to change, and that limits how fast single words can follow each other.
The first time you start, FocusFlow times your screen for a few seconds and sets the limit
from that. For higher speeds it uses the screen's quick mode, which can leave faint traces of
old words; it wipes those away at paragraph breaks. When *Faster* has nowhere left to go, it
says so. *Guide* can go faster, because it marks several words at a time.

## Which Kindles?

| | |
|---|---|
| **Tested on a real Kindle** | Paperwhite 4 / 10th generation (2018): up to **300** words a minute in Flash<br>Paperwhite 1 (2012): up to **175** words a minute in Flash |
| **Tested in a simulator only** | every other Kindle that KOReader knows: Kindle 2, DX, Keyboard, 4 and Touch; all Basic, Paperwhite, Voyage, Oasis and Scribe models; Colorsoft and Scribe Colorsoft |

The simulator checks the layout, buttons, color and page-keeping at each model's screen size.
It can't tell how fast a real screen is. **If you have another Kindle, please
[tell us your speed](../../issues/new?template=my-kindle.md):** it takes a minute.

Kobo, PocketBook and Android have not been tried.

## Which books?

EPUB, MOBI, FB2, HTML, TXT and other books with flowing text, plus PDF and DjVu files that
contain real text. Scanned PDFs are pictures of pages and can't be used.

## Privacy

FocusFlow never goes online. It saves your settings on the device and nothing else.

## For developers

| File | Job |
|---|---|
| `main.lua` | menu, settings, saved place, long-press button |
| `ff_session.lua` | one reading session, as a small state machine with a single timer |
| `ff_source.lua` | words and their exact position, for flowing books and fixed pages |
| `ff_device.lua` | model names, screen timing, speed limits |
| `focuswidget.lua` | the marker, the word sheet and the pause panel |
| `textchunker.lua` | sentences, word groups and timing (pure functions) |

The tests run inside the real KOReader with a simulated e-ink screen: see [tests](tests/README.md).

## Credits

FocusFlow 1 was forked from [FastReader](https://github.com/karpushchenko/koreader-rsvp-plugin)
by Ivan Karpushchenko, which brought this kind of reading to KOReader. Version 2 is a rewrite,
made with help from Claude, and keeps FastReader's MIT license.

On a Kobo? [Pacer](https://github.com/tymurb-pm/pacer.koplugin) is another speed-reading plugin, tested there.

## License

[MIT](LICENSE)
