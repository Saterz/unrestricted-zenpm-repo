# Paperboy (`paperboy.koplugin`)

A read-only reader for e-ink devices running KOReader: **Reddit first**, plus
**Hacker News** and **RSS/Atom**. Paginated lists and threads (no scrolling),
collapsible comment trees, no images, and offline saving to EPUB or HTML.

Personal use. Reddit works without an account (application-only OAuth); log in
with your phone's help to vote and get your own front page.

## Install

1. Copy the `paperboy.koplugin` folder (only that folder) to the device:
   - **Kobo** (Clara BW etc.): connect over USB, put it in
     `.adds/koreader/plugins/` on the device drive (the `.adds` folder is hidden on
     some computers; turn on "show hidden files").
   - **Kindle** (jailbroken): `koreader/plugins/` on the Kindle drive.
2. Eject, restart KOReader.
3. Open the top menu → **Tools** (wrench) → **Paperboy** (it is on the
   second page of Tools if you have many plugins).

Updating: replace the folder, keeping your `sources/reddit_local.lua`. Settings live
in `koreader/settings/paperboy.lua` and survive updates.

### Reddit client ID and redirect URI

Reddit needs a client ID, and new API apps now need Reddit's approval under its
[Responsible Builder Policy](https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy).
Once you have an **installed app** (no secret) at <https://www.reddit.com/prefs/apps>:

1. Copy `paperboy.koplugin/sources/reddit_local.example.lua` to `reddit_local.lua`
   in the same folder and put the client ID in it. That file holds your own values,
   is ignored by git, and is kept when you update the plugin.
2. Give the app the redirect URI `http://localhost:65010/reddit_callback` (the
   plugin's default). If your app has a different one, set `redirect_uri` in
   `reddit_local.lua` (or Settings → Reddit account → Redirect URI). Nothing has to
   answer at that address. Prefer an `http://` redirect: phone browsers show it on
   their error page, ready to copy. A custom scheme (`myapp://…`) is either handed
   to another app or rejected (iOS Safari: "the address is invalid"), which leaves
   nothing to copy.
3. Put your Reddit username in `username` there too. Reddit's API rules ask that the
   User-Agent name the developer; it reads
   `koreader:paperboy:<version> (by /u/<name>)`.

If the Kobo keeps a fixed address on your network (a DHCP reservation), a redirect
URI of `http://<kobo-ip>:8765/callback` finishes the login by itself, with nothing
to copy.

### Logging in (for voting)

Tools → Paperboy → **Log in to Reddit…** (or tap ⇧/⇩ while logged out).
The e-reader has no browser, so the phone does the Reddit part:

1. The Kobo shows a QR code for a small page it serves on your Wi-Fi
   (`http://<kobo-ip>:8765/`). Scan it with your phone, on the **same Wi-Fi**.
2. On that page tap **Log in with Reddit**. A new tab opens Reddit; sign in and
   tap **Allow**.
3. That tab then lands on the redirect URI and shows an error page. This is
   expected. Copy its whole address (it contains `code=…`), switch back to the first
   tab, paste it, and tap **Finish login**.
4. The Kobo exchanges the code for a permanent login and says "Logged in as u/…".
   The page closes itself after the login, or after 15 minutes.

Your password only ever goes to reddit.com on the phone; the Kobo receives a
one-time code and keeps a refresh token in `koreader/settings/paperboy.lua`.
If the phone can't reach the Kobo (guest networks, "client isolation"), use
**Type a code instead…**: it shows a QR for Reddit's login directly, and you type
the part after `code=` on the Kobo.

Once logged in: ⇧/⇩ vote (again to undo), your votes show as filled pills and
arrows, and "Reddit front page" is your own. **Log out** (Settings → Reddit
account) revokes the login at Reddit. Revoking it at reddit.com/prefs/apps also
works; the plugin notices and goes back to reading anonymously.

## Using it

**Menu** (Tools → Paperboy):

- **Home (all favorites)**: the first few posts of every favorite, from every
  source, interleaved one feed at a time, each card labelled with its source.
- **Reddit front page**, your favorite subreddits, **Go to subreddit…** (also
  takes `u/name` for a user's posts, `books+kobo` for combined feeds), **More
  Reddit** (r/popular, r/all).
- **Hacker News**: Top, New, Best, Ask, Show, Jobs (★ = favorite).
- **RSS**: your feeds, **Add feed…** (a feed URL, or just a site address: the
  plugin finds the feed from the page or tries `/feed`, `/rss`, `/feed.xml`…).
- **Saved for offline reading**: opens the folder in the file browser.
- **Settings**.

Hold a menu entry to add or remove it from favorites.

**Lists** look like the Reddit app: community/author line, bold title, flair and
NSFW/spoiler chips, a text preview or link card, and the `⇧ score ⇩ · comments ·
Share` bar (tap ⇧/⇩ to vote when logged in). The first page starts with a sort pill (Hot ▾, Top · This week ▾…)
and **Join/Joined** (adds the subreddit to favorites). The ☰ menu has Sort,
Refresh, Compact view, and Go to subreddit.

**Threads**: the post, then **Sort by** and the comments with avatars, OP/MOD
badges, user flair and a thread line per nesting level.

| Gesture | What it does |
|---|---|
| Swipe left / right (or ‹ ›, or page keys) | Next / previous page |
| Swipe down, two-finger swipe, or ✕ | Close |
| Diagonal swipe | Full e-ink refresh |
| Tap a post | Open it |
| Tap a comment | Collapse / expand it (`+N` shows what is hidden) |
| Tap *N more replies* / *Continue this thread* | Fetch that branch |
| Tap ⋯ or hold a comment | Full text (spoilers revealed), links, parent, collapse thread |
| Tap Share, a link card, or a link in the links list | URL plus a **QR code** to open it on your phone |
| Hold a post | Open, save offline, go to r/sub, posts by u/author, mark read |

Long posts and comments continue across pages ("… · continued"). Opened posts
show greyed in lists. Every sixth page turn does a flashing refresh.

**Offline**: ☰ → *Save for offline reading* in a thread, or hold a post in a list.
Saves to `<home folder>/Saved threads/` as EPUB (default) or HTML, with the
whole comment tree and top-level comments in the table of contents. Before
saving, up to 10 "load more" stubs are fetched (setting). KOReader then offers to
open the file.

**Gestures / profiles**: three actions can be bound under KOReader's gesture
manager: *Paperboy: home*, *…: favorites* (quick picker), *…: go to subreddit*.

### Settings

Reddit account (log in, log out, redirect URI) · favorites per source (add,
remove, reorder; HN sections as checkboxes) · default
sort for Reddit posts (with time range) and comments (Reddit, HN) · text size ·
comments per thread (Reddit `limit`, default 200) · comment depth (default 8) ·
posts per favorite on Home · offline format (EPUB/HTML) and folder · how many
hidden replies to fetch before saving · RSS: fetch the full article or show the
feed's text · forget read posts · About (token, rate limit, versions).

## What each source does

- **Reddit** (`sources/reddit.lua`): anonymous reading uses the installed-client
  grant at `/api/v1/access_token` with a 25-character device ID generated once and
  kept. A login uses the authorization-code grant (`duration=permanent`, scopes
  `identity read vote`) and renews its access token from the refresh token.
  Tokens are cached until 2 minutes before expiry and renewed on a 401; votes go
  to `POST /api/vote`. Honours
  `X-Ratelimit-Remaining/Reset` (waits up to 6 s, otherwise reports when it
  resets) and 429s. `/r/{sub}/{sort}?after=`, `/comments/{id}?depth=&limit=&sort=`,
  `/api/morechildren` (batches of 100) and `?comment=` for "continue this thread".
  Private, quarantined, banned and missing subreddits get plain messages.
- **Hacker News** (`sources/hackernews.lua`): ids from the Firebase lists, details
  for a page in **one** Algolia request (stories Algolia has not indexed yet come
  from Firebase), threads from Algolia `items/{id}` in one call, top-level
  comments re-ordered to HN's ranking using the story's Firebase `kids`.
- **RSS/Atom** (`sources/rss.lua`): RSS 2.0, RSS 1.0, Atom; Latin-1/Windows-1252
  feeds converted. Opening an item fetches the page and runs the extractor
  (`readerkit/extract.lua`, replaceable): `<article>`/`<main>` or the
  highest-scoring paragraph block, minus nav, ads, share bars, figures and
  bylines. If that yields less than the feed's own text, the feed's text is shown.

### Adding a source (Lobsters, Lemmy…)

The contract is documented at the top of `readerkit/sources.lua`: an adapter
implements `list_feeds()`, `list_items(feed, cursor, opts)` and
`get_item(id, hint, opts)` returning the shared item/comment-tree shapes, plus
optional `load_more`, `feed_sorts`, `comment_sorts`, `feed_from_input`,
`related_feeds`, `status_lines`. Flags (`has_scores`, `score_style = "votes"`,
`has_comments`…) decide what the shared screens show. Add the module to
`ORDER`/`MODULES` in `readerkit/sources.lua`.

## Layout

```
paperboy.koplugin/
  main.lua, _meta.lua         KOReader glue: menus, settings, favorites, offline save
  sources/                    reddit.lua (CLIENT_ID), hackernews.lua, rss.lua
  readerkit/
    pageview.lua              paged block layout (text runs that split across pages, widget rows, tap targets)
    listview.lua, threadview.lua, widgets.lua, ui.lua    the screens
    markdown.lua, markup.lua, html.lua, render.lua       Reddit markdown / HTML -> text, clean XHTML
    feed.lua, extract.lua, charset.lua                   RSS/Atom, article extraction
    pairing.lua, loginview.lua                           the phone-assisted Reddit login
    tree.lua, home.lua, export.lua, format.lua, http.lua, json.lua, sources.lua
tests/                        unit tests, fixtures, emulator scripts (not needed on the device)
```

## Development and testing

Unit tests (418) run with the LuaJIT inside any KOReader Linux build, from its
directory so its bundled `rapidjson` is found:

```bash
cd ~/kotest/ko/lib/koreader && ./luajit /path/to/koreddit/tests/run.lua
```

Emulator: `tests/emulator/run_emulator.sh` starts the KOReader desktop build
(same SDL frontend as `./kodev run`) at Clara BW resolution (1072×1448, 300 dpi,
grayscale) with this plugin linked in. By default Reddit is served from
`tests/fixtures` (hand-built responses); run with `READER_FIXTURES=` to use the
real API. The fixtures also stand in for Reddit's login and vote endpoints, so the
whole login can be rehearsed: open the pairing page from Windows at
`http://localhost:8765/` (WSL forwards it), paste
`http://localhost:65010/reddit_callback?state=<state from the page's link>&code=anything`.
`tests/emulator/testdriver.koplugin` is a dev-only plugin that takes
tap/hold/swipe/screenshot commands from a file (`ko.sh`), which is how the
screens were exercised. On this machine the KOReader build lives in WSL at
`~/kotest`.

## Tested so far

In the emulator (KOReader v2026.07.x desktop build, Clara BW geometry):

- Reddit **live** with the client ID: token request, r/kobo listing and paging,
  a live thread, About screen showing token and rate limit.
- Reddit **fixtures**: sort bar, Join, cards of every kind (text, link, image,
  gallery, crosspost, pinned, NSFW/spoiler, flair), paging and "load more" posts,
  thread rendering (markdown, tables, quotes, spoilers), collapse/expand,
  morechildren, continue-this-thread, long comments across pages, hold menus,
  vote message.
- Hacker News live (list, thread); RSS live (KOReader releases, Ars Technica via
  feed discovery, article extraction); Home across all three.
- EPUB export: saved, opened in KOReader's reader, XML validated.
- Every menu and settings entry built without errors.
- Login, rehearsed against the fixtures: the login screen and QR, the phone page
  in a phone-sized browser, pasting the redirect, the code exchange, "Logged in",
  the pairing port closing; then existing votes shown, upvote, downvote, undo,
  comment votes, logout with revoke, and the login offer when voting logged out.
  Token exchange, refresh, revoke and vote requests are also unit-tested,
  including a revoked login falling back to anonymous reading.

## Not tested yet

- **A complete real Reddit login.** The fixture rehearsal has run end to end. On
  real Reddit, the consent page and Allow were reached on an iPhone, but that app's
  custom-scheme redirect left nothing to copy (see above), so the code exchange,
  voting and refresh against real Reddit are still unverified.

## Not tested on real hardware (check on the Clara BW)

- **The phone reaching the Kobo** on port 8765 over your Wi-Fi (routers with client
  isolation block it; use "Type a code instead"), and the Kobo's address shown
  under the QR (taken from the Wi-Fi route).

- **Wi-Fi handling**: `NetworkMgr:runWhenOnline` turning Wi-Fi on and resuming the
  action; behaviour after sleep/wake with a list open.
- **Speed**: page layout and JSON/HTML parsing on the Clara BW's CPU (big threads
  with 200+ comments, the 1.2 MB KOReader releases feed). Network calls block the
  UI behind a "Loading…" message and cannot be cancelled.
- **E-ink refresh**: ghosting with partial refreshes, the every-6-pages flash, how
  the gray bands, pills and thread lines look on Carta 1300.
- **Touch**: tap-target sizes for ⇧/⇩/⋯ and the pills with a finger; accidental
  collapses when tapping to read.
- **Icons**: rely on KOReader's bundled Nerd Fonts symbols and FreeSans fallbacks;
  if a custom UI font setup removes them, icons show as blanks.
- **Rotation / landscape**: screens are laid out when opened; rotate, then reopen.
- **Saved files** on the FAT32 onboard storage (file names are made FAT-safe) and
  the folder showing up in the Kobo file browser.
- **Kindle**: nothing tried (the login opens port 8765 in the Kindle firewall
  with iptables while the login screen is up, the way KOReader's HTTP inspector does). Non-touch Kindles are not supported (no focus
  navigation of cards); page keys do turn pages.
- **Older KOReader versions** (before ~2025): not tried.

## Known limitations

- **Votes only** need the login: commenting, saving, subscribing (Join stays a
  local favorite) and messages are not implemented. Archived posts cannot be voted on.
- Votes are applied on screen first and undone if Reddit refuses; a slow
  connection blocks the screen briefly while the vote is sent.
- No images or thumbnails (by design for now): image, gallery and video posts show
  a card with a QR-able link.
- HN replies below the top level are in posting order (HN's ranking is only
  fetched for the top level, to keep a thread to two requests).
- The article extractor is a heuristic: JavaScript-rendered pages, paywalls and
  cookie walls give little or no text (the feed's text is shown instead).
- Compressed (gzip) responses are not requested, so large Reddit threads are
  bigger downloads than necessary.

## License

AGPL-3.0, the same as KOReader. See [LICENSE](LICENSE).

## Credits

Plugin layout and menu integration modelled on
[DroidThug/reddle.koplugin](https://github.com/DroidThug/reddle.koplugin) (AGPL-3.0),
used as a structural reference only; no code was copied.
