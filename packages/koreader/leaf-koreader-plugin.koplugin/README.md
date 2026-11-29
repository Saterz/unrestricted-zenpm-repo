# Leaf for KOReader

Read in KOReader (on a Kindle, Kobo, PocketBook or any other device it runs on) and keep the record in Leaf without typing anything. How long you read, how many pages and where you stopped arrive on their own.

[Leaf](https://apps.apple.com/app/id6787546358) is a reading tracker app for iPhone and iPad, coming soon to Android. It keeps your library, times your reading, shows your stats and helps you reach your reading goals. This plugin connects KOReader to it, the same way [Leaf for CrossPoint](https://github.com/color-hub/leaf.crosspoint-plugin) connects a CrossPoint reader.

## What you get

Each time you close a book or the reader goes to sleep:

- the session lands in the book's reading log, with its time and pages;
- the book's bookmark moves to where you stopped;
- your reading time, speed, pages and streaks in Leaf's stats follow.

A book you already linked from a CrossPoint reader gets the sessions from KOReader too, with no second link, as long as both readers hold the very same file.

## Install

1. Download `leaf.koplugin.zip` from the [latest release](https://github.com/color-hub/leaf.koreader-plugin/releases/latest) and unzip it.
2. Copy the `leaf.koplugin` folder into KOReader's `plugins` folder. On a Kindle that is `/mnt/us/koreader/plugins/`. **The folder must be named exactly `leaf.koplugin`.**
3. Restart KOReader: Exit, then Restart KOReader.
4. Check: Tools shows a Leaf item.

To update, replace the folder with the one from the new release and restart KOReader. The connection to your account survives an update.

## Connect to your account

1. In Leaf: Settings, then E-reader, then Connect a reader. Leaf shows an 8-character code, valid for 10 minutes.
2. In KOReader: Tools, then Leaf, then Connect to Leaf. Type the code and press Connect to Leaf.
3. KOReader says it is connected, and the reader appears under Settings, then E-reader in Leaf.

If Wi-Fi is off, KOReader offers to turn it on for the connection.

## The first book

Read a few pages, then close the book or put the reader to sleep. When Wi-Fi is on, Leaf's home screen shows a card for the reader: pick which book it is. If the book has no page count, Leaf asks for it, because the reader keeps its position in percent and Leaf counts in pages. From then on every session of that file, including the ones already waiting, applies on its own.

## How a session is counted

The plugin counts a session exactly the way the CrossPoint firmware does, so the stats of both readers mean the same thing:

- only an ordinary page turn forward counts: the time on the page you leave, at least 2 seconds and at most 30 minutes;
- turning back, the table of contents, links, footnotes, search and bookmarks only restart the page timer;
- after you follow a link or a footnote further into the book, the time you spend there counts, but the bookmark stays where you left from. It moves on only once you read ten pages in a row there;
- the time on the last page before you close the book or the reader sleeps does not count;
- a session under 10 seconds is not sent;
- the bookmark reaches 100% when you turn forward from the last page;
- a page shown while the clock is wrong (before 2025, after a reset) does not count.

## When sessions are sent

The plugin never turns Wi-Fi on by itself. Finished sessions wait in a queue on the reader and go out:

- when KOReader connects to Wi-Fi;
- 20 seconds after the reader wakes up, if Wi-Fi is up;
- 5 seconds after you open a book, if Wi-Fi is up;
- when you press Tools, then Leaf, then Send now.

Nothing is sent while the reader is going to sleep. Five sessions go at a time, so a long queue does not freeze the reader. The queue holds up to 1000 sessions; past that the oldest one goes.

## What leaves the reader

The plugin sends the book's path on the device, a hash of the file, its title and authors, when and how long you read, and your position in the book. Connecting also sends KOReader's device ID and the device model. Nothing comes from the server to the reader, so the plugin never changes your position. [Privacy policy](https://colorhub.online/leaf/privacy).

## Limits

- **KOReader up to v2026.07 does not verify HTTPS certificates.** The sessions and the token travel without that check, as with the CrossPoint plugin. The token only lets its holder write sessions into your account. Once KOReader verifies certificates, the plugin gets that with no change.
- **The same file means the same bytes.** Calibre may rewrite a book's metadata when it sends it to a device. Then the file on the Kindle differs from the one on your other reader, and Leaf asks to link it once more.
- **A crash loses the current session.** If KOReader stops or the battery dies in the middle of reading, the session in progress is lost. Finished sessions are written to the card at once.

## Disconnect and uninstall

- Tools, then Leaf, then Disconnect erases the token and the unsent sessions from the reader. Disconnect in Leaf revokes the token on the server; the plugin then says so and keeps its queue until you connect again.
- To uninstall, delete the `leaf.koplugin` folder and the file `koreader/settings/leaf.lua`, which holds the token and the queue.
- If KOReader misbehaves after an install, delete the folder and restart KOReader.

## What is in this repository

- `leaf.koplugin/`: the plugin exactly as it is installed:
  - `main.lua`: the plugin in KOReader: its events, the menu, the network and the queue on disk;
  - `leaf_session.lua`: how a session is counted;
  - `leaf_outbox.lua`: the queue and what each answer of the server does to it;
  - `leaf_body.lua`: the request bodies;
  - `leaf_l10n.lua`: the plugin's strings in English and Russian;
  - `_meta.lua`: its name, description and version.
- `spec/`: tests that run the plugin on LuaJIT, against fake KOReader modules for `main.lua`.

## Development

```bash
luarocks --lua-version=5.1 install busted   # once, on LuaJIT
busted
```

### Releasing

1. Bump `version` in `leaf.koplugin/_meta.lua`, add the new session body to `spec/released_bodies.lua` if it changed, and commit.
2. Tag the commit `v<version>` and push the tag.

The `release` workflow runs the tests, checks that the tag matches `_meta.lua`, attaches `leaf.koplugin.zip` and publishes the release.

## License

The plugin's code in this repository is under the [MIT License](LICENSE): copy it, change it and use it however you like.

The license covers this repository's code and nothing else. The Leaf app, its server and its source code are proprietary and are not part of this repository. The Leaf name and logo are not licensed for reuse, and a copy of this plugin gets no right to use Leaf's server.
