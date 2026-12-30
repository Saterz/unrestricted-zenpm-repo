# AI Lookup

A KOReader plugin that explains selected text while you read. It sends the selection, along with the surrounding passage and the book's title, author, and chapter, to an AI model. The model replies with a short explanation of the text's meaning or significance, which appears in a popup.

Supported providers: OpenRouter, OpenCode, OpenCode Go, llama.cpp, and Ollama.

<p align="center">
  <img src="./assets/overview.png" alt="Screenshots of AI Lookup: a popup result about a searched term" width="300">
</p>

## Installation

1. Download the plugin from the [releases page](https://github.com/chandujr/ailookup.koplugin/releases)
2. Copy the `ailookup.koplugin` folder into KOReader's `plugins` directory
3. Optionally, add the text file with the provider's API key inside `ailookup.koplugin` (check [Configuration](#configuration))
4. Restart KOReader

## Usage

1. Select a word or passage in a book
2. Choose **AI Lookup** from the highlight menu or the dictionary popup

## Configuration

Access the **AI Lookup** menu from the `Search` button in the top menu to choose a provider, model, endpoint, and temperature.

API keys can be added in one of two ways:

- Create a plain text file inside `ailookup.koplugin` folder that contains only the key. The file name must match the provider:

  | Provider | File name |
  | --- | --- |
  | OpenRouter | `openrouter.txt` |
  | OpenCode | `opencode.txt` |
  | OpenCode Go | `opencode_go.txt` |
  | llama.cpp | `llamacpp.txt` |
  | Ollama | `ollama.txt` |

  On first start, or when you choose **Reload API keys from text files**, the plugin imports the key and deletes the file.
- Enter the key under **API Key** in the plugin's menu.

Settings are saved to `ailookup_settings.lua` in KOReader's settings folder.

## Support Me

If you find this plugin helpful, please consider supporting me:

<table style="border:none;text-align: center">
  <tr>
    <td><a href='https://ko-fi.com/N4N61MYBBT' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi5.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a></td>
  </tr>
  <tr>
    <td><img src="assets/qr-code.png" width="150"/></td>
  </tr>
</table>

## License
AGPL-3.0