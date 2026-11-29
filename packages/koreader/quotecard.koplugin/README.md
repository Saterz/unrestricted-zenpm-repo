# Quote card for KOReader

Quote card adds a **Quote card** action to KOReader's text-selection popup. It
shows the selected text full-screen in a simple e-ink layout, followed by the
current book title and author. Tap anywhere (or press Back) to close it.

## Install with KOReader App Store

This repository is already laid out as a standalone KOReader plugin: its name
ends in `.koplugin`, and `_meta.lua` and `main.lua` are at the repository root.

1. Open **Tools → App Store** in KOReader.
2. Open the gear menu and choose **Install plugin from URL**.
3. Enter this GitHub repository's **owner** and the repository name **`quotecard.koplugin`**.
4. Choose **Install**, then restart KOReader when prompted.

To install manually, copy this repository as a folder named
`quotecard.koplugin` into KOReader's `plugins` directory and restart KOReader.

## Use

Select text while reading, tap **Quote card**, and tap anywhere on the card to return to the book.

### ZenUI

ZenUI replaces KOReader's standard selection popup and hides third-party
actions by default. In ZenUI, open **Reader → Highlight/Lookup** and enable
**Show other items** (**Mostrar otros elementos** in Spanish). Quote card will
then appear below ZenUI's icon row when you select text.

If you leave **Show other items** disabled, turn off ZenUI's custom highlight
menu to use KOReader's standard selection popup instead. A simple long-press
may open ZenUI's dictionary lookup; drag across text (or enter selection mode)
to open the highlight/selection popup where Quote card is registered.

## Development

The selection and metadata rules are dependency-free and have a small test
suite. Run it with Lua 5.1 or LuaJIT from the repository root:

```sh
lua tests/quote_data_test.lua
lua tests/quote_card_integration_test.lua
```

The integration smoke test loads the real plugin entry point with a minimal
KOReader API harness. It verifies registration, cleaned multilingual
selections, metadata propagation, UIManager handoff, and dismissal behavior.
It does not replace visual testing in KOReader's emulator.

GitHub Actions runs both test files and the Lua syntax check on every push and
pull request. The release workflow repeats the same validation before building
an archive.

The UI layer uses KOReader's native widgets. For integration testing, place or
symlink this repository at `plugins/quotecard.koplugin` in a KOReader checkout
and exercise it in the emulator with both EPUB and PDF selections.

## Publish a release

Releases are published automatically by GitHub Actions when a semantic-version
tag is pushed. Keep the version in `_meta.lua` and the tag in sync, then run:

```sh
git tag -a v1.1.0 -m "Release v1.1.0"
git push upstream main --follow-tags
```

The workflow runs the dependency-free tests and Lua syntax checks, then creates
`quotecard.koplugin-v1.1.0.zip` with the runtime files needed for manual
installation and attaches it to the GitHub release. The KOReader App Store
continues to install from the repository itself.
