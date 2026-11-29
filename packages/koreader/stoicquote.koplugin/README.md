

# Stoic Quotes for KOReader

A KOReader plugin that displays a random stoic quote in a small pop-up when you unlock. It provides settings to control appearance and behavior of the plugin.

## Features

- Shows a random quote in a `QuoteWidget` with basic formatting (bold/\[italic\]/alignment).
- Settings to specify appearance

## Installation

1. Download the latest `stoicquote.koplugin.zip` file from the latest release in [release page](https://https://github.com/markleenders/stoicquote.koplugin/releases).
2. Extract the files and paste the `stoicquote.koplugin` folder into your KOReader `plugins` directory (`koreader/plugins/`, the `koreader` directory will depend on your device).
3. Or search for the plugin in the plugins App Store
3. Restart your KOReader.
4. Make sure the plugin is enabled (`Settings Menu -> More Tools -> Plugin Management -> Make sure Stoic Quote is ticked`)

## Usage

- Open KOReader → More Tools → Stoic Quote Options.
- Select **Stoic Quote Settings** provide the location to all your books, and customize the appearance of the widget. 
- Try **Debug: Show A Stoic Quote** to preview a random quote immediately.
- The plugin shows a stoic quote when resumed or activated, using the configured font and appearance settings.

## Settings

Access these under More Tools → Random Quote Options → Random Quote Settings.

- Title: choose between the default title, no title, or enter a custom title string.
- Font face: select a font face; the plugin attempts to resolve and use the requested face.
- Font size: choose the display size used by the `QuoteWidget`.

## Advanced / Curating the Library

The plugin stores its quotes in the plugin folder as `quotes.lua`. Advanced users can directly edit the `quotes.lua` if they wish.

## Troubleshooting

- No quotes shown: run **Debug: Show A Stoic Quote** to confirm runtime behavior. 

## Compatibility

- Should work with all compatible devices. It runs on my Kobo Clara and Linux. 

## License

AGPL-3.0-or-later (same license as KOReader).


## Contributing

Contributions and issues are welcome. Open an issue if you find a bug or want a new feature. If you can help me make this better, make sure to do a Pull Request.

## Inspired by

https://github.com/DenisovichDev/randomquote.koplugin
