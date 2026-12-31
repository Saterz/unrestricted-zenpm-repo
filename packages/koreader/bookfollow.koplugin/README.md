<p align="center"><img src="assets/mascot.jpg" alt="bookfollow mascot: a bookworm in headphones turning a page" width="220"></p>

# bookfollow

Read-along for KOReader: while an audiobook plays in Audiobookshelf (on a phone, say), the
e-reader turns its own pages and marks the sentence being narrated.

```
phone (Absorb / ABS app) ──▶ Audiobookshelf ──▶ bookfollow ──websocket──▶ KOReader plugin
                                                    ▲
                                  BookBridge data (audio ↔ text alignment, read-only)
```

It depends on [BookBridge](https://github.com/cporcellijr/bookbridge): a book can only be
followed once BookBridge has linked the audiobook to its EPUB and finished aligning them.

## Install

**1. The service** (next to Audiobookshelf and BookBridge):

```sh
curl -O https://raw.githubusercontent.com/ratherDashing/bookfollow/main/docker-compose.yml
curl -o .env https://raw.githubusercontent.com/ratherDashing/bookfollow/main/.env.example
# edit .env: ABS_URL, ABS_KEY (an Audiobookshelf API key), BOOKBRIDGE_DATA, BOOKS_DIR
docker compose up -d
```

The image is `ghcr.io/ratherdashing/bookfollow` (`latest` follows `main`; releases are also
tagged `1.2.3`). It is built on the BookBridge image (the release named in the `Dockerfile`) to reuse that project's EPUB parser, and
mounts BookBridge's data and the ebook folder read-only. Port **8092** is the websocket for the
reader. It has no authentication: keep it on the LAN and do not proxy it.

**2. The plugin**, from KOReader's [Storefront](https://github.com/ultimatejimmy/storefront.koplugin)
(or AppStore) plugin: search for *bookfollow* and install. By hand: unzip
`audiofollow.koplugin.zip` from the [latest release](https://github.com/ratherDashing/bookfollow/releases/latest)
into KOReader's `plugins/` directory. Restart KOReader.

**3. Point the plugin at the service:** Tools → Follow audiobook → Server → `host:8092`.
Then, with a linked book open: **Follow the audiobook on this book**.

Other settings in the same menu: shading or underline for the current sentence, an optional
"turn pages early" lead, and "long-press a word to see its audiobook time" (off by default; the
same thing is always available as **Audiobook time here** in the dictionary popup and the
selection menu while following).

Following stops when the reader goes to sleep, and by itself after 15 minutes with nothing
playing. If you turn a page by hand while it follows, it leaves the page alone for about 20
seconds and then catches up with the audio.

Tested with Audiobookshelf 3.0, BookBridge 7.19, KOReader 2026.07 on a Kindle Paperwhite, and
the Absorb app (1.16) on an iPhone. The timing rules are Absorb's; see Limits for other players.

The book is identified by the same partial-MD5 KOSync uses, so the file on the reader must be
byte-identical to the one BookBridge aligned, and KOSync must be set to *binary* matching.

## How it keeps time

A player app does not say "playing", "paused" or the speed. What Absorb does send
Audiobookshelf, and what bookfollow makes of it (`app/reports.py`, `app/tracker.py`):

- **While playing**, a report when the position crosses a multiple of 5 seconds, every 20 s on
  Wi-Fi and every 60 s on mobile data. A line through the last few gives the speed and the
  position to a fraction of a second. The speed is remembered per book in `state/rates.json`.
- **On pause**, a report at once, wherever the audio is. A report that is off the 5 s marks, or
  sooner than the timer allows, is therefore the pause.
- **On play**, nothing, unless the pause lasted more than about two minutes; then it first looks
  up the book's progress, which only the tap (below) can see.
- **Skips and speed changes** send nothing. They show in the next timed report.

bookfollow hears the timed reports on Audiobookshelf's own live socket, using the API key, as
they land. The socket does not announce pauses, so while something is playing it also looks at
the stored progress once a second. Between pushes the reader runs its own clock and sleeps until
the next sentence starts (at most a second).

A sentence that runs over a page break turns the page part-way through, at the point where the
narration reaches the break.

`ABS_SOCKET=0` switches the live socket off. bookfollow then only looks at the stored progress
once a second and uses general rules instead of Absorb's (a report early for the timer is a
pause, and so on).

### The tap (optional)

Without the tap the reader starts moving at the first timed report after play: up to 20 s late
on Wi-Fi, 60 s on mobile data. With it, play after a pause of more than about two minutes is
seen the moment it is pressed, and pauses arrive directly instead of by looking.

Have the reverse proxy in front of Audiobookshelf mirror the player's progress requests to port
8094 (nginx), and set `TAP_TOKEN` in `.env` (the port only listens when a token is set):

```nginx
location ~ ^/api/(session/|me/progress) {
    mirror /_bookfollow_tap;
    mirror_request_body on;
    # ...the usual proxy_pass to Audiobookshelf...
}
location = /_bookfollow_tap {
    internal;
    proxy_pass http://<bookfollow host>:8094/tap;
    proxy_set_header X-Original-URI $request_uri;
    proxy_set_header X-Original-Method $request_method;
    proxy_set_header X-Tap-Token "<TAP_TOKEN from .env>";
    proxy_set_header X-Tap-Client $remote_addr;   # a first guess at Wi-Fi or mobile data
    proxy_set_header Authorization "";
    proxy_set_header Cookie "";
    proxy_connect_timeout 1s;
    proxy_read_timeout 2s;
}
```

`ABS_URL` in `.env` must be Audiobookshelf's direct address, not the proxied one, or
bookfollow's own requests come back through the tap. The tap matches on the library item only,
so on a server shared by several listeners another account playing the same book would drive
the reader.

### Limits

- After a short pause (under about two minutes) nothing says play was pressed, so the reader
  starts at the next timed report. After a longer one the same is true without the tap.
- A skip or a speed change shows at the next timed report, not before.
- A pause that lands exactly on a 5 s mark when a timed report was due looks like that report;
  the reader runs on until the next one fails to arrive (about 30 s) and steps back.
- The first minute on mobile data has one such stall while the longer interval is learned.
- The first time a book is followed the speed is not known until the second report.
- The rules are Absorb's. Other players (the official Audiobookshelf apps, the web player) are
  untested; `ABS_SOCKET=0` gives them the general rules.
- A sync tool that writes its own position into Audiobookshelf (BookBridge does, after you read
  ahead) is ignored while you listen, but the player app may pick that position up itself.

### Settings

All in `.env` next to the compose file.

| Setting | Default | |
|---|---|---|
| `ABS_URL`, `ABS_KEY` | | Audiobookshelf's direct address and an API key for the listener's account |
| `BOOKBRIDGE_DATA`, `BOOKS_DIR` | | BookBridge's data directory and its ebook folder (mounted read-only) |
| `ABS_SOCKET` | `1` | `0`: do not use the live socket |
| `TAP_TOKEN` | empty | set it to switch the tap on |
| `TAP_BIND` | `127.0.0.1` | host address the tap port is published on |
| `TAP_LOG` | `0` | `1`: keep the player's requests in `state/tap.log` |
| `REWIND_MIN`, `REWIND_MAX` | `1`, `30` | the player's auto-rewind on resume, in seconds; `0` and `0` if it is off in the app |

## Testing

```sh
python3 tests/replay.py                 # sequences a real phone sent, by each road they arrive on
python3 tests/sim_tracker.py --check    # the general rules against a simulated player
```

Both run offline in a second or two, and in CI. `tests/replay.py` is the one to extend when a
player does something new: add what it sent and what the reader should have done.

To try the plugin without a phone, run a second copy that does not talk to Audiobookshelf and
fake the playback through its admin line:

```sh
docker compose -p bookfollow-test -f docker-compose.test.yml up -d --build    # ports 8192, 8193
echo '{"op":"sim","abs_id":"<library item id>","t":3600,"rate":1.25}' | nc -w 3 127.0.0.1 8193
```

## Releasing

Set the same version in `audiofollow.koplugin/_meta.lua` and `VERSION` in `app/server.py`,
commit, tag `vX.Y.Z` to match and push the tag. The workflow publishes the image and a release
with `audiofollow.koplugin.zip`, which is what the Storefront catalog picks up (the repository
needs the `koreader-plugin` topic).

## Protocol

A websocket on port 8092, JSON text frames.

Reader → service:

```json
{"type":"hello","device":"Kindle","doc":"<partial md5>"}
{"type":"seek","text":"a dozen words from the page","frac":0.42}
```

`hello` without `doc` stops following. `seek` asks where that text is in the audiobook; despite
the name nothing is moved.

Service → reader:

```json
{"type":"book","ok":true,"title":"…","server":"1.0.0"}
{"type":"book","ok":false,"error":"This book is not linked to an audiobook."}
{"type":"pos","t":3612.5,"age":0.4,"rate":1.25,"playing":true,
 "points":[[3610.2,"/body/DocFragment[14]/body/p[214]/text().52"], …]}
{"type":"seek","ok":true,"t":3610.2,"timeout":30,"msg":"This sentence is at …"}
```

`pos`: the audio was at `t` seconds `age` seconds ago. `points` (audio time, KOReader text
position of a sentence start) covers roughly 20 s behind to 5 min ahead and is sent again as
playback nears its end. The service pings every 20 s; the plugin drops a link that has been
silent for 50 s.

## Admin line

`127.0.0.1:8093` takes one JSON object per connection:

```sh
echo '{"op":"status"}' | nc -w 3 127.0.0.1 8093
# simulated playback, no phone needed
echo '{"op":"sim","abs_id":"<item id>","t":3600,"rate":1.25}' | nc -w 3 127.0.0.1 8093
echo '{"op":"sim","abs_id":"<item id>","off":true}' | nc -w 3 127.0.0.1 8093
# to every connected reader
echo '{"op":"send","msg":{"type":"follow"}}' | nc -w 3 127.0.0.1 8093
```

`follow`, `unfollow` and `restart` (restart KOReader, to load a new plugin version) only reach a
reader that keeps a maintenance link open. That is off unless you create the file
`settings/audiofollow_dev` in KOReader's data directory (its first line may hold the server
address); such a reader also sends a `status` message every 5 s.

## Security

bookfollow has no logins. Keep it on your home network and never put it behind a public proxy.

- **8092** (readers) has no authentication. Anyone who can reach it and knows a book's KOSync
  hash can watch the listening position for that book.
- **8093** (admin) can restart KOReader on readers with the maintenance link and fake playback.
  The compose file publishes it on the host's loopback only; keep it that way, and do not run
  the container with host networking.
- **8094** (tap) accepts position reports carrying `TAP_TOKEN`. It is closed unless a token is set.
- `TAP_LOG=1` writes the player's requests (positions, device details) to `state/tap.log`.
- bookfollow only reads: it never writes to Audiobookshelf or to BookBridge's data.

## License and AI disclosure

[MIT](LICENSE).

The Docker image is built on [BookBridge](https://github.com/cporcellijr/bookbridge) (MIT,
copyright cporcellijr) and contains that project and the third-party software it bundles, each
under its own license.

This project was created with AI: the code, tests and documentation were written by an AI coding
assistant (Anthropic's Claude) working under the direction of the repository owner, who tested it
on real hardware. The mascot image was made with an AI image generator. It has not had an independent human code review. Use it at your own risk, as the
license says.

## Status

1.0. In daily use on a Kindle Paperwhite with Absorb on an iPhone over Wi-Fi. The mobile-data
interval and the no-tap set-up are covered by the replay test, built from captures of that
phone, but have had little real use yet. Thanks to KOReader, Audiobookshelf, Absorb and
BookBridge, which do all the real work.
