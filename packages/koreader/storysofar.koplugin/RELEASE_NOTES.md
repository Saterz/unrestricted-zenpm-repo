# v0.1.0 · 2026-12-27

## What it does

- **Recap:** the story up to your page, in about 350 words.
- **X-Ray:** characters, places and terms. Hold a name on the page to look it up from the dictionary window.
- **Chapter notes:** a short note on each chapter, kept as you go.
- **Ask a question:** answered from your notes and the text you have read.
- **Series memory:** in book 3, a character's entry shows this book first, then what your notes said in books 2 and 1. Notes from later books are never shown in an earlier one.

## AI services

It now supports Gemini, Claude, OpenAI, DeepSeek, Mistral, Grok and OpenRouter, plus other OpenAI-compatible services or your own server. You need your own API key for one of them.

## Install

1. Download `storysofar.koplugin.zip` below and unzip it.
2. Copy the whole `storysofar.koplugin` folder into KOReader's `plugins` folder. On a Kobo that is `.adds/koreader/plugins/`.
3. Restart KOReader and open a book.
4. Go to **Tools > Story So Far > AI service**, pick a service and model, and type in your API key.

To avoid typing a long key on the device, paste it into `storysofar.koplugin/keys.lua` on a computer instead. Never share that file once it has a key in it.

## Tested on

One Kobo, KOReader v2026.07.2, with EPUBs and Gemini, using an earlier version. The choice of AI services, the key screen and the series guess in this version have only been tested off the device. Other devices, PDFs and services other than Gemini have not been tested on real hardware or with a real key. Scanned pages without text do not work. Reports are welcome in Issues; please include your device, KOReader version, and the `storysofar` lines from `crash.log`.

# main · 2026-12-27

Main release
