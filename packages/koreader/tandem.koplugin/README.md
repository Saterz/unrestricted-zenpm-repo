# Tandem: phone companion and second screen for KOReader

Use your phone for what is awkward on an e-reader: typing, speaking, colour, and sending books. Scan one QR code and your phone's browser becomes a remote control, keyboard and voice for KOReader. No app, no account, no cloud. Free and open source.

<p align="center">
  <picture><source srcset="https://raw.githubusercontent.com/tymurb-pm/tandem.koplugin/main/assets/voice.gif"><img src="assets/voice.png" width="720" alt="Tandem: a phone reads the book aloud while KOReader shows each word in Pacer's Focus mode"></picture>
</p>

<sub>The phone speaks and Pacer shows each word as it is said. Recorded in KOReader on a computer, with a computer voice. Text: <i>Moby-Dick</i>, public domain.</sub>

## What your phone can do

- **Read aloud, in step with the page.** The phone's own text-to-speech voice reads, and the e-reader turns its pages. With [Pacer](https://github.com/tymurb-pm/pacer.koplugin), each word appears as it is spoken.
- **Type and dictate.** Use the phone's keyboard or voice input in any KOReader text box, or search the book and dictionary.
- **Turn pages and jump to chapters** from across the room, and change the front light.
- **See pictures in colour.** Check a map or family tree on the phone while the e-reader stays on your page.
- **Highlight and add notes.** Select text on the phone and it is marked in the book.
- **Use your highlights.** Search every book, copy, share, save as Markdown, or turn a quote into a picture.
- **Look back.** "Who was that again?" Find earlier mentions of a name, with nothing past your current page, so no spoilers.
- **Send books both ways, without a cable.** Also turn a web article or pasted text into a book.

| Highlight | Notes and quotes | Send |
| :---: | :---: | :---: |
| <img src="assets/highlight.png" width="240" alt="Selecting book text on the phone to highlight, translate or look back"> | <img src="assets/highlights.png" width="240" alt="KOReader highlights on the phone with copy, share, picture and note buttons"> | <img src="assets/send.png" width="240" alt="Sending books, files, web articles and text from phone to KOReader over Wi-Fi"> |

> **Early release.** Tandem passes automated tests in the real KOReader program on a computer, but it has **not been confirmed on a real e-reader and phone yet**. It is made for the Kobo Libra 2. [Tell me how it runs on yours](../../issues).

## Install

Needs KOReader 2026.07 or newer.

**On the device, with [Storefront](https://github.com/ultimatejimmy/storefront.koplugin):** find **Tandem** and tap **Install**. New plugins can take a while to appear there.

**By hand:**

1. Download `tandem.koplugin.zip` from [Releases](../../releases/latest), not from the green **Code** button.
2. Unzip it and copy the `tandem.koplugin` folder into KOReader's `plugins` folder:

   | Device | Folder |
   | --- | --- |
   | Kobo | `.adds/koreader/plugins/` (`.adds` is hidden) |
   | Kindle (untested) | `koreader/plugins/` |
   | PocketBook (untested) | `applications/koreader/plugins/` |
   | Android (untested) | `koreader/plugins/` |

3. Restart KOReader.

## Connect

1. Put the phone and e-reader on the same Wi-Fi.
2. Open **Tools > Tandem** and scan the code with the phone's camera.
3. Bookmark the page. It works again whenever Tandem is on, as long as the e-reader keeps its address.

You can also assign **Tandem: connect phone** to a gesture. Press and hold the menu item to turn Tandem off.

**Using Zen OS?** It hides other plugins' menus, so Tandem adds a **Tandem** button to its Launcher once.

## Pacer with voice

1. Install [Pacer](https://github.com/tymurb-pm/pacer.koplugin) next to Tandem.
2. Open a book, connect the phone and tap **Pacer with voice**.

After that one tap, the voice joins in by itself whenever you start Pacer, until you tap **Voice off** or close the page. Pausing, jumping and changing the speed work from both devices.

- **Better voices.** Choose one under **Voice**. The best are usually a free download in the phone's own settings: on iPhone **Accessibility > Spoken Content > Voices**, on Android **Text-to-speech output**. Some phones do not offer every voice to web pages.
- **Words early or late?** Tap **too early** or **too late**. The setting is kept.
- Keep the phone's page open and its screen on. If the phone goes quiet, Pacer reads on without it.

## Good to know

- **Sent files** go to a `From phone` folder in your home folder. Nothing is overwritten.
- **EPUB is the right format.** KOReader opens it directly, so there is no need for KEPUB.
- **Battery.** Tandem turns off when the e-reader sleeps, or 10 minutes after the phone goes away.
- **PDFs** can be read aloud and searched, but not highlighted from the phone.
- **Highlights sync while connected.** To keep a copy, use **Save to phone**.
- **Look back** drops the last vowel of longer Ukrainian and Russian names, so other endings are found too.
- **Some websites** block e-readers or need a login. Paste the text instead.

## Privacy and security

- Everything stays between your two devices, with these exceptions: **Translate** (Google) and **Ask Claude** send the text you selected, and Claude also gets the lines around it and the book's title. An article link is fetched from its website. Voices marked **online** send the text to their maker, and are never chosen for you.
- The QR code holds a random key, and nothing works without it. **Forget all phones** makes a new one.
- The connection is not encrypted. Use it at home or on your phone's hotspot, not on public Wi-Fi.

## Credits

Tandem's code is its own, built on the web server, QR code, article, export and annotation parts of [KOReader](https://github.com/koreader/koreader). Ideas came from [FileSync](https://github.com/abrahamnm/filesync.koplugin), [KOReader Remote](https://github.com/helitra/koreader-remote), [RemoteNote](https://github.com/j-v/remotenote.koplugin), [Book Drop](https://github.com/davydmaker/book_drop.koplugin), [Glimpse](https://github.com/Fank1/glimpse) and [Dynamic X-Ray](https://github.com/smartscripts-nl/dynamic-xray). All are worth a look.

## Contributing

Bug reports, device reports and pull requests are welcome. On Linux, with a desktop KOReader:

```
tests/start.sh /path/to/koreader
python3 tests/live.py
python3 tests/voice.py    # also needs Pacer in KOReader's plugins folder
```

If Tandem helps you read, a star helps other KOReader users find it.

## Licence

[AGPL-3.0](LICENSE)
