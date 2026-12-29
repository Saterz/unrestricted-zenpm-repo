<p align="center">
<img src="docs/images/banner.png" alt="KandleOS: a short candle burning in a black disc of light, and the name beside it">
</p>

KandleOS is the reading system for the AI era: opinionated, made for jailbroken Kindles, with AI inside the book. Select a passage and ask what it means. Send books from your phone by pointing its camera at the Kindle. Everything else stays out of the way of the page.

Open it from Amazon's library when you want it (app mode), or let the Kindle start with it (full mode). Amazon's system stays on the Kindle, untouched, as the way back.

## Ask the page

<p>
<img src="docs/images/ai-key.png" width="32%" alt="Adding the key: a code for the phone's camera, or an address and four digits">
<img src="docs/images/explain.png" width="32%" alt="Explain: what a selected passage means, on the page itself">
<img src="docs/images/ask.png" width="32%" alt="Ask: a question about the book, answered from the pages already read">
</p>

- **Explain** says what a word or a passage means, in this book and at this point of it.
- **Ask** takes any question. It looks through the pages you have already read and, if you allow it, the web, and shows the pages and sources it used. Ask more goes on from the answer.
- **Translate** puts the passage into your language, or a language you choose.
- **No spoilers from the book**: nothing past the page you are on is sent, and the service is told not to say what comes later.
- **An answer can be kept** as a note on the passage.
- **Your own key**: it works with your Claude API key. Point the phone's camera at the code, paste the key once, and it is stored encrypted on the Kindle.
- **One switch** turns all of it off, and then nothing of it is shown.

## Send books from your phone

<p>
<img src="docs/images/phone.png" width="49%" alt="The page on the phone: choose books, and see them arrive">
<img src="docs/images/add-books.png" width="49%" alt="The Kindle, receiving them">
</p>

Tap **+** in the Library and point the phone's camera at the code. A page opens; choose the books, and they are in the Library. No cable, no account, no app, no conversion. It works from a computer's browser too, where you can drop the files on the page. Lockscreen photos and the AI key come the same way.

## The rest of it

<p>
<img src="docs/images/home.png" width="32%" alt="Home: the book being read, and the next ones">
<img src="docs/images/library.png" width="32%" alt="Library: covers in their own shapes">
<img src="docs/images/lockscreen.png" width="32%" alt="Lockscreen: a candle that burns down as you read">
</p>

- **Home and Library**: covers in their own shapes, search, filter, order.
- **Reading**: EPUB, PDF, MOBI, FB2, CBZ and more, through KOReader's engine. Contents, search, bookmarks, type settings per book, highlights and notes.
- **Lockscreen**: a candle that burns down as you read, the cover, a quote from your highlights, a photo, or plain.
- **Updates over Wi-Fi** from this repository's releases, signed, with a way back to the release before. What each version changed can be read on the Kindle.
- English interface; English and Mongolian keyboards.

<sub>The books are samples: their covers are drawn and their pages written for KandleOS, and the answers are examples. None of it is the text of the real books.</sub>

## Coming soon

None of this is in the current version, and there are no dates yet.

- **Books from anywhere**: send books and other documents over a private connection (VPN), not only from the Wi-Fi the Kindle is on.
- **One place for notes and highlights**: from every book, to read, organize and sync.
- **Matter, Readwise and other services**: saved articles come to the Kindle, highlights go where you keep them.
- **Reading statistics**: how long, how fast and how much you read.
- **More like this**: what to read next, suggested by the AI from your reading history.
- **A newspaper on demand**: name the topics, and the AI puts together an issue to read like any other book.

The AI in these will keep to the rules it has now: only when you ask, with your own key, and the Kindle says what is sent.

## Before you install it

Version 1.0.0. In daily use on one Paperwhite 11 (firmware 5.19.2); nothing else has been tried.

> **At your own risk.** KandleOS writes one start-up file to the Kindle's system partition. It falls back to Amazon's system by itself when a start fails, but no fallback covers everything: read [what can go wrong](docs/SYSTEM-LAYER.md#failures) first. Not affiliated with or endorsed by Amazon or KOReader.

Books with Amazon's DRM do not open. Not built yet: file transfer over USB inside KandleOS, a passcode, setting the clock, a low-battery warning. The whole list is in [CONCEPT.md](docs/CONCEPT.md).

## How it is built

KandleOS is a plugin for [KOReader](https://github.com/koreader/koreader) (`kandleos.koplugin`, Lua) that replaces everything you see, and a set of start-up scripts (`system/`) that start it in place of Amazon's interface or beside it, watch over it and hand back. Amazon's kernel and drivers stay underneath. KOReader is not changed and not in this repository: a pinned build is downloaded and checked.

| Folder | What is in it |
|---|---|
| `kandleos.koplugin/` | the app: screens, reader, lockscreen, AI, receiver, updater |
| `system/` | boot hook, supervisor, install and uninstall |
| `dev/` | emulator, scenarios, tests, packaging |
| `design/` | [the design system](design/SYSTEM.md), a drawing of every main screen, and the scripts that make them |
| `docs/` | [concept](docs/CONCEPT.md), [system layer](docs/SYSTEM-LAYER.md), [developing](docs/DEVELOPING.md) |

## Installing

You need a Paperwhite 11 or 12 that is already jailbroken, runs firmware 5.16.3 or later and has Amazon's updates blocked, and no passcode set. KandleOS does not jailbreak anything.

1. Download `kandleos-<version>.zip` from the [releases](https://github.com/khasbilegt/KandleOS/releases), unpack it on the Kindle's storage and follow its `README.txt`.
2. Tap "KandleOS" in Amazon's library. That is app mode: nothing on the system partition is changed, and closing KandleOS leads back to the library.
3. For full mode, go on with the steps in `README.txt`: test the USB connection during start-up, start with it once, and only then at every start. Settings > Start-up switches between the two later.

New versions come over Wi-Fi: Settings > Software update. The Kindle looks at GitHub once a day while Wi-Fi is on, and only when you ask if you turn that off. It installs nothing by itself.

### Building your own

A Kindle takes updates only from the key it was installed with. With your own package, only you can update your Kindle. It needs Python 3, `openssl` and, to keep the key, the 1Password command line tool or a key file named in `KANDLEOS_KEY`.

1. `python3 dev/release.py keygen` makes your own signing key and puts its public half into the app. Do this first: the public key in this repository belongs to someone else. Keep a copy of the private key. Your Kindle looks for releases at the address in `kandleos.koplugin/kandle/releases.lua`: change it to your own repository, or turn off the daily look.
2. `python3 dev/package.py` names the KOReader build it needs. Put that file in `.dev/kindle/` and run it again.
3. `.dev/dist/kandleos-<version>.zip` is what the releases have.

To update later: Settings > Software update > Send from a computer on the Kindle, then `dev/release.py pack` and `push` ([how](docs/DEVELOPING.md#sending-an-update)).

### Getting back to Amazon's system

- In app mode: Settings > Close or turn off > Close KandleOS.
- In full mode: Settings > Restart or turn off > Restart into Amazon's system.
- Tap the screen in the first seconds of a start, when it offers Amazon's system.
- Put an empty file named `SAFE` in the `kandleos` folder to stay there.
- Stuck: hold the power button for 40 seconds, then tap when it starts.
- `sh /mnt/us/kandleos/uninstall.sh`, in a root shell (over SSH, for example), removes KandleOS. Your books stay.

## Privacy

Without the AI, the only thing KandleOS sends is a look at this repository's list of releases, once a day while Wi-Fi is on, or only when you ask. GitHub sees your network address and the name KandleOS, nothing about the Kindle or your books.

With the AI, the selected text, a few sentences around it, the book's title and author, your question, and passages found in pages you have already read go to Anthropic with your own key; with web search on, the service also searches the web. The key stays on the Kindle, encrypted, and what opens it is not on the USB drive: a copy of the drive is of no use. This does not protect against someone who has root access to the Kindle, or who changes KandleOS's own files on it.

The phone page is plain HTTP on your own network, open only while its screen is: use a network you trust.

## Developing

Everything runs in an emulator in Docker, with screenshots:

    docker pull --platform linux/arm64 debian:bookworm-slim
    python3 dev/run.py fetch
    python3 dev/run.py fixtures
    python3 dev/run.py test
    python3 dev/run.py shoot dev/scenarios/home.lua

More in [DEVELOPING.md](docs/DEVELOPING.md).

## Licence

[AGPL-3.0](LICENSE), as KOReader. The fonts, Piazzolla and Commissioner, are under the SIL Open Font License (`kandleos.koplugin/fonts`).
