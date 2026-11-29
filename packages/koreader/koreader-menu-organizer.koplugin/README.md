# Menu Organizer for KOReader

Menu Organizer moves stable Reader and File Manager menu entries without
editing the plugin or patch that created them.

Bundled interface languages: English, Simplified Chinese, and Traditional
Chinese. See [README.zh_CN.md](menuorganizer.koplugin/README.zh_CN.md) for
Chinese documentation.

Open **Tools → More tools → Menu organizer**, choose a context and entry, then
select its destination and position. Restart KOReader after saving changes.

## Installation

Download or clone this repository, then copy the included
`menuorganizer.koplugin` folder into KOReader's `plugins` folder. Restart
KOReader after copying it. For example:

```sh
git clone https://github.com/rubyxs/koreader-menu-organizer.git
cp -R koreader-menu-organizer/menuorganizer.koplugin /mnt/us/koreader/plugins/
```

Rules are stored in `settings/menuorganizer.lua` as relative placements. For
example, the initial migration rule places `pinyin_enhancement_config` in
`device` after `external_keyboard`. Because the rules refer to stable IDs and
anchors instead of copying complete menu arrays, unrelated upstream additions
remain available after updates.

Entries are grouped by their current parent menu. Optional mirroring copies
future edits between Reader and File Manager whenever the stable entry ID and
destination exist in both contexts. Each context also offers a one-action copy
of its customized placements to the other context.

Named user presets snapshot both context rule sets and the mirroring option.
Presets can be applied, replaced with the current configuration, or deleted.

Each stable leaf entry can also be hidden independently in Reader and File
Manager. Each context has a dedicated **Hidden entries** folder in Menu
Organizer, where the same control can restore them later. Hiding participates
in mirroring and user presets.

## Scope

- Supports stable entries processed by KOReader's `MenuSorter`.
- Supports entries supplied by core code, plugins, and user patches.
- Keeps separate Reader and File Manager rules.
- Falls back to the end of the chosen destination if an anchor is unavailable.
- Does not move structural submenu containers or dynamic text-only submenu rows
  that do not have a stable MenuSorter ID.

## License

GNU Affero General Public License v3.0. See [COPYING](COPYING).
