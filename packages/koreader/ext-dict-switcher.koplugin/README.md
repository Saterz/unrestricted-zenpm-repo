# External Dictionary Switcher Plugin for KOReader

[简体中文](ReadMe.zh-CN.md)

## Features

This plugin adds an "External Dict" button to KOReader's dictionary popup, allowing you to directly look up words in external dictionaries without manually toggling settings.

![Screenshot](Screenshot.png)

## Installation

1. Download or clone this plugin to KOReader's plugins directory
2. Restart KOReader
3. Open the dictionary popup, and you'll see the new "External Dict" button

## Usage

1. Select a word while reading to open the dictionary lookup window
2. Click the "External Dict" button, and the plugin will temporarily enable external dictionary lookup and perform the query
3. After the query is complete, the plugin will automatically restore the original settings
4. The plugin will show a success notification

## Layout

The "External Dict" button will appear as a separate row in the dictionary popup, located above the "Wikipedia | Search | Close" row.

## How to Modify Button Text

To modify the button text, edit the `main.lua` file in the plugin directory:

1. Open `ext_dict_switcher.koplugin/main.lua` file
2. Find the following code section (around line 89):
   ```lua
   local ext_dict_button = {
       id = "external_dict_lookup",
       text = "External Dict",  -- This is the button text
       callback = function()
           -- Callback function code...
       end
   }
   ```
3. Change `"External Dict"` to your desired text, for example `"External Dictionary"`
4. Save the file and restart KOReader

## Working Principle

1. The plugin registers an action during initialization and adds external dictionary lookup functionality to the `ReaderDictionary` class
2. When the dictionary popup is created, the plugin adds an "External Dict" button to the popup
3. When the button is clicked, the plugin:
   - Gets the currently queried word from the dictionary popup
   - Temporarily enables external dictionary lookup
   - Performs the lookup using the external dictionary
   - Restores the original settings after completion
   - Shows a success notification

## Notes

- The plugin requires KOReader to support external dictionary functionality
- Please ensure that external dictionaries are correctly configured in KOReader's settings
- The plugin will temporarily modify the `external_dict_lookup` setting during operation, but will restore the original value after completion

## Version History

- v1.0: Initial version,实现了在词典弹窗中添加外部词典查询按钮的功能

## License

MIT License