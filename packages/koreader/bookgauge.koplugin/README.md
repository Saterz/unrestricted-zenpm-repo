# BookGauge (`bookgauge.koplugin`)

<p>
  <img src="https://img.shields.io/badge/KOReader-Plugin-222?style=flat" height="20" alt="KOReader Plugin" />
  <img src="https://img.shields.io/badge/License-MIT-222?style=flat" height="20" alt="MIT License" />
  <img src="https://img.shields.io/badge/Platforms-Kobo%20%7C%20Kindle%20%7C%20PocketBook%20%7C%20Android-555?style=flat" height="20" alt="Platforms" />
  <img src="https://img.shields.io/badge/Browsing-Cached%20Offline-333?style=flat" height="20" alt="Cached Offline Browsing" />
</p>

A clean, modern **KOReader** plugin (appears in KOReader's menus as **Book Mood Browser**) to quickly gauge and pick your next book by **Genre**, **Effort to Read** (`1/5–5/5`), **Pace**, **Themes**, and **spoiler-free Mood** — designed for grayscale e-ink screens and compatible with **stock KOReader** as well as optional plugins like **SimpleUI** and **Bookshelf**.

> **Zero-Setup & Privacy:** **Tier 1** works out of the box with no accounts or internet required. **Tier 2** (Hardcover) and **Tier 3** (Bring Your Own AI key) are completely optional, never modify or upload your EPUB files (only title & author are queried), and cache all results locally for offline browsing.

## Visual Tour

![BookGauge Feature Slideshow](screenshots/showcase/bookgauge_tour.webp)

<details>
<summary><strong>View all 6 slides individually (full resolution)</strong></summary>

1. ![Hero Overview](screenshots/showcase/slide_01_hero.png)
2. ![Auto-Sorting Every Way](screenshots/showcase/slide_02_auto_sorting.png)
3. ![Filter, Mood Picker & Surprise Me](screenshots/showcase/slide_03_mood_picker_surprise.png)
4. ![Compare All 3 Tiers](screenshots/showcase/slide_04_three_tiers_same_books.png)
5. ![Native Collections & Compatibility](screenshots/showcase/slide_05_collections_and_compat.png)
6. ![Fast on E-Ink & 60-Second Install](screenshots/showcase/slide_06_scale_and_install.png)

</details>

---

## Features

* **Modern Borderless E-Ink UI:** Clean 2-column cover-strip grids for categories and full-width hairline-separated book rows (3 per page) with zero text clipping or cover-overlay clutter.
* **Dynamic Categorization & Customizable Tabs:** 1-tap top bar to browse by **Genres** (or **Collections** / **Topics**), **Series** (ordered `#1 → #2 → #3`), **Effort to Read** (`1/5–5/5`), **Pace**, **Authors**, **Length**, or **Currently Reading & Recent**. Pick your preferred tabs in **Tools → Book Mood Browser → Customize Tabs**; extra tabs automatically tuck into a **`More ▾`** menu so nothing clips on smaller screens.
* **Series Badges & Hold-to-Preview:** Every book card shows inline `[Series #N]` and `✓ Read` badges across all 3 modes. Long-press any book row for full details, **View Series (N)**, **Collections** (shared with native KOReader, SimpleUI, and Bookshelf), **Re-Sync Book**, or **Open Book**. Create or delete collections from **Tools → Book Mood Browser → Manage Collections**.
* **Unified Filter & Easy Paging:** Tap `Filter` (`Filter ✓` when unread-only is active) for the combined **Filter & Discover** popup (Hide Finished toggle + live-count `Status`, `Genre`, `Effort`, `Pace`, and `Length` selection popups + **Surprise Me!**), switch Grid/List with `Layout`, tap `X / Y` to jump to any page, or turn pages with swipes and hardware buttons. Extra footer buttons automatically tuck into **`⋯`** on smaller screens so nothing clips.
* **Smart Automatic & On-Demand Wi-Fi Sync:**
  * When Wi-Fi is already connected, **Auto-Sync New Books (When Online)** silently enriches up to 3 new books per open in the background.
  * When offline with unsynced books, BookGauge shows a 1-time **Enable Wi-Fi & Sync** prompt and a `Sync (N)` pill in the main footer.
  * For large libraries, tap `Sync (N)` or **Sync Metadata over Wi-Fi** for a live progress sync you can tap to pause and resume anytime.
* **Works With Any KOReader UI:**
  * **Stock KOReader:** Opens from **Top Menu → Tools → Book Mood Browser**, or bind **Book Mood Browser** in **Gesture Manager**.
  * **SimpleUI *(optional plugin)*:** Automatically registers a **Moods** Quick Action so you can pin it to your Bottom Bar or Quick Actions with 1 tap (no file patching).
  * **ZenOS *(optional plugin)*:** Includes a zero-patch **Use as ZenOS Library Button** toggle in **Tools → Book Mood Browser** so tapping ZenOS's Library tab opens BookGauge directly.
  * **Bookshelf *(optional plugin)*:** Bookshelf doesn't have a separate "Library" button (its wooden shelf *is* the home screen). Open BookGauge from Bookshelf's bottom-left **`☰` Start Menu → Tools → Book Mood Browser**, or pin **Book Mood Browser** in **Bookshelf Settings → Start menu** / **KOReader Gesture Manager**.

---

## 3-Tier Metadata Experience

| Tier | Setup Required | Top Bar Tabs | What Each Book Row Shows |
| :--- | :--- | :--- | :--- |
| **Tier 1: Zero-Setup** | None (works out of the box) | `Genres · Length · Authors · Reading` | Cover, Title/Author, Reading Time / Length bucket, Genre/Sub-Genre, topics & blurb |
| **Tier 2: Hardcover** | Free Hardcover.app token *(auto-detected or entered in-app)* + Wi-Fi Sync | `Genres · Pace · Moods · Authors · Reading` | Adds community-voted **Pace** and **Mood tags** |
| **Tier 3: Full AI** | Bring Your Own Gemini / OpenAI / Claude key *(auto-detected or entered in-app)* + Wi-Fi Sync | `Genres · Effort · Pace · Authors · Reading` | Adds **`Effort to Read: 1/5–5/5 (<reason>)`**, **3 Themes**, and a **plain-English, spoiler-free Mood** |

> **Prerequisite:** Keep KOReader's built-in **Cover Browser** plugin enabled (on by default in **Tools → More tools → Plugin management**) so covers and EPUB metadata load cleanly.

---

## Installation

1. Download **`bookgauge.koplugin.zip`** from [**GitHub Releases**](https://github.com/adityats2020/bookgauge.koplugin/releases) *(do not use GitHub's green "Code → Download ZIP" button, as that adds a branch suffix KOReader ignores)*.
2. Unzip it so you have a `bookgauge.koplugin` folder containing `main.lua` directly inside it (`bookgauge.koplugin/main.lua`).
3. Copy `bookgauge.koplugin` into your KOReader `plugins/` folder over USB:
   * **Kobo:** `<Kobo USB drive>/.adds/koreader/plugins/bookgauge.koplugin/` *(Note: `.adds` is hidden — press `Cmd+Shift+.` on Mac or enable **Hidden items** in Windows Explorer)*
   * **Kindle:** `<Kindle USB drive>/koreader/plugins/bookgauge.koplugin/` *(device path: `/mnt/us/koreader/plugins/bookgauge.koplugin/`)*
   * **PocketBook:** `<PocketBook USB drive>/applications/koreader/plugins/bookgauge.koplugin/`
   * **Android / Nook:** `Internal Storage/koreader/plugins/bookgauge.koplugin/` *(device path: `/sdcard/koreader/plugins/bookgauge.koplugin/`)*
4. Safely eject USB and **restart KOReader** (**Top Menu → Exit → Restart KOReader** — not just putting the device to sleep).
5. Make sure your books folder is set as **Home** in KOReader (in File Browser, long-press your books folder → **Set as Home**), since BookGauge scans your KOReader Home directory (`EPUB, KEPUB, MOBI, AZW3, PDF, FB2, CBZ, DJVU`).
6. Open it from **Top Menu** *(swipe down from top)* **→ Tools (wrench) → Book Mood Browser → Open Book Mood Browser**.

### Installation & Settings Screenshots

| Tools Menu Entry | Grouping (`Genre Source`) | Configure API Keys | Detected Credentials Status |
| :---: | :---: | :---: | :---: |
| ![Tools Menu](screenshots/install_tools_menu.png) | ![Genre Source](screenshots/settings_genre_source.png) | ![Configure API Keys](screenshots/settings_tokens.png) | ![Credentials Status](screenshots/credentials_status.png) |

---

## Grouping Your Library (`Genre Source`)

You **do not** need to manually organize folders or set up genres to use BookGauge. By default, BookGauge automatically builds **Genres & Sub-Genres** for every metadata mode:
* **Automatic (Book Tags & Synced Genres)** *(default — zero setup)*: Builds Genres (and Sub-Genres automatically when a genre has ≥6 books) from your active mode's data: EPUB/Calibre subject tags & BISAC paths (Standard), Hardcover community genres (Hardcover), or AI-classified `genre` + `subgenre` (AI-Enriched). Works out of the box on flat folders and Calibre `Author/Book` libraries.
* **Folders (Genre / Sub-Genre folders)** *(optional)*: Mirrors your existing `Genre/Sub-Genre/` folder tree if you already organize files that way.
* **Collections (SimpleUI / Bookshelf / KOReader)** *(optional)*: Uses your existing KOReader / SimpleUI / Bookshelf collections (`ReadCollection`) as the first tab (**Collections**). Falls back to **Genres** automatically if all collections are empty.

---

## Setting Up Optional API Keys & Wi-Fi Sync (Hardcover & AI)

### Already Using Hardcover, Bookshelf, or AI Assistant Plugins? (Zero Re-Entry)
> **Why isn't there a single KOReader "API Keys" screen?** KOReader itself has no built-in API key manager, so there is no official core location for tokens. Instead, the KOReader plugin ecosystem uses two de-facto standard plugin configs — plus a single shared `api_keys.lua` file — and **BookGauge automatically discovers all of them** so you don't have to paste keys into every plugin separately.

`bookgauge.koplugin` checks these locations in order:
1. **Plugin settings:** `koreader/settings/bookgauge.lua` *(only if entered manually in-app)*
2. **Single shared keys file:** `koreader/settings/api_keys.lua` *(copy from [`api_keys.example.lua`](api_keys.example.lua) — holds both Hardcover + AI keys in one file over USB, no e-ink typing)*
3. **Existing Hardcover plugins:** `plugins/hardcoverapp.koplugin/hardcover_config.lua` *(the same config reused by **Bookshelf** and **Rebind**)* or `settings/hardcoversync.lua`
4. **Existing AI Assistant plugin:** `plugins/assistant.koplugin/configuration.lua` or `settings/assistant.lua` *(if multiple AI providers have keys configured there, you can override which one BookGauge uses via **Set AI Provider & Key** or `api_keys.lua`)*

Tap **Tools → Book Mood Browser → Configure API Keys → Detected Credentials Status** to verify your keys and `Library Root`, then run **Sync Metadata over Wi-Fi**.

### Manual Setup: Hardcover Community (Free)
1. Create or sign in to a free account at [**Hardcover.app**](https://hardcover.app/).
2. Open [**Hardcover API Settings**](https://hardcover.app/account/api) and copy your personal API token.
3. In KOReader, open **Top Menu → Tools → Book Mood Browser → Configure API Keys → Set Hardcover Token** and paste your token *(or put it in `koreader/settings/api_keys.lua`)*.
4. Run **Sync Metadata over Wi-Fi** to fetch community-voted **Pace** and **Mood** tags.

### Manual Setup: AI-Enriched (Bring Your Own API Key)
1. Get an API key from your preferred provider:
   * **Google Gemini (free API tier available — recommended):** [**Google AI Studio — Get API Key**](https://aistudio.google.com/app/apikey)
   * **OpenAI:** [**OpenAI Platform — API Keys**](https://platform.openai.com/api-keys) *(requires API billing credits, separate from ChatGPT Plus)*
   * **Anthropic Claude:** [**Anthropic Console — API Keys**](https://console.anthropic.com/settings/keys) *(requires API billing credits, separate from Claude.ai Pro/Max)*
   * **Ollama (local / self-hosted, free):** [**Ollama**](https://ollama.com/) *(set `ai_provider = "ollama"` and `base_url` in `koreader/settings/api_keys.lua`)*
2. In KOReader, open **Top Menu → Tools → Book Mood Browser → Configure API Keys → Set AI Provider & Key**, enter your provider (`gemini`, `openai`, or `claude`) and key, and leave **Model (optional)** blank to use the provider default (`gemini-4-hydrogen`, `gpt-5.4-nano`, or `claude-haiku-5-5`, with automatic fallback if a model ID is retired).
3. Tap **Detected Credentials Status** to confirm `Metadata Mode: AI-Enriched`, then run **Sync Metadata over Wi-Fi** *(caches `Genre`, `Sub-Genre`, `Effort to Read`, `Themes`, and spoiler-free `Mood` locally without modifying EPUB files)*.

### Privacy & Token Storage
* **Plain-text local storage (KOReader standard):** Like built-in and community KOReader plugins (`cloudstorage`, `wallabag`, `assistant`, `hardcoverapp`), API keys entered in-app are saved locally in `koreader/settings/bookgauge.lua` (e-readers do not provide an OS keychain to LuaJIT).
* **Transport & logging safety:** All external requests use verified TLS (`https`), only book **title & author** are sent (never your EPUB files), keys are never written to `crash.log` or shown in error dialogs, and external `api_keys.lua` files are loaded in a sandboxed Lua environment that rejects bytecode.
* **Best practice:** Use a dedicated, spend-capped API key (e.g., $5/month limit) for cloud AI providers, or run **Ollama** locally with zero API key needed.

---

## Architecture & Docs

* See [SPEC.md](SPEC.md) for module architecture and metadata format details.
* See [CHANGELOG.md](CHANGELOG.md) for release notes.
* See [AGENTS.md](AGENTS.md) for contributor coding conventions.
