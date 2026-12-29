# vatican.koplugin

Browse, search and download magisterial documents from
[vatican.va](https://www.vatican.va), converted to clean EPUB on the device.

The site serves its documents as legacy HTML wrapped in a heavy page template.
This plugin keeps only the text, resolves the entities, closes the markup and
turns the site's footnote anchors into EPUB3 notes — which KOReader shows as
in-page popups instead of a jump to the end of the book.

## Installing

Custom plugins live outside `plugins/`, so KOReader must be told where to look:

    Menu → Settings → Plugin management → (long press) → extra plugin paths

Add the `custom_plugins` directory of this repository. Then enable
*Vatican library*, which appears under the search menu.

## Using it

* **Browse by pope** — pope → kind of document → (year → month →) document.
  This covers everything the site publishes, including the medieval
  pontificates.
* **Search** — full text, but see the caveat below.
* **External search (web)** — queries `site:vatican.va <terms>` on a
  public search engine (Mojeek, falling back to Brave, then DuckDuckGo)
  to find documents the site's own index misses. Anonymous HTML scraping,
  no API key: expect the occasional "search failed, try again later" when
  every engine's anti-bot defenses trip at once — this is a structural
  limitation of scraping public search result pages, not a bug.
* **Open a vatican.va address** — paste the URL of any document page.

The language chosen in the menu is the language documents are fetched in; the
site publishes different subsets per language, so a document missing in Latin
may well exist in Italian.

## How the site is read

There is no public API, so the plugin uses what the site itself uses.

| Need | Source |
| --- | --- |
| List of popes and sections, localized | the labels embedded in `/content/vatican/<lang>/search.html`, minus the section slugs from the Solr facets |
| Sections of a pope | the `*.index.html` links on `/content/<pope>/<lang>.html` |
| Documents of a section | `<div class="item">` entries of `<section>.index.html`, or its per-year sub-indexes for the prolific ones |
| Document body | `div.testo` of the document page |
| Full-text search | `/bin/servlet/solr/search`, the endpoint behind the site's own search box |
| Documents missing from the search index | `site:vatican.va` on Mojeek, Brave or DuckDuckGo (whichever answers first) |

**The search index only covers the recent pontificates.** Querying
`resource_pope_s:pius-x` returns nothing at all, and *Editae saepe* cannot be
found by title, although both are reachable by browsing. This is a property of
the site, not of the plugin: browsing is the exhaustive path, search is a
convenience for modern documents.

Two quirks of that endpoint, copied from the site's own JavaScript: query terms
must be joined by the literal marker `AXNXD` to mean AND (plain spaces mean OR),
and quoted phrases are not supported.

## Caching

Index pages are cached under `<data dir>/cache/vatican` for a week; the roster
of popes for a day, and it is refreshed in the background once a day so the
first screen is instant. If the site is unreachable, a stale cached copy is used
in preference to an error. Both can be cleared or forced from the plugin menu.

## Development

The sources are MoonScript, compiled at load time by the vendored `moonscript/`
(as with the other plugins in `custom_plugins/`). To check them without starting
KOReader:

    nix develop --command luajit moonc.lua *.moon

Offline unit tests, run in CI along with the rest of KOReader
(`spec/unit/vatican_spec.lua`, fixtures in `spec/unit/vatican_fixtures/`):

    nix run .#test -- front vatican

An end-to-end check against the live site — the only thing that notices when
vatican.va changes its markup:

    nix run .#build       # once, to get an emulator build
    nix run .#vatican-smoke

And to try the plugin by hand:

    nix run .#run
