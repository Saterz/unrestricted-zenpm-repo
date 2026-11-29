# Multi-line TOC Plugin for KOReader

This plugin enhances the table of contents (TOC) display in KOReader by enabling multi-line and multi-column layouts, allowing full chapter titles to be visible instead of being truncated.

## Features

- **Multi-line Display**: Shows full chapter titles across multiple lines instead of truncating them
- **Customizable Line Limits**: Set maximum number of lines per TOC item (1-10 lines)
- **Font Size Control**: Override default font size for better readability
- **Compact Mode**: Reduce padding between items for more content per screen
- **Column Layout**: Experimental multi-column layout support
- **Easy Configuration**: Access all settings through the main menu

## Installation

1. Copy the `multitoc.koplugin` folder to your KOReader `plugins` directory
2. Restart KOReader or reload the document
3. The plugin will appear in the main menu under "Multi-line TOC settings"

## Usage

### Enabling the Plugin

1. Open a document in KOReader
2. Go to the main menu
3. Navigate to "Multi-line TOC settings"
4. Toggle "Enable multi-line TOC" to enable the plugin
5. Restart the document to see changes

### Configuration Options

- **Enable multi-line TOC**: Master switch to enable/disable the plugin
- **Multi-line display**: Enable multi-line text display for TOC items
- **Maximum lines per item**: Set how many lines each TOC item can use (1-10)
- **Custom font size**: Override the default font size for TOC items
- **Font size value**: Set the custom font size (8-32 points)
- **Compact mode**: Reduce spacing between items for more content
- **Column layout**: Experimental multi-column display
- **Number of columns**: Set the number of columns (1-4)
- **Reset to defaults**: Restore all settings to default values

## How It Works

The plugin works by:

1. **Hooking into TOC Creation**: Intercepts the TOC menu creation process
2. **Modifying Display Parameters**: Changes the `single_line` parameter to `false` in the Menu widget
3. **Applying Custom Settings**: Adjusts font sizes, line limits, and layout parameters
4. **Forcing Refresh**: Updates the display to show the enhanced TOC

## Technical Details

- **Plugin Type**: Document-only plugin (only active when reading documents)
- **Settings Storage**: Uses LuaSettings to persist configuration
- **Hook Method**: Overrides the `onShowToc` method in ReaderToc module
- **Menu Integration**: Adds settings menu to main reader menu

## Compatibility

- **KOReader Version**: Compatible with recent KOReader versions
- **Document Types**: Works with all document types that support TOC
- **Platforms**: Works on all KOReader-supported platforms

## Troubleshooting

### Plugin Not Working

1. Ensure the plugin is enabled in settings
2. Restart the document after changing settings
3. Check that the plugin files are in the correct location

### Settings Not Saving

1. Verify write permissions to the settings directory
2. Check available disk space
3. Try resetting to defaults and reconfiguring

### Display Issues

1. Try adjusting the maximum lines setting
2. Experiment with different font sizes
3. Disable compact mode if items appear too cramped

## Development

### File Structure

```
multitoc.koplugin/
├── _meta.lua          # Plugin metadata
├── main.lua           # Main plugin code
└── README.md          # This documentation
```

### Key Components

- **MultiToc**: Main plugin class extending WidgetContainer
- **Settings Management**: LuaSettings-based configuration
- **TOC Hooking**: Method override for enhanced display
- **Menu Integration**: Settings interface

### Extending the Plugin

To add new features:

1. Add new settings to `default_settings`
2. Implement the feature in `enhanceTocDisplay`
3. Add menu items in `addToMainMenu`
4. Add corresponding dialog methods if needed

## License

This plugin is released under the same license as KOReader.

## Contributing

Contributions are welcome! Please:

1. Test your changes thoroughly
2. Follow the existing code style
3. Update documentation as needed
4. Submit pull requests with clear descriptions

## Changelog

### Version 1.0.0
- Initial release
- Multi-line TOC display
- Customizable font sizes
- Compact mode
- Basic column layout support
- Settings menu integration
