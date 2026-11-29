# v1.2.0 · 2026-11-07

**Full Changelog**: https://github.com/shiori-koreader/yomimon.koplugin/compare/v1.1.0...v1.2.0

# v1.1.0 · 2026-11-07

**Full Changelog**: https://github.com/shiori-koreader/yomimon.koplugin/compare/v1.0.2...v1.1.0

# v1.0.2 · 2026-11-06

**Full Changelog**: https://github.com/shiori-koreader/yomimon.koplugin/compare/v1.0.1...v1.0.2

# v1.0.1 · 2026-11-06

**Full Changelog**: https://github.com/shiori-koreader/yomimon.koplugin/compare/v1.0.0...v1.0.1

# v1.0.0 · 2026-11-06

## 1.0.0 (2026-11-06)

- Languages are extensible: one folder per language in `yomimon_locales/<code>/` (UI texts, phrase banks, data banks and
  formats), found by scanning the folder and listed in the language menu, with English as the fallback. The English
  UI text is now the translation key in the code. `scripts/check_locales.lua` reports untranslated texts, and the
  README in `yomimon_locales/` explains how to add a language.
- The sprite cache moved to `koreader/yomimon/sprites/`, so a plugin update no longer wipes it; sprites cached
  inside the plugin folder by earlier versions are moved there on first use.
- About and disclaimer: a menu item under *Tools > Yomimon*, shown once after the first welcome.
- The Portuguese voice no longer says gendered things about itself: about a hundred phrases and the trait and mood
  labels were reworded ("fiquei nervosa" became "me deu um nervoso", "AMARGA" became "AMARGURA"). The English
  phrases already had no gender for the creature.
- Settings keys renamed to English (`yomimon_gesture`, `yomimon_open_at_startup`); the old values are carried over
  on first start. The gesture action id, its event and the Simple UI ids keep their old names on purpose, because
  Dispatcher and Simple UI save them in the user's settings.
- Code comments and log messages of every module are in English; CI runs the tests, the locale check and a
  non-blocking luacheck.
- The language menu lists the languages found, and "Automatic" follows the KOReader language (English when there
  is no locale for it). **To keep the Portuguese UI on an English KOReader, pick it once in *Yomimon > Language*.**

## 0.1.1 (2026-11-05)
## 1.0.0 (2026-10-30)

First public release.

- A silverfish that hatches, eats the pages you read and grows through four stages (nymph, young, adult, elder),
  with generations and a family lineage.
- A personality shaped by your reading: 16 literary influences, picked up from the text of your books and from
  their EPUB genre tags, about 70 lines each, plus traits from your habits (night owl, bitter, bold, romantic…).
- It notices characters, words, places and events; comments on chapters; reviews finished books.
- Diary, notebook of your highlights, achievements, bookshelf and lineage.
- Sleep screen with dreams about your reading, and a sleeping drawing for each stage.
- Optional card and button for the Simple UI plugin.
- Portuguese and English.

Changes since the beta (2026-10-29):

- The plugin folder is now `silverfish.koplugin`. Delete the old `traca.koplugin` before installing; your
  silverfish keeps its progress.
- Literary influences speak more often and with much more variety (about 70 lines each, up from 12).
- The sleep screen shows only dreams, with a sleeping drawing for each stage, centred, without cards.
- New egg drawing.
- Fixed: after the silverfish screen was covered by another window (for example, Simple UI's home screen after
  waking up), leftover silverfish screens could pile up and show up when leaving KOReader.
