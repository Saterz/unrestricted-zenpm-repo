# Readuet for KOReader

A [KOReader](https://koreader.rocks/) plugin for people who read in a language they are learning. It connects your e-reader to [Readuet](https://readuet.com), an app that plays an audiobook while you read the matching ebook.

- **Translate in context.** Long-press a word and see what it means in that sentence. It is saved for spaced-repetition review.
- **See the words you are learning.** They are underlined on every page of your Readuet books: the newer the word, the heavier the line.
- **Open your library.** Your Readuet books and thousands of free public-domain ones, from the e-reader.
- **Keep your place.** KOReader's own Progress sync is set up for you, so you can stop on e-ink and pick up the audiobook in the app at the same sentence.

| Words you are learning | A long-pressed word | Signing in |
|---|---|---|
| ![A page with the words being learned underlined](screenshots/e1-marked.webp) | ![The translation of a long-pressed word](screenshots/e2-popup.webp) | ![The sign-in code](screenshots/e3-sign-in.webp) |

## What you need

- KOReader on a Kobo, Kindle, PocketBook or Android device.
- A Readuet account. A free one is enough for the library and translations, with a daily limit on translations. Progress sync needs a paid plan.
- Wi-Fi for signing in, translating and downloading books. Underlines work offline once a book has been opened online.

The plugin talks to the Readuet service, which is not open source. When you translate, it sends the word and its sentence to the Readuet server.

## Install

1. Download [readuet.koplugin.zip](https://readuet.com/downloads/readuet.koplugin.zip) and unzip it. You get a folder called `readuet.koplugin`.
2. Copy that folder into KOReader's `plugins` folder:

   | Device | Folder |
   |---|---|
   | Kobo | `.adds/koreader/plugins/` |
   | Kindle | `koreader/plugins/` |
   | PocketBook | `applications/koreader/plugins/` |
   | Android | `koreader/plugins/` in the device's storage |

3. Restart KOReader and open **Tools → Readuet → Sign in…**. Enter the code it shows in the app, or at [readuet.com/link](https://readuet.com/link).

Once a day, when Wi-Fi is already on, the plugin checks readuet.com for a new version and asks before installing it.

Full guide: [readuet.com/docs/koreader](https://readuet.com/docs/koreader)

## Development

The specs need only LuaJIT, no framework:

```
luajit spec/run.lua
```

This repository is a published copy: the plugin is developed alongside the Readuet server and copied here with each release. Issues are welcome here, or write to support@readuet.com.

## Licence

[MIT](LICENSE)
