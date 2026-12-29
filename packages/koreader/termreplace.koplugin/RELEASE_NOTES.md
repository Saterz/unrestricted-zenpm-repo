# v0.3.0 · 2026-12-17

## What's new

- **Much lower memory use on large novels.** The plugin now works through one chapter at a time. In a PC test on a novel with 7,330 chapters, peak memory fell from 375 MB to 38 MB, and the undo history from about 14 MB to 0.25 MB.
- **Remove website lines.** Put a `*` where the text varies, tick **Use * for any text**, and leave **Replace with** empty. For example, `visit * for the latest chapter` finds every spelling of the site name. You review the list of matches before anything is removed.
- **Removed text can be put back** with **Change back**.
- **Less waiting:** fewer progress updates, and images and fonts are no longer recompressed.

## Fixes

- Terms were missed when the book's source had a line break inside them.
- **Change back** lost the original capitals when **Match case** was off.
- Replacing "Lin" with "Lin Feng" twice gave "Lin Feng Feng".
- **Use another term…** on only some places mixed up the undo history.
- Changing back a few places of an entry without recorded places removed the whole entry.
- **Restore original** also cleared glossary entries made before the backup.

## Good to know

- The list for choosing places holds up to 3,000 places.
- A `*` doesn't match across links or other formatting.
- Undo history from v0.2.0 still works.

**Full changelog**: https://github.com/xros96905/termreplace.koplugin/compare/v0.2.0...v0.3.0

# v0.2.0 · 2026-12-17

## What's new

- **Clearer wording.** Messages now say how many places in this book will change, instead of "matches in N files".
- **Precise undo.** **Change back** only reverts the places the plugin changed. Places where the new term was already in the book stay as they are.
- **Choose places to change.** See every place a term appears, with its sentence and position in the book, and pick which ones to change. Includes select all, select none, invert and select range.
- **Progress bar** while searching and updating. Tap it to stop; the book is left as it was.
- **Backup checkbox** in the replace dialog, for that change only.
- **Use another term…** changes the places of a glossary entry to a different term.

## Good to know

- Replacements made with v0.1.0 didn't record their places, so **Change back** asks you to pick them from a list.

**Full changelog**: https://github.com/xros96905/termreplace.koplugin/compare/v0.1.0...v0.2.0

# v0.1.0 · 2026-12-17

**Full Changelog**: https://github.com/xros96905/termreplace.koplugin/commits/v0.1.0
