# v0.10.3 · 2026-12-08

## Fixes

- An illustrated book of 30 MB downloads; a file too big says so

**Full Changelog**: https://github.com/danpetrv/lacet/compare/v0.10.2...v0.10.3

# v0.10.2 · 2026-12-01

## Features

- The status strip on the app's own screens: the time, Wi-Fi, the battery

**Full Changelog**: https://github.com/danpetrv/lacet/compare/v0.10.1...v0.10.2

# v0.10.1 · 2026-12-01

## Fixes

- The shortcut cover without its own frame (the Kindle draws one)

**Full Changelog**: https://github.com/danpetrv/lacet/compare/v0.10.0...v0.10.1

# v0.10.0 · 2026-12-01

## Features

- The tab opens without the keyboard; a tap on the line brings it
- Open a book whole: wait for every part, the stub build on request
- A new book opens whole, with «Читать сейчас» and «Отмена» while it downloads

## Fixes

- While chapters are stubs, a tap shows only what is true
- «Заметки» show the highlighted text, the note under it
- A long chapter title takes two lines in the contents
- The clock in the status strip goes on while a panel is open (#23)
- A part FAT32 refuses, 429, a broken build and the swap before close (#19)
- Parsing edge cases (#20)
- Renew the key once when the description does not parse (#21)
- Books are found by their real path (#22)
- Positions count the whitespace crengine collapses (#24)
- One file per service, the old file moved over without a new sign-in (#27)
- A download that ends short says why; 429 keeps waiting; a description not saved starts over
- The shade comes over the waiting screen; the line redraws its box, once a second

## Other

- A copy scaled to the cell, made once; huge pictures are dropped (#11)
- A rebuild does not count the parts' CRC again (#18)

**Full Changelog**: https://github.com/danpetrv/lacet/compare/v0.9.1...v0.10.0

# v0.9.1 · 2026-12-01

## Fixes

- A breaking commit of a skipped type still comes first in the notes
- A power cut while a new edition goes in never pairs a file with another edition's tree (#25)

## Other

- Stylua and luacheck leave the verbatim old releases alone
- The name check fails when it had nothing to read
- The install zip lists the plugin, and a zip that does not list fails
- Whether a book is here whole is told without reading book.json (#26)

**Full Changelog**: https://github.com/danpetrv/lacet/compare/v0.9.0...v0.9.1
