# v1.0.2 · 2026-09-03

Two fixes, one of them in the reader's core navigation.

## Paging back moved one ayah, not one page

On a page showing ayat 11–13, tapping back gave 10–12. It should have gone to 8–10.

`topOfPreviousPage` searched for a page boundary that ended exactly where the current page began — a boundary that usually does not exist, because where a page ends depends on where it started. When the first probe overshot, which is the common case, it returned an unvalidated default of `ayah - 1`.

It now packs backwards from the row above using the same budget and per-row cost the forward packer uses.

**If you have v1.0.1, update.** This affects every backward page turn in the interleaved reader.

## One menu entry instead of seven

The plugin registered seven top-level items in KOReader's Tools menu, each prefixed `Qur'an —`. On a device where Tools is already shared with every other plugin, that was most of a screen spent on one.

Now a single **Qur'an** entry opening a submenu: Read, Surahs, Juz, Go to reference, About, Pack self-test, Test ayah.

Gesture bindings are unaffected — all seven Dispatcher actions are still registered, so anything you have bound to a swipe keeps working. The menu and the dispatcher are separate registries and only one of them needed to shrink.

## Also

`tests/test_rows_paging.py` is the first test in the project to *run* the interleaved page packer rather than model it — it loads the real Lua under the same LuaJIT the device uses, with KOReader's widgets stubbed. Six tests, mutation-verified.

## Verifying this download

The archives are built reproducibly, so `python tools/make_release.py` from this tag gives byte-identical files:

```
8cf102973844bbd4829d6dc239ebef680c6d1eab2e145bfced4557e87048b0e7  quran-1.0.2.tar.gz
8849b8a0de7ced487ea633af3823ba12c8fff886bebbe272525ae6d5fcba1c24  cardstation-style koplugin zip
```

## Which file do I want?

- **`quran.koplugin.zip`** — for the on-device KOReader plugin stores.
- **`quran.tar.gz`** — the complete install by hand: extract into `/mnt/us/` and the plugin, the Arabic font and the KUAL entry all land where they belong.

Nothing about the text has changed: Arabic is Tanzil's Uthmani edition, byte-pinned and verified on every build; the bundled English is Pickthall (1930), public domain. A translation you side-load at `<koreader>/settings/quran-translation.db` still takes precedence over the bundled one.

# v1.0.1 · 2026-08-26

Fixes a crash that took KOReader down.

Paging **backward** out of ayah 1 of any surah killed the reader outright. \DB.getSurahAyahCount\ returned SQLite's raw \int64_t\ cdata rather than a Lua number; cdata compares and does arithmetic like a number, so it passed every bounds check untouched and only failed when it reached a string concatenation, where LuaJIT has no \__concat\ for it and aborts the process.

One gesture reproduced it, and it shipped in v1.0.0. If you have v1.0.0, update.

\	ools/check_m3.py\ X25 now asserts that every database getter reading an integer column converts it, so this class of bug fails the build rather than the device.

# v1.0.0 · 2026-08-23

First public release.

A KOReader plugin for reading the Qur'an on a jailbroken Kindle: Uthmani
Arabic beside an English translation, entirely offline.

## Which file do I want?

| Asset | For |
|---|---|
| **`quran.koplugin.zip`** | the on-device KOReader plugin stores — [Storefront](https://github.com/ultimatejimmy/storefront.koplugin), [AppStore](https://github.com/omer-faruq/appstore.koplugin). The plugin alone. |
| **`quran.tar.gz`** | the complete install by hand. Extract into `/mnt/us/` and everything lands where it belongs — plugin, Arabic font, KUAL entry. |
| `quran-1.0.0.tar.gz` | identical bytes to `quran.tar.gz`, under a versioned name so "which build is this" stays answerable from the filename. |

The plugin zip **does not carry the Scheherazade New font**, because a font
belongs in KOReader's font directory and that is not inside a plugin. Installed
that way the Arabic falls back to KOReader's bundled Noto Sans Arabic —
correctly shaped and perfectly legible, just not a Naskh face. To add it, copy
`fonts/ScheherazadeNew-Regular.ttf` from the source tree into
`/mnt/us/koreader/fonts/`, or install from `quran.tar.gz` instead.

Both tarballs are reproducible: `tools/make_release.py` fixes mtimes,
ownership and gzip headers, so a rebuild from this tag produces the same
SHA-256 as the published `.sha256`.

## What it does

- **Two-column reader.** Arabic and English side by side, breaking pages on
  ayah boundaries rather than mid-verse. An ayah too long for one screen (2:282
  is the worst case) splits across pages by measured height, with both columns
  advancing by their share so neither runs out ahead of the other.
- **Dictionary lookup.** Hold a word in the translation column and KOReader's
  dictionary opens on it; drag to extend across several words. The Arabic
  column is deliberately inert — StarDict indexes are Latin-script and would
  only ever miss on Uthmani text.
- **Navigation.** All 114 surahs, all 30 juz, and a reference jump (`2:255`).
- **Bookmarks**, with optional notes.
- **Per-script typography.** Arabic and English carry independent font size and
  line height, because they need to.
- **Position memory** per surah, surviving a mode switch.

## Text, and where it comes from

The Arabic is **Tanzil's Uthmani edition**, vendored byte-exact, pinned by
SHA-256, and re-verified on every build. It is never normalised, reflowed or
re-encoded — Unicode normalisation *changes* this text, and a pipeline that
tidies scripture is a pipeline that corrupts it.

The English is **Marmaduke Pickthall's 1930 translation**, in the public
domain: the US term expired 1 January 2026 and life+70 expired in 2006.

Pickthall is archaic by design — *Lo!*, *thou*, *hath*. It ships because it is
free to redistribute, not because it reads most clearly. No English translation
is currently both modern and unencumbered; the survey is in
[docs/BACKLOG.md](https://github.com/alfajrd/kindle-quran/blob/main/docs/BACKLOG.md).

**You can replace it.** Drop your own pack at
`<koreader>/settings/quran-translation.db` and it takes precedence over the
bundled one.

## Requires

KOReader. The plugin renders nothing without it — Kindle's own framework has no
complex-script shaping, so Arabic would come out unjoined.

Tested on a **Paperwhite 11**. Pure Lua with no compiled code, so it should run
anywhere KOReader does, but that is the only device it has been checked on.

## Licensing

Third-party material and its terms are recorded in
[THIRD-PARTY.md](https://github.com/alfajrd/kindle-quran/blob/main/THIRD-PARTY.md),
which ships inside the plugin directory too. Scheherazade New is SIL OFL 1.1
and its licence travels with it.
