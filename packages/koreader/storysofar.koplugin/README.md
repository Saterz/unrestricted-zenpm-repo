# Story So Far for KOReader

![Character list, a character across three books, and a recap](images/0-hero.png)

A small, simple recap and X-Ray plugin. It reads only the part of the book you have read, then gives you a recap and a list of characters, places and terms. I made it for my own reading and am sharing it in case it suits someone else.

**Want more features?** Look at [X-Ray](https://github.com/ultimatejimmy/koreader-xray-plugin), [KOAssistant](https://github.com/zeeyado/koassistant.koplugin) or [Assistant](https://github.com/omer-faruq/assistant.koplugin) first. They are more mature and do more. See [Similar plugins](#similar-plugins).

## What it does

- **Recap:** the story up to your page, in about 350 words.
- **X-Ray:** characters, places and terms. Hold a name on the page to look it up from the dictionary window.
- **Chapter notes:** a short note on each chapter, kept as you go.
- **Ask a question:** answered from your notes and the text you have read.
- **Series memory:** in book 3, a character's entry shows this book first, then what your notes said in books 2 and 1. Notes from later books are never shown in an earlier one.

## What it looks like

| Characters across a series | Recap | Character list |
|---|---|---|
| ![The Scarecrow's entry, with notes from three books](images/1-series-xray.png) | ![Recap of the story so far](images/5-recap.png) | ![List of characters](images/2-characters.png) |

| Hold a name | Tap X-Ray | Cost shown first |
|---|---|---|
| ![Dictionary window with an X-Ray button](images/3-hold-a-name.png) | ![Dorothy's entry, with notes from two books](images/3b-x-ray-card.png) | ![Update window with a rough cost](images/4-cost-first.png) |

*These are simulated screens, not device screenshots. They are drawn at Kobo Clara Colour size with KOReader's fonts and icons. The example notes were written for this page, and are about L. Frank Baum's public-domain Oz books. They contain spoilers for the first three.*

## About spoilers

The plugin sends only text up to your current page, and tells the model not to use outside knowledge. A model can still slip, so treat this as a strong precaution and not a guarantee.

## What leaves your device

When you confirm an update, the new text you have read since the last one is sent to the AI service you chose. Asking a question sends your question, your notes and recent text. Nothing is sent until you start one of these. Check your provider's terms on how it handles that text.

Notes and keys are stored on your device. A key typed on the device is saved, unencrypted, in `koreader/settings/storysofar_keys.lua`. Don't share that file.

## Install

1. Download `storysofar.koplugin.zip` from the Releases page and unzip it.
2. Copy the whole `storysofar.koplugin` folder into KOReader's `plugins` folder. On a Kobo that is `.adds/koreader/plugins/`.
3. Restart KOReader and open a book.
4. Go to **Tools > Story So Far > AI service**, pick a service and model, and type in your API key.

To avoid typing a long key on the device, paste it into `storysofar.koplugin/keys.lua` on a computer instead. Never share that file once it has a key in it.

## AI services

You need your own API key for one of these:

| Service | Models listed | Get a key |
|---|---|---|
| Google Gemini | 3.8 Flash, 3.5 Flash-Lite | [aistudio.google.com](https://aistudio.google.com/) |
| Anthropic Claude | Opus 5.6, Sonnet 5.6, Haiku 5.5 | [platform.claude.com](https://platform.claude.com/) |
| OpenAI | GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna | [platform.openai.com](https://platform.openai.com/) |
| DeepSeek | DeepSeek Flash | [platform.deepseek.com](https://platform.deepseek.com/) |
| Mistral | Large 4, 5 Flash | [console.mistral.ai](https://console.mistral.ai/) |
| xAI | Grok 4.7 | [console.x.ai](https://console.x.ai/) |
| OpenRouter | Type any model name | [openrouter.ai](https://openrouter.ai/) |
| Other service or own server | Type any model name | Anything that uses the OpenAI chat format, such as Groq, Together, Ollama or LM Studio |

**Other model** lets you type a newer model's name without waiting for an update.

A chat subscription such as ChatGPT Plus or Claude Pro is usually separate from an API key, which is billed by use.

For your own server, use an address ending in `/v1`. Plain `http://` only works for a computer on your own network. A reply that takes longer than five minutes is given up on, so slow local models may struggle.

With Claude Opus and Sonnet, if a safety filter stops a request, Anthropic may finish it with another Claude model.

## Use

Open a book, then **Tools > Story So Far**. The first time, it asks which series the book is in and fills in a guess. Correct it, or choose **Not a series**.

Before each update it shows a rough cost. The menu shows a rough price for a whole novel of a million characters, from about $0.05 to $1.92 depending on the model. More frequent updates cost more. Prices were checked in December 2026 and do change, so check your provider. For a model you typed in yourself, the plugin can't know the price and says so.

**Update once more on the last page of a book**, so the next one in the series gets the full story.

For books you read before installing this, you can write your own background in `series.lua`. There is an example inside.

## Tested on

One Kobo, KOReader v2026.07.2, with EPUBs and Gemini, using an earlier version. The choice of AI services, the key screen and the series guess in this version have only been tested off the device. Other devices, PDFs and services other than Gemini have not been tested on real hardware or with a real key. Scanned pages without text do not work. Reports are welcome in Issues; please include your device, KOReader version, and the `storysofar` lines from `crash.log`.

## Similar plugins

These came first, and all three offer spoiler-limited X-Rays and recaps:

- **[X-Ray](https://github.com/ultimatejimmy/koreader-xray-plugin)** by ultimatejimmy: the closest to this one. It also carries notes over from earlier books in a series, can update by itself as you read, and has easier API key setup.
- **[KOAssistant](https://github.com/zeeyado/koassistant.koplugin)** by zeeyado: X-Rays that are shared across a series, plus chat, quizzes and much more.
- **[Assistant](https://github.com/omer-faruq/assistant.koplugin)** by omer-faruq: a broad AI helper with translation, dictionary and custom prompts.

The case for this one is that it's small: two main code files, few settings, and nothing sent until you confirm.

## Credits and licence

Written with the help of Claude. Licensed under [AGPL-3.0](LICENSE), like KOReader. Not affiliated with KOReader or any of the AI services.
