# iconbrowser.koplugin

A [KOReader](https://github.com/koreader/koreader) plugin for browsing KOReader's Nerd Font icon set (plus any custom icons dropped into your `icons/` folder) to find an icon's name.

It's read-only by design: for looking up which name (`"tag.heart"`, `"star.full"`, etc.) corresponds to which glyph, so you can reference it elsewhere — in a patch, a plugin's own icon setting, wherever. It doesn't insert or pick an icon into anything itself.

Ported out of [bookshelf](https://github.com/AndyHazz/bookshelf.koplugin)'s internal icon picker into its own standalone plugin.

## Installation

Copy the whole `iconbrowser.koplugin` folder into your KOReader `plugins/` directory:

```
koreader/plugins/iconbrowser.koplugin/
```

Restart KOReader. Icon Browser shows up under **More tools**.

## Features

- Browse the full icon catalogue, paginated, with a live search/filter.
- Tap an icon to see its exact name in a tooltip.
- **Favorites**: long-press an icon to star it. Favorited icons get a star badge and are reachable from their own dedicated chip, so icons you reference often don't need re-searching every time. Favorites persist in KOReader's own settings directory (`iconbrowser_favorites.lua`), independent of the plugin's own files.

## Structure

```
iconbrowser.koplugin/
├── _meta.lua                          -- plugin name/description
├── main.lua                           -- registers under More tools
└── lib/
    ├── iconbrowser_icons_library.lua  -- grid UI, tap-to-preview, favorites
    ├── iconbrowser_catalogue.lua      -- the icon catalogue itself
    ├── iconbrowser_nerdfont_names.lua -- icon name data
    ├── iconbrowser_pagination.lua     -- pagination helper
    ├── iconbrowser_library_modal.lua  -- modal container
    └── iconbrowser_fonts.lua          -- thin shim so bookshelf-ported code
                                          resolves fonts via core KOReader
                                          APIs instead of bookshelf's own
```
