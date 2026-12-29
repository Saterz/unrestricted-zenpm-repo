# Pacer: speed reading plugin for KOReader

A proper Focus mode for your e-reader. Pacer shows your book one word at a time, always in the same spot, so your eyes stay still while the words come to you. This is known as RSVP reading. It's free, open source, and built for e-ink.

<p align="center">
  <picture><source srcset="https://raw.githubusercontent.com/tymurb-pm/pacer.koplugin/main/assets/focus-hero.gif"><img src="assets/focus-hero.png" width="720" alt="Pacer Focus mode: RSVP speed reading in KOReader, one word at a time with a fixed focal letter, 300 wpm"></picture>
</p>

## What makes Focus mode work

- **The focal point never moves.** Two fixed guide lines mark the spot, and every word is placed so its bold focal letter lands exactly between them.
- **One word at a time up to about 420 wpm.** Focus uses the fastest e-ink update. Above that speed, it groups words so the screen can keep up.
- **Crisp on e-ink.** Words are drawn in pure black and white in a clear font, and ghosting is wiped at the ends of sentences.
- **Natural rhythm.** Long words get more time, and every sentence is followed by a half-second pause to take it in.
- **You see how far you are.** A thin line at the bottom fills up as the chapter goes by, without extra flashing.
- **Easy to stop and restart.** Tap to pause and see your place on the real page. Before you start, tap any word to begin there. Resuming goes back to the start of the sentence and builds up speed over 10 words.
- **Your own books, in the reader you already use.** EPUB and PDF. No account, no internet connection.

## Two more modes

Switch modes while paused, without losing your place.

| Focus | Flow | Spotlight |
| :---: | :---: | :---: |
| <picture><source srcset="https://raw.githubusercontent.com/tymurb-pm/pacer.koplugin/main/assets/focus.gif"><img src="assets/focus.png" alt="Focus mode: one word at a time in KOReader with a bold focal letter"></picture> | <picture><source srcset="https://raw.githubusercontent.com/tymurb-pm/pacer.koplugin/main/assets/flow.gif"><img src="assets/flow.png" alt="Flow mode: a highlight moves over the book page in KOReader at 300 wpm"></picture> | <picture><source srcset="https://raw.githubusercontent.com/tymurb-pm/pacer.koplugin/main/assets/spotlight.gif"><img src="assets/spotlight.png" alt="Spotlight mode: only the current words are visible on the page"></picture> |
| One word at a time, always in the same spot | A highlight moves over the normal page | Only the current words show, in their place on the page |

<sub>All at 300 wpm, recorded in KOReader on a computer at Kobo Libra 2 resolution. A real e-ink screen shows some ghosting. Text: <i>Moby-Dick</i>, public domain.</sub>

**Tested only on a Kobo Libra 2, with English books**, on KOReader v2026.07.1. Other devices, languages and KOReader versions may work but have not been tried. [Tell me how it runs on yours](../../issues).

## Install

**On the device, with [Storefront](https://github.com/ultimatejimmy/storefront.koplugin):** find **Pacer** and tap **Install**. Updates appear there too.

**By hand:**

1. Download `pacer.koplugin.zip` from [Releases](../../releases/latest), not from the green **Code** button.
2. Unzip it and copy the `pacer.koplugin` folder into KOReader's `plugins` folder:

   | Device | Folder |
   | --- | --- |
   | Kobo | `.adds/koreader/plugins/` (`.adds` is hidden) |
   | Kindle (untested) | `koreader/plugins/` |
   | PocketBook (untested) | `applications/koreader/plugins/` |
   | Android (untested) | `koreader/plugins/` |

3. Restart KOReader.

## Use

Open a book, then choose **Tools > Pacer (speed reading) > Start reading**. Tap a word to choose where to start, then **Read**. You can also select a word and choose **Speed read from here** to start at once, or assign the action **Pacer: speed read** to a gesture.

<img src="assets/controls.png" width="320" align="right" alt="Pacer speed reading controls in KOReader: sentence back and forward, words per minute, mode and words per step">

| While reading | |
| --- | --- |
| Tap | Pause and show the controls |
| Swipe up / down | 25 wpm faster / slower |
| Swipe left / right | Next / previous sentence |
| Page buttons | Forward: pause or resume. Back: previous sentence |

While paused, tap a word to continue from exactly there. Otherwise reading resumes from the start of the sentence.

Speed, mode, font, words per step and screen quality (sharper, balanced or faster) are all in the Pacer menu. While paused, the device goes to sleep as usual; while reading, it stays awake.

**Using ZenOS?** It hides other plugins by default. Open a book, then add a Launcher button: **Action > Reader > Pacer: speed read**.

<br clear="right">

## Narration from your phone

With the free plugin [Tandem](https://github.com/tymurb-pm/tandem.koplugin), your phone reads the book aloud and Pacer shows each word as it is spoken. It uses the phone's own text-to-speech voices, so the e-reader needs no speaker or headphones, and there is no app to install on the phone.

Install Tandem next to Pacer, scan its QR code with the phone and tap **Pacer with voice**. Tandem is an early release and has not been confirmed on a real e-reader and phone yet.

## Narration on the e-reader (beta)

A separate beta reads the book aloud and shows each word in the Focus spot as it is spoken. It needs the free plugin [Audiobook Read-Along](https://github.com/stradichenko/audiobook.koplugin) and, on devices without a speaker, Bluetooth headphones. Get it from the [narration beta release](../../releases/tag/v1.3.0-beta1).

## Limits

- **Faint words in Focus?** Choose **Screen: sharper** in the Pacer menu. The screen gets more time per word, and words are grouped at a lower speed. **Screen: faster** does the opposite.
- **Real pace is lower than the set speed** while **Pause at punctuation and long words** is on. The controls show your real pace.
- **Faster is not always better.** Comprehension tends to drop as speed goes up. Start around 250 wpm and adjust.
- **PDFs** need a text layer, and Reflow must be off. On pages stored sideways, only Focus works.
- **Chinese and Japanese** are not supported: text without spaces is cut into long pieces.
- **Abbreviations** are recognised in English and Ukrainian, but only the English ones have been tried in real reading.

## Credits

Pacer's code is its own, but the ideas have a history. Thank you to:

- [SwiftRead](https://swiftread.com), whose Focus, Flow and Spotlight modes inspired the three modes here. Pacer is not affiliated with SwiftRead.
- [FastReader](https://github.com/karpushchenko/fastreader.koplugin) by Ivan Karpushchenko, which brought RSVP reading to KOReader first, and [its e-ink fork](https://github.com/PanBartosz/koreader-rsvp-plugin) by PanBartosz. Both are worth a look.
- [Spreeder for KOReader](https://github.com/kwyta/Spreeder-Koreader) by kwyta, another take on speed reading modes for e-ink.
- The [KOReader](https://github.com/koreader/koreader) team, whose reader, plugin system and e-ink work make this possible.
- [Audiobook Read-Along](https://github.com/stradichenko/audiobook.koplugin) by stradichenko, the plugin that provides the voice, Bluetooth audio and page turning for listening. It is a separate project with its own licence and updates; Pacer only links to it.
- Fonts: [Fira Sans](https://github.com/mozilla/Fira), © The Mozilla Foundation and Telefonica S.A., and [Andika](https://software.sil.org/andika/), © SIL International.

## Contributing

Bug reports, device reports and pull requests are welcome. The timing tests run with `luajit tests/pacing_test.lua` from the plugin folder.

If Pacer helps you read, a star helps other KOReader users find it.

## Licence

[AGPL-3.0](LICENSE). The bundled Fira Sans and Andika fonts are under the SIL Open Font License; see [fonts](fonts).
