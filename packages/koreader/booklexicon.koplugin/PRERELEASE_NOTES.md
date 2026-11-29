# v0.1.2 · 2026-11-15

Bug fixes:

- A swipe on a lexicon page ("New card", "Edit") no longer turns the book page underneath. A swipe down from the top edge still opens the reader menu and quick settings.
- Saving relation types in German no longer renames the standard types in all lexicons.
- Saving is safe against power loss. A `lexicon.md` changed on a PC while the book is open is never overwritten.
- The lexicon remembers its folder for each book, so it stays with the book when the title or author is changed later.
- Roles are written as English words and shown in the reader's language.
- Card pictures are freed again. A picture that cannot be taken from the book shows a message.
- Faster name lookup on long-press. Only words written like names (e.g. "Nev", not "black") match a part of a name.

Install: unzip and copy `booklexicon.koplugin` to `koreader/plugins/`.

# v0.1.1 · 2026-11-14

# v0.1.0 · 2026-11-14

First test version. One lexicon per book: cards for people, objects, groups and places with pictures, facts, notes, quotes and relations.
Test version of a feature I'd like to propose to ZenOS as a pull request; it also works in plain KOReader.
Install: unzip and copy the folder booklexicon.koplugin into koreader/plugins/.
