# Ask LLM for KOReader

Type a request on your Kindle, and a language model finds articles on the web, turns them into EPUBs and opens them in KOReader. It works with Claude, OpenAI, OpenRouter, Ollama and other services with an OpenAI-compatible API.

- "make an epub of anthropic's newest engineering post"
- "turn these into one book called Agent notes: \<url\> \<url\>"
- "get Pride and Prejudice from Standard Ebooks"
- "what's in my folder? delete the C compiler one"

This is an unofficial project. It isn't affiliated with KOReader or any of the services it connects to.

## What it does

- **Finds articles and books.** Describe what you want, or paste a link. You can also just ask a question.
- **Makes EPUBs from web pages**, with a table of contents, tables, code blocks and images converted for e-ink. Up to 30 articles can go into one book.
- **Reads X posts and X Articles** from their links.
- **Downloads ebooks** from direct links: EPUB, PDF, MOBI, AZW3, FB2, CBZ and DJVU, up to 150 MB. The model is told to use only free, legal copies.
- **Tidies its own folder.** It can list, rename and delete books in the `Ask LLM` folder inside your KOReader home folder, and nowhere else.

It doesn't know which book you're reading. To ask about a passage, try [Assistant](https://github.com/omer-faruq/assistant.koplugin) or [KOAssistant](https://github.com/zeeyado/koassistant.koplugin).

## Services

| Service | You need | Web search |
| --- | --- | --- |
| Claude (Anthropic) | An [API key](https://platform.claude.com/keys/api-keys) scoped to one workspace | Built in |
| OpenAI | An [API key](https://platform.openai.com) | Built in |
| [OpenRouter](https://openrouter.ai) (Gemini, DeepSeek and many more) | An API key | Built in |
| [Ollama](https://ollama.com) on your own computer | Its address on your network | With a [Tavily](https://tavily.com) key |
| Any other OpenAI-compatible service | Its address and a model name, and usually an API key | With a [Tavily](https://tavily.com) key |

Without web search, paste links or name a site the model can look through.

The model has to be good at calling tools. Small local models may pick the wrong tool or say they made a book when they didn't. With Ollama, also [raise the context length](https://docs.ollama.com/context-length), because the default can be too short for web pages.

## Install

You need a jailbroken Kindle with [KOReader](https://koreader.rocks).

1. Download `askllm.koplugin.zip` from [Releases](https://github.com/Bradsta/ask-llm-koreader/releases). The "Source code" downloads don't include the helper program the plugin needs.
2. Unzip it into `koreader/plugins/` on the Kindle, so you have `koreader/plugins/askllm.koplugin/main.lua`.
3. Restart KOReader, then open the top menu → 🔍 → **Ask LLM (articles & books)**. It asks which service to use and what it needs. You can also assign **Ask LLM** to a gesture.

To avoid typing a key on the Kindle, open Ask LLM once, connect over USB, and edit `koreader/askllm/settings.txt`. The file explains itself. Anything set on the Kindle is used instead of what's in the file.

The helper is built for 32-bit ARM Linux. It was made for a Kindle Paperwhite; other KOReader devices are untested.

## Cost and privacy

- **Requests are billed to your account with the service.** Chat subscriptions such as Claude Pro or ChatGPT Plus can't be used. After each request you see the approximate cost, or the number of tokens if the price isn't known. Set a spending limit with the service.
- **Your keys are stored unencrypted on the device.** Use keys made just for this, so you can revoke them if you lose the Kindle.
- **The service you choose receives** your requests, the pages the model reads, and the names of files in the `Ask LLM` folder when the model lists them. Searches go to that service too, or to Tavily.
- **Articles and books are downloaded directly by your device.** They can't come from addresses on your local network, so a web page can't trick the model into reading from your router or other devices.
- **X links are read through [FxTwitter](https://github.com/FxEmbed/FxEmbed)**, a third-party service, because X pages need JavaScript.

## Limits

- Pages behind a paywall or login, and pages that need JavaScript, usually can't be converted.
- The chat is forgotten when KOReader closes, after 15 idle minutes, or when you change the service or model.

## How it works

```
KOReader ── askllm.koplugin (Lua): menus, progress, results
    │  JSON over http://127.0.0.1:8726
askllm (Go): runs the tool loop, reads and converts pages, manages files
    │  HTTPS
The service you chose (and Tavily, if you use it)
```

The helper starts when you open Ask LLM and exits with KOReader or after 15 idle minutes. Its log is `koreader/askllm/helper.log`.

| Path | What |
| --- | --- |
| `askllm.koplugin/` | The KOReader plugin |
| `helper/agent/` | The tool loop, its tools, and one file per API style (`anthropic.go`, `responses.go`, `chat.go`) |
| `helper/articles/` | The web page to EPUB converter |
| `helper/cmd/askllm/` | The helper program |
| `helper/cmd/article2epub/` | The converter as a command-line tool |

## The converter on its own

The EPUB converter also runs on a computer, without a language model or an API key. You need [Go](https://go.dev/dl/):

```bash
cd helper
go run ./cmd/article2epub -out ~/Books https://paulgraham.com/greatwork.html
go run ./cmd/article2epub -out ~/Books -title "Reading list" <url> <url>
```

## Development

```bash
./build.sh                    # builds dist/askllm.koplugin.zip
./build.sh --mac              # also builds the helper for KOReader on an Apple silicon Mac
cd helper && go test ./...    # uses fake servers, so it costs nothing
```

To add a service that has one of these API styles, add an entry to `helper/agent/providers.go`.

To release, set `version` in `askllm.koplugin/_meta.lua`, then push a matching tag such as `v0.1.0`. GitHub Actions builds the zip and publishes it.

Built by Brad Guerrero with help from AI coding tools. [MIT licensed](LICENSE).
