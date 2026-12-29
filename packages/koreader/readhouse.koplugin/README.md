# Readhouse for KOReader

**Your Kindle books, read aloud.** A KOReader plugin that reads the book you have open in the
voices of your [Readhouse](https://github.com/mm0x1/readhouse) server, which speaks through
[AllTalk](https://github.com/erew123/alltalk_tts/tree/alltalkbeta). It starts from the page
you are on, plays to Bluetooth headphones, and turns the pages as it reads.

The Kindle does very little: it sends the text of the page to Readhouse and plays the sound
that comes back. Readhouse does the rest, with the same voice, settings and cache as its own
reader, so a voice you set up once sounds the same on your phone and your Kindle.

## What you need

- **A Kindle with KOReader and Bluetooth audio.** Tested on a Paperwhite 5 (11th gen,
  firmware 5.18). Kindles from 2018 on with Bluetooth should work (Paperwhite 4 and later,
  Oasis 2 and later, Kindle 10th gen and later, Scribe); older Kindles have no audio at all.
  KOReader on a Kindle needs a jailbroken device.
- **Bluetooth headphones or a speaker.** Kindles have no headphone socket, and USB-C
  headphones are not recognised.
- **[Readhouse from the current main branch](https://github.com/mm0x1/readhouse/tree/main)**
  on a computer on the same network. The original 1.0.0 release predates the Kindle endpoints.
- **ffmpeg** installed on that computer and available to the Readhouse process. Run
  `ffmpeg -version` there to check. Readhouse uses it to decode audio for the Kindle.

## Install

**With the App Store plugin:** if you use [AppStore](https://github.com/omer-faruq/appstore.koplugin),
refresh its list, search for **Readhouse**, and install it.

**By hand:** download this repository, copy the `readhouse.koplugin` folder into
`koreader/plugins/` on the Kindle (connect it by USB), and restart KOReader. When updating,
copy the entire folder so all the Lua files match.

## Set up

1. **Start Readhouse** on your computer and note its address on your network, for example
   `http://192.168.1.10:3000` (the computer's local IP address and Readhouse's port).
2. **Pair your headphones with the Kindle.** Leave KOReader, then on the Kindle home screen
   swipe down from the top and open **Bluetooth** (or **All Settings > Bluetooth Devices**).
   Choose your headphones while they are in pairing mode. Decline VoiceView if the Kindle
   offers it.
3. **Open a book in KOReader**, tap the top of the screen to show the menu, open the
   **Tools** tab (the wrench), then **Readhouse**.
4. Tap **Readhouse: not set** and enter the address from step 1. Use `http://` and the host
   and port only. Leave off paths such as `/api`.

## Listen

- **Start:** Tools > Readhouse > **Read aloud from this page**. Reading starts at the top of the
  page after a moment while the first passage is made, then carries on without gaps, turning
  pages as it goes.
- **Stop:** Tools > Readhouse > **Stop reading** (the same item). Reading also stops when you
  close the book or the Kindle goes to sleep.
- **Change the voice** and other speech settings in Readhouse itself, from your computer or
  phone. New settings apply from the next passages made; the few made ahead (about 20 seconds)
  still play in the old voice.

## Limits

- Kindle only: other e-readers play audio differently.
- Reflowable books (EPUB, FB2, MOBI, HTML, TXT and the like), not PDFs or comics.
- The plugin sends page text over plain HTTP. Use it only on a trusted private network.
  HTTPS and Readhouse passcodes are unsupported.
- If a change to the font or screen layout repaginates the book, reading stops to avoid
  jumping to the wrong page. Start again from the page you want.
- The page turns a second or two before the reading reaches it.
- The plugin saves the server address on the Kindle. It streams audio and removes the
  temporary playback queue when reading stops.

## When there is no sound

- **Are the headphones connected?** Check the Kindle's Bluetooth menu, then start again.
- **Can the Kindle reach Readhouse?** The address must be the computer's network address, not
  `localhost`, and both devices must be on the same network.
- **"Could not stream audio"** means the Kindle could not download a passage. Check Wi-Fi,
  check that ffmpeg is on the Readhouse computer, and restart Readhouse if you just installed it.
- **A passcode message** means the server requires a sign-in this plugin cannot perform.
- KOReader's log (`koreader/crash.log`) has lines starting with `Readhouse:`.

## How it works

Pages are read ahead by position, sent to Readhouse to be split into passages (the same
passage length as the phone reader), and spoken a few passages ahead of what you hear. A
sentence cut off at the end of a page is carried over, so it is spoken in one piece. Each
passage is streamed from Readhouse as raw PCM into one long-running GStreamer pipeline feeding
the Kindle's audio manager, which sends it to the headphones.

The Kindle audio path follows [audiobook.koplugin](https://github.com/stradichenko/audiobook.koplugin),
which worked out how to play sound through a Kindle's Bluetooth from KOReader.

## Development checks

From the repository root, run `luajit tests/run.lua` or `lua5.1 tests/run.lua`. These offline
checks cover page boundaries, completion, interrupted downloads, request cancellation and
server addresses. They use test doubles for the reader and player.

For a device check, start near the end of a reflowable book, listen across a page break
and through the last sentence, then start again and stop while audio is being prepared.
Check that the menu returns to **Read aloud from this page** and playback stays stopped.

## License

[MIT](LICENSE). Readhouse, AllTalk and KOReader are separate projects with their own licenses;
this plugin talks to Readhouse over HTTP and runs inside KOReader.
