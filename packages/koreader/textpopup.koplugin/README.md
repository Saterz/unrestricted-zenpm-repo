# Text Popup

Text Popup replaces KOReader's large text-selection action grid with a compact, e-ink-friendly toolbar.
It is designed primarily for monochrome Kindle devices, while remaining usable on other KOReader platforms.

## What it does

After selecting text, Text Popup shows one horizontal row containing the first enabled actions and a `•••`
button. Tapping `•••` moves to the next compact row of actions; the toolbar never expands into the stock
multi-row grid.

The initial order is:

1. Highlight
2. Add note
3. Copy
4. Search
5. Additional enabled actions through `•••`

Tapping the Highlight disc saves immediately; holding it opens the configured compact color/style chooser.
The circular disc uses KOReader's current highlight color, and a color chosen there remains current for later
selections. Add note uses a pencil icon and opens the note editor directly with the current style and color. Other
actions reuse KOReader's own callbacks, so
Dictionary, Wikipedia, Translate, View HTML, Follow link, Android sharing, and actions added by other plugins
retain their native behaviour.

## Customization

Open **Tools → Text Popup** while reading a book. You can:

- enable or disable every available action;
- move actions earlier or later;
- use icons or compact text labels;
- show 3, 4, or 5 direct actions before `•••`;
- choose compact, normal, or large buttons;
- position the toolbar near the selection, at the top, in the center, or at the bottom;
- configure Highlight's hold action and show KOReader's own color/style choices in the compact toolbar;
- turn off the emphasized Highlight button in text-label mode; and
- disable Text Popup to restore KOReader's stock selection popup.

Settings are stored in `koreader/settings/textpopup.lua`.

## KOReader setup

No gesture mapping is required, and the text long-press gesture should remain enabled. Text Popup replaces
KOReader's popup only when KOReader is configured to open that popup:

1. Open **Settings → Long-press on text**.
2. Select **Ask with popup dialog**.
3. To use Text Popup for a single selected word too, uncheck **Dictionary on single word selection**.

The third step is optional: leave it checked if a normal long-press on one word should continue opening the
dictionary. Multi-word selections will still use Text Popup.

## Installation

Install it through KOReader App Store or Storefront, or download `textpopup.koplugin.zip` from a release.

For manual installation:

1. Download the release archive.
2. Extract `textpopup.koplugin` into KOReader's `plugins` directory.
3. Restart KOReader.

The final path must contain:

```text
koreader/plugins/textpopup.koplugin/main.lua
```

The repository's `textpopup.koplugin` directory is install-ready and contains only the three runtime files
required by KOReader. Documentation, tests, development scripts, and release metadata remain outside it.

The repository carries the `koreader-plugin` topic used for store discovery. Published releases use the same
semantic version as `_meta.lua`, allowing App Store and Storefront to detect later updates correctly.

## Compatibility and safety

Text Popup wraps `ReaderHighlight:onShowHighlightMenu` at runtime rather than modifying KOReader files. If the
expected KOReader selection API is missing or the compact renderer encounters an error, the plugin logs the
problem and opens KOReader's stock popup instead.

## Development

Run the model tests with Lua 5.1:

```sh
lua5.1 tests/model_spec.lua
```

Build the installable archive with:

```sh
./scripts/package.sh
```

After `VERSION` and `_meta.lua` are bumped together, a successful CI run on `main` publishes the corresponding
`v<version>` GitHub release and attaches the archive automatically.

## License

GNU Affero General Public License v3.0.
