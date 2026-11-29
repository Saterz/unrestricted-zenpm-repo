# QuickMenu: Bookshelf

[Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin) as a toggleable
[QuickMenu](https://github.com/jbreizh/quickmenu.koplugin) item, rendered
with full QuickMenu styling (button, shadow) and Bookshelf's own tab icon.

- **Tap / hold**: opens the shelf from anywhere — including from inside a
  book, where Bookshelf's own menu deliberately adds nothing to the reader.

## Requires

- [QuickMenu](https://github.com/jbreizh/quickmenu.koplugin) 2.0+
- [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin) 6.x
  (the button hides itself when Bookshelf isn't active)

## Install

Via Storefront/AppStore, or manually:

1. Download `quickmenu_bookshelf.koplugin.zip` from
   [Releases](../../releases).
2. Unzip it and copy the `quickmenu_bookshelf.koplugin` folder into KOReader's
   `plugins` folder (`koreader/plugins/`, `.adds/koreader/plugins/` on Kobo).
3. Restart KOReader.

The button is added to QuickMenu's Actions section automatically on first
run. Remove or re-add it any time in QuickMenu's settings (Actions section),
or from Tools → QuickMenu: Bookshelf.

On first run the plugin also stages Bookshelf's tab icon into
`koreader/icons/bookshelf.svg` (the documented user-override slot), so the
button and the file-manager tab share one icon. Delete that file to revert.
If the Solar icon pack is active it supplies this same lookup instead.

## Notes

- QuickMenu 2.0's `require("config")` collides with HomeAssistant's
  `config.lua` when both are installed; if the QuickMenu tab is missing, it
  needs the documented one-spot patch (load its own `config.lua` by path).
  This companion is unaffected by that collision.

## License

AGPL-3.0-only, see [LICENSE](LICENSE).
