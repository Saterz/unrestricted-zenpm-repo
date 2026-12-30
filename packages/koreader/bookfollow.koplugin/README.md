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
tagged `1.2.3`). It is built on the BookBridge image to reuse that project's EPUB parser, and
mounts BookBridge's data and the ebook folder read-only. Port **8092** is the websocket for the
reader. It has no authentication: keep it on the LAN and do not proxy it.

**2. The plugin**, from KOReader's [Storefront](https://github.com/ultimatejimmy/storefront.koplugin)
(or AppStore) plugin: search for *bookfollow* and install. By hand: unzip
`audiofollow.koplugin.zip` from the [latest release](https://github.com/ratherDashing/bookfollow/releases/latest)
into KOReader's `plugins/` directory. Restart KOReader.

**3. Point the plugin at the service:** Tools → Follow audiobook → Server → `host:8092`.
Then, with a linked book open: **Follow the audiobook on this book**.

Other settings in the same menu: shading or underline for the current sentence, and an optional
"turn pages early" lead.

The book is identified by the same partial-MD5 KOSync uses, so the file on the reader must be
byte-identical to the one BookBridge aligned, and KOSync must be set to *binary* matching.

## How it keeps time

Player apps tell Audiobookshelf where they are every 20-25 s while playing, in whole seconds, and
once more when paused or skipped. Nothing says "playing", "paused" or the speed outright, so
`app/tracker.py` infers them: a report on the app's timer at the expected position means still
playing (and a line through the last few reports gives speed and position to a fraction of a
second); a report off the timer means paused right now; a report somewhere unexpected is a skip;
two in a row are a speed change. The speed is remembered per book in `state/rates.json`. The
reader runs its own clock between pushes and wakes exactly when the next sentence starts.

A sentence that runs over a page break turns the page part-way through, at the point where the
narration reaches the break.

### The tap

The service listens on Audiobookshelf's own live socket (with the API key), so it hears each
report the player makes as it lands, for that account only. Nothing needs setting up for this
(`ABS_SOCKET=0` turns it off and falls back to polling once a second).

The one thing the socket cannot show is the request a player makes when play is pressed, so
without the tap the reader starts moving at the first report after play (up to 20 s). The tap is
optional and closes that gap: have the reverse proxy in front of Audiobookshelf mirror the
player's progress requests to port 8094 (nginx):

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
    proxy_set_header X-Tap-Client $remote_addr;   # tells Wi-Fi (20 s reports) from mobile data (60 s)
    proxy_set_header Authorization "";
    proxy_set_header Cookie "";
    proxy_connect_timeout 1s;
    proxy_read_timeout 2s;
}
```

The tap matches on the library item only, so
on a server shared by several listeners another account playing the same book would drive the reader.

### Limits

- The first time a book is followed the speed is unknown until the second report (about 20 s).
- A pause that happens to land where a timed report was due cannot be told from that report; the
  reader then runs on until the next report fails to arrive (up to ~30 s) and snaps back.
- If the app does not report when play is pressed, the reader starts at the first timed report.

## Testing

```sh
python3 tests/sim_tracker.py            # tracker only, virtual time: thousands of runs in seconds
python3 tests/sim_tracker.py --check    # same, failing on a regression (CI runs this)

docker compose -p bookfollow-test -f docker-compose.test.yml up -d     # second copy, ports 8192-8194
python3 tests/harness.py quick          # 75 s against a real KOReader: play, pause, resume, skip
python3 tests/harness.py all            # the long scenarios, about 20 min
```

`tests/harness.py` plays a simulated phone into the test copy's tap port and has a KOReader
(any build with the plugin, pointed at `127.0.0.1:8192`, with `settings/audiofollow_dev` present
and a linked book open) report each highlight move; it scores the share of time the highlight
was on the sentence actually being narrated. Set `BOOKFOLLOW_TEST_ITEM` to one of your linked library item ids.

## Releasing

Bump `version` in `audiofollow.koplugin/_meta.lua`, commit, tag `vX.Y.Z` to match and push the tag.
The workflow publishes the image and a release with `audiofollow.koplugin.zip`, which is what the
Storefront catalog picks up (the repository needs the `koreader-plugin` topic).

## Protocol

Reader → service: `{"type":"hello","device":"…","doc":"<partial md5>"}`, periodic
`{"type":"status",…}`.

Service → reader:

```json
{"type":"book","ok":true,"title":"…"}
{"type":"pos","t":3612.5,"age":0.4,"rate":1.25,"playing":true,
 "points":[[3610.2,"/body/DocFragment[14]/body/p[214]/text().52"], …]}
```

`points` covers roughly 20 s behind to 5 min ahead and is resent as playback approaches its end.

## Admin line (testing)

`127.0.0.1:8093` takes one JSON object per connection:

```sh
echo '{"op":"status"}' | nc -w 3 127.0.0.1 8093
# simulated playback, no phone needed
echo '{"op":"sim","abs_id":"<item id>","t":3600,"rate":1.25}' | nc -w 3 127.0.0.1 8093
echo '{"op":"sim","abs_id":"<item id>","off":true}' | nc -w 3 127.0.0.1 8093
# to every connected reader
echo '{"op":"send","msg":{"type":"follow"}}' | nc -w 3 127.0.0.1 8093
```

`follow`, `unfollow` and `restart` (restart KOReader) are only useful on a reader that keeps a
maintenance link open, which it does when the file `settings/audiofollow_dev` exists in
KOReader's data directory (its first line may hold the server address).

## Security

bookfollow has no logins. Keep it on your home network and never put it behind a public proxy.

- **8092** (readers) has no authentication. Anyone who can reach it and knows a book's KOSync
  hash can watch the listening position for that book.
- **8093** (admin) can restart KOReader on readers with the maintenance link and fake playback.
  The compose file publishes it on the host's loopback only; keep it that way, and do not run
  the container with host networking.
- **8094** (tap) accepts position reports. Set `TAP_TOKEN` whenever it is reachable from anything
  but the proxy; with an empty token it accepts reports from anyone.
- `TAP_LOG=1` writes the player's requests (positions, device details) to `state/tap.log`.
- `SEEK_WRITE=1` lets a long-press on a reader move the Audiobookshelf position (off by default:
  the long-press then only shows where the sentence is in the audiobook).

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

Checked end to end on KOReader for Linux with a simulated phone (see Testing): with the speed
known, the highlight sits on the narrated sentence about 94% of the time and sentence switches
land within 0.3 s; pause, resume and skips are picked up within a report. Used on a Kindle
Paperwhite with the Absorb app on an iPhone; a few minutes of real listening stayed on schedule. The exact reports of real player apps are still being compared against the model.
