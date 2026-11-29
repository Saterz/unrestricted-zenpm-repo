# v0.2.1 · 2026-11-15

First release of Thoughtful Reading: book club style questions at the end of chapters, fully offline. Answer in a few words, attach one of your highlights, or just tick *Noted in my journal*.

Works in plain KOReader and with ZenOS.

## Features

- **Questions at chapter ends:** one to three questions (two by default) for the part of the book you're in (beginning, middle, end), from different categories. In volume 2 or later of a series, series questions come first. Questions with tags only appear in matching books (e.g. crime, nonfiction).
- **Your highlights:** a passage you highlighted since the last stop can become "Why did you mark this?".
- **Lexicon questions:** with a lexicon for the book ([Book Lexicon](https://github.com/Lamberjoe/booklexicon.koplugin)), you get one question about a main character after 40 % and one at the end. The lexicon is only read, never written.
- **Questions & answers / All books:** your answers per book, and all books you answered questions for, also from the library.
- **Export:** one book or all books as Markdown, saved to `koreader/clipboard/`.
- **Edit questions** on the device. Your list is saved to `koreader/settings/thoughtfulreading_questions.txt` and can also be edited on a PC.

## Installation

Unzip and copy `thoughtfulreading.koplugin` to `koreader/plugins/`, then restart KOReader. The menu is under **Tools › Thoughtful Reading**.

## Notes

- Chapter stops stay correct after a font, margin or rotation change.
- The interface follows KOReader's language. The standard questions are in English for now.
