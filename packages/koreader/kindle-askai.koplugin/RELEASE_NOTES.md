# v1.0.0 · 2026-07-20

An AI reading companion that lives inside KOReader on a jailbroken Kindle.
Highlight a passage and ask about it, ask about the page you're looking at
(figures and tables included), or open a general chat. Powered by OpenRouter,
so you choose the model.

![screenshot](https://raw.githubusercontent.com/abhignan-rakshith/kindle-askai/main/assets/screenshot-chat.png)

## Install

1. Download `askai-v1.0.0.zip` below and unzip it.
2. Mount your Kindle over USB, then copy:
   - `askai.koplugin/` → `<Kindle>/koreader/plugins/`
   - `extensions/askai/` → `<Kindle>/extensions/`  *(optional KUAL launcher)*
3. Create `<Kindle>/koreader/settings/askai/config.json` — the folder won't
   exist yet, make it — containing:
   ```json
   { "openrouter_api_key": "sk-or-v1-YOUR-KEY-HERE" }
   ```
4. Eject, restart KOReader, and check **Tools → Ask AI**.

Then run **Settings → Test API key** first — it's free and tells you
immediately whether the key works.

Full instructions, including a jailbreak walkthrough if you need one, are in
the [README](https://github.com/abhignan-rakshith/kindle-askai#readme).

## Requires

A jailbroken Kindle with KOReader and (optionally) KUAL, plus an OpenRouter
account. Developed and tested on a Kindle 11th-gen, firmware 5.17.1.0.3
(Winterbreak).

## What's in it

- Highlight actions: Explain, Summarize, Translate, ELI5, Define in context
- Current-page vision chat via screenshot, for diagrams and tables
- Spoiler protection that keeps replies behind your reading position
- Tappable clarifying-question options instead of typing
- Saved chat history that survives restarts, with rename and delete
- Export any reply or whole chat as an HTML article readable in KOReader
- Searchable model picker with favorites, a fallback model, and per-reply
  token/cost display

**Note on your API key:** it is stored in plain text on the device. Use a
dedicated, spend-limited OpenRouter key.
