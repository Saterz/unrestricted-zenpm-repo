# Kosu

Kosu is a [KOReader](https://github.com/koreader/koreader) plugin that reads manga from a [Suwayomi](https://github.com/Suwayomi/Suwayomi-Server) server. It logs in, browses the library, streams chapter pages, keeps those images on the device, and writes reading progress back to the server.

This repository is the plugin scaffold: the KOReader package layout, the Suwayomi client, the on-disk cache, and the menu and reader flow. Copy the inner `kosu.koplugin/` directory into KOReader, or install a release through Storefront or the App Store.

## Install

KOReader only loads a directory whose name ends in `.koplugin` and that contains `main.lua` and `_meta.lua`. The directory name is the plugin id (`kosu.koplugin` becomes `kosu`).

That directory is the inner `kosu.koplugin/` folder. The git root is the README, tests, and packaging, not the plugin. Cloning or copying this repository into KOReader's plugins folder does not load Kosu, because `main.lua` is one level down.

### Release zip

Download `kosu.koplugin.zip` from the latest [GitHub release](https://github.com/predmore/kosu.koplugin/releases). The archive contains one folder, `kosu.koplugin/`. Copy that folder into KOReader's user plugin directory, `DataStorage:getDataDir() .. "/plugins/"`, then restart KOReader.

On desktop Linux that directory is usually `~/.config/koreader/plugins/`. On a Kindle, `DataStorage:getDataDir()` is often `/mnt/us/koreader`, so the plugins directory is `/mnt/us/koreader/plugins/`.

### Git checkout

Link the inner folder, not the repository root:

```sh
./install.sh
```

`install.sh` links `kosu.koplugin/` into `${KOREADER_PLUGINS_DIR:-${KOREADER_DATA_DIR:-$HOME/.config/koreader}/plugins}`. Pass another plugins directory as the first argument. It will not replace a real directory that is already there. Restart KOReader.

The same link by hand:

```sh
ln -s /path/to/this/repo/kosu.koplugin "${KOREADER_DATA_DIR:-$HOME/.config/koreader}/plugins/kosu.koplugin"
```

Kosu shows up under the search menu, next to other library sources. Leave `_meta.lua` without a `name` field; PluginLoader derives the name from the folder and warns if `name` is set. Keep `version` a quoted string, and keep it equal to the string returned by `kosu/version.lua`. Storefront and the App Store read `_meta.lua` as text when they check for updates. They do not execute it, so `version = require(...)` would not count.

`is_doc_only` is false, so the same plugin starts in the file manager and again inside a book. The library is available in both. A book opened from `cache/kosu/native/...` also reports page turns back into Kosu's progress file. That path is reserved for a later handoff into KOReader's own reader.

## Storefront and the App Store

[Storefront](https://github.com/ultimatejimmy/storefront.koplugin) and the [KOReader App Store](https://github.com/omer-faruq/appstore.koplugin) install a plugin by downloading a GitHub archive, finding `_meta.lua`, and copying only that directory. Both the source zipball and `kosu.koplugin.zip` put that file at `kosu.koplugin/_meta.lua`, so the installed folder is `plugins/kosu.koplugin/` and the README, tests, and workflows stay out of it.

The App Store discovers repositories with the GitHub topic `koreader-plugin`. Storefront searches that topic and repository names containing `.koplugin`, then drops any plugin that has no GitHub release from the catalog it ships. The repository has to be public; a private repository is not in either catalog.

Publish with a tag `vX.Y.Z` whose `X.Y.Z` is the quoted `version` in `_meta.lua` (today `v0.1.0`). `.github/workflows/release.yml` builds `kosu.koplugin.zip` and attaches it to the release. Storefront prefers a zip asset whose name contains `koplugin`, so that file is chosen over GitHub's automatic source archive.

Build the same zip locally:

```sh
./tools/package-plugin.sh
```

That writes `dist/kosu.koplugin.zip`.

## Layout

```
LICENSE                    MIT License
install.sh                 symlink kosu.koplugin/ into KOReader's plugins
tools/package-plugin.sh    build dist/kosu.koplugin.zip
kosu.koplugin/
  LICENSE                  same license, included when the plugin is installed
  _meta.lua              Plugin Manager title, description, and version
  main.lua               WidgetContainer lifecycle and menu registration
  kosu/
    version.lua
    json.lua             JSON codec used by the GraphQL client
    url.lua              Base URL, page URLs, form bodies
    auth.lua             none, basic_auth, ui_login, simple_login
    queries.lua          GraphQL documents
    client.lua           Suwayomi API, with an injected HTTP transport
    http.lua             LuaSocket transport (device only)
    settings.lua         Server list and reader preferences
    storage.lua          KOReader settings dir + cache dir (device only)
    persist.lua          Lua table dump for progress, library, manifests
    paths.lua            Cache paths; ids cannot escape the cache root
    progress.lua         0-based progress, conflict handling, KOReader pages
    library.lua          Chapter order, shelf sort, unread filter, continue page
    precache.lua         Which chapters and pages to store for offline
    session.lua          One open chapter
    images.lua           Cover URL, file type, credential scoping
    ui/
      app.lua            Menus, library, chapters, sync
      reader.lua         Streaming pager
      dialogs.lua        Info messages and blocking status
tests/run.lua            Lua 5.1 checks, including the install layout
```

PluginLoader prepends `kosu.koplugin/?.lua` to `package.path`. Modules are required as `kosu.client`, which loads `kosu/client.lua`. The `kosu.` prefix is deliberate: a file named `util.lua` would shadow KOReader's own `util` while the plugin is loading, because the plugin path is searched first.

`main.lua` stays a lifecycle shell, the same split KOReader uses in plugins such as kosync and the one Rakuyomi uses for its file-manager versus reader startup. Protocol code does not require KOReader, so it can be tested with stock Lua 5.1.

## Suwayomi

The client speaks GraphQL at `POST <base>/api/graphql`. `base` is the scheme, host, port, and any subpath, without a trailing slash (`http://192.168.1.20:4567` or `https://example.com/suwayomi`).

| Action | Call |
| --- | --- |
| Probe | `aboutServer` |
| UI login | mutation `login` → `accessToken` + `refreshToken`; later `refreshToken` |
| Library | `mangas(condition: { inLibrary: true })` and `categories` |
| Browse sources | `sources` and paged `fetchSourceManga` (Popular, Latest, Search) |
| Follow titles | `updateManga` with `inLibrary: true`, then `updateMangaCategories` |
| Create category | `createCategory` |
| Chapter list | `chapters(condition: { mangaId })`; `fetchChapters` when the list is empty |
| Page list | mutation `fetchChapterPages` |
| Progress | mutation `updateChapters` with `lastPageRead` and `isRead` |
| Covers | `GET /api/v1/manga/<id>/thumbnail` |

`lastPageRead` is the 0-based index of the page last opened. The chapter is read on the last page (`lastPageRead + 1 == pageCount`). KOReader document pages are 1-based; that conversion happens only in `Progress.from_koreader_page`.

Auth modes match `server.authMode`:

- **none** — no credential header.
- **basic_auth** — `Authorization: Basic` on every request to the server. Suwayomi 2.4 answers a refused credential under `/api/` with `404` instead of `401`, because the API's unmatched-route hook overwrites the status. The `WWW-Authenticate` header is still sent, so Kosu treats any response that carries it as rejected credentials.
- **ui_login** — JWT from `login` / `refreshToken`. Access tokens are short (the server default is about five minutes). Kosu refreshes them a minute early and once more after a 401. The refresh call is sent without the expired bearer, because the login mutation refuses a request that is already authenticated.
- **simple_login** — `POST /login.html` with form fields `user` and `pass`, and `redirect` disabled so the `303` can be read. Only a redirect counts as a login: a wrong password renders the form again with `200` and still sets a cookie for an anonymous session. The session cookie (Jetty's `JSESSIONID`) is kept and sent back. The server stores that session in memory for about 30 minutes, and drops it on restart, so Kosu logs in again on each connection.

Page URLs from `fetchChapterPages` are either server-relative (`/api/v1/manga/.../page/0`) or an upstream CDN URL. Relative URLs are joined to `base`. The `updateProgress` query flag is stripped before a download: Suwayomi treats it as "mark this page read", which would advance progress while prefetching. Credentials are attached only when the image host is the Suwayomi origin, so a bearer token is not sent to a CDN.

Suwayomi 2.4 answers `424 Failed Dependency` when a page or cover cannot be fetched from the manga's source site, and puts the Java exception and stack trace in GraphQL error messages. Kosu shows a source failure for the `424`, and only the first line of a GraphQL error (for example "Refresh the chapter list.").

## Reading and cache

KOReader fixes a document's page count when the file opens. A chapter that is still downloading cannot grow inside `ReaderUI`. Rakuyomi works around that by downloading the whole chapter, then calling `ReaderUI:showReader`. That is a good offline reader and a poor stream.

Kosu's pager owns the page list. It downloads the current image (and prefetches the next ones), stores the file, and draws it with `ImageWidget`, the widget KOReader already uses for pictures. A page with the opposite orientation from the screen rotates 90 degrees before it fills the screen, reducing distortion; square pages remain upright. Manga defaults to right-to-left: the left side of the screen moves forward. Left-to-right flips that, and matches a west-swipe to turn forward. The center of the screen shows a large bottom bar over the page, with Close and the page position; tap the center again, or the bar outside Close, to hide it. Hold the center for chapter navigation. A full screen refresh runs on the first page and then every six pages, because e-ink ghosting shows up on pictures.

Files:

```
<koreader>/settings/kosu.lua            servers, tokens, reader settings
<koreader>/settings/kosu_progress.lua   per-server chapter progress
<koreader>/settings/kosu_library.lua    last library payload
<koreader>/cache/kosu/covers/<server>/<manga>.<ext>
<koreader>/cache/kosu/pages/<server>/<chapter>/manifest.lua
<koreader>/cache/kosu/pages/<server>/<chapter>/0000.jpg
<koreader>/cache/kosu/native/<server>/<chapter>/...
```

Page filenames are 0-based, same as `lastPageRead`. The manifest remembers each page URL and the local filename. If the file is already there, the pager does not touch the network, including when wifi is off. Opening a chapter downloads the page on screen, then prefetches the next few. The rest of the chapter stays on the server until those pages are shown. A saved chapter opens from its manifest with no page-list request; only missing pages are streamed. The library is a cover grid grouped by category (server order). Opening a manga puts Continue, Save for offline, Refresh chapters, and View cover in a button grid under the title, and lays the chapters out two across (one column on a narrow screen) so each name stays wide enough to read beside its status. Read chapters are dim. A chapter in progress shows its page. A title in more than one category appears in each section, and titles with no category sit under Uncategorized. Sort, the unread-only filter, and the category filter still apply. A letter tile stands in until the cover file is downloaded. The shelf can save a manga, its unread chapters, or a chosen set into this same page cache. "Delete downloaded pages and covers" removes `cache/kosu` and leaves progress in the settings directory.

The selected category is remembered separately for each server. Sort, the unread-only filter, reader direction, chapter order, and server selection are also restored when Kosu is opened again.

Use **Browse sources** on the library toolbar to see the server's installed sources. Open a source for Popular titles, Latest where supported, or a title search. Results load a page at a time. Open a title, choose **Follow in category**, then select an existing category, Uncategorized, or create a new category. You can add a followed title to another category without removing its other categories; **Remove from all categories** clears its category memberships. The library refreshes when you return to it. Source browsing and following require a connection to the server.

Automatically downloaded pages and covers share a 256 MB cache budget. Kosu checks the cache when it starts, after reading a chapter, and after downloading covers. When the budget is exceeded, it removes chapters that were opened least recently and the oldest downloaded covers first. Chapters explicitly saved for offline use, and covers for those titles, are protected and do not count toward the budget. Existing chapter caches from versions without an offline marker are also kept, because Kosu cannot tell whether they were saved explicitly. The manual delete action still removes all downloaded pages and covers.

Progress conflicts use timestamps. The newer side wins. A local page that has not been pushed is kept when the server clock is not strictly later, and that page is uploaded the next time the server is reachable (opening the library or Continue, closing a chapter, or Sync progress). Once either side has marked a chapter read, paging backward does not clear that flag. The page on screen is recorded as soon as it is shown, including while offline, so Continue opens that page rather than the start of the chapter.

Passwords and tokens are stored in `kosu.lua` in the KOReader settings directory, the same way KOSync stores its password.

## Checks

The protocol, cache, and progress modules run under Lua 5.1 (KOReader uses LuaJIT, which is 5.1-compatible):

```sh
lua5.1 tests/run.lua
```

The menu and pager need a device or a KOReader checkout. They are not exercised by `tests/run.lua`.

## Not in this scaffold

- Installing and managing Suwayomi extensions (browse uses sources already installed on the server).
- Packing a finished chapter and opening it with `ReaderUI`. The `cache/kosu/native/<server>/<chapter>/` path and the `onPageUpdate` hook are the seam. ReaderUI still cannot show a chapter whose files are arriving mid-read, so the streaming pager stays the reader.
- WebSocket subscriptions for library updates.

## License

Copyright (c) 2026 Caleb Predmore

Kosu is released under the MIT License. See `LICENSE` for the full text.

The full text is `LICENSE` at the repository root, which is what GitHub uses for the license listing. The same file is `kosu.koplugin/LICENSE`. Storefront and the App Store copy that inner directory, so an installed copy still includes the license.
