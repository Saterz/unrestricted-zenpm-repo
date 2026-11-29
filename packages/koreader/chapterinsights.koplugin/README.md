# Chapter Insights (KOReader plugin)

Summarize the current chapter or ask questions about it using any
OpenAI-compatible chat-completions API (OpenAI, OpenRouter, a local LLM, etc.).

## Install

Copy this folder to your KOReader `plugins/` directory:

```
koreader/plugins/chapterinsights.koplugin/
```

## Configure

Credentials and endpoints live in `providers.lua`; `config.lua` just picks
which provider to use. Copy both templates:

```
cp providers.lua.example providers.lua
cp config.lua.example config.lua
```

`providers.lua` holds one entry per provider:

```lua
return {
    openai = {
        api_key = "...",
        base_url = "https://api.openai.com/v1/chat/completions",
        model = "gpt-4o-mini",
    },
    openrouter = {
        api_key = "...",
        base_url = "https://openrouter.ai/api/v1/chat/completions",
        model = "meta-llama/llama-3.3-70b-instruct",
    },
}
```

`config.lua` selects one of them and holds shared tuning:

```lua
return {
    provider = "openai",
    temperature = 0.7,
    max_tokens = 500,
}
```

Both `config.lua` and `providers.lua` are git-ignored so your API keys are
never committed. Any OpenAI-compatible endpoint works — add it to
`providers.lua` and point `provider` at it.

## Usage

Open a book, then use the menu: **Tools → Chapter Insights**

- **Summarize Current Chapter** — extracts the current chapter (via the table
  of contents) and returns a concise summary.
- **Ask Question About Current Chapter** — ask a free-form question answered
  from the chapter's text.

A table of contents is required to detect chapter boundaries.

## Roadmap

- In-app settings menu to choose the LLM provider.
- Add / manage providers directly on the device.
