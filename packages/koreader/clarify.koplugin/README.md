# Clarify (`clarify.koplugin`)

[![Release](https://img.shields.io/github/v/release/luowng/clarify.koplugin?style=flat-square&color=222222)](https://github.com/luowng/clarify.koplugin/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-555555?style=flat-square)](./LICENSE)

A lightweight KOReader plugin that explains highlighted passages using the Gemini API directly from your e-reader (works with Google AI Studio's free tier or a paid key).

I built this because I kept pausing on dense sentences, idioms, and cultural references while reading on my Kindle Paperwhite 3 where a regular dictionary isn't enough—and full chat plugins felt too heavy for a 512 MB Kindle. Highlight a passage, tap **Clarify**, and get a short plain-text explanation right over the page.

<p align="center">
  <img src="./docs/screenshots/hero-preview.png" alt="UI mockup of Clarify v1.0.0 screens in KOReader" width="880"><br>
  <sub><i>UI mockup of Clarify v1.0.0 (not camera photos), using real outputs captured on Kindle Paperwhite 3.</i></sub>
</p>

---

## What It Does

- **Two complementary actions (`Clarify` & `Phrasing`):** Tap **Clarify** for what a passage means in the story/argument, or **Phrasing** (shown right beside **Clarify** on short single-line selections `≤ 80` Latin/Cyrillic or `≤ 30` CJK/Hangul chars, auto-hidden on longer paragraphs) for *why* the author chose those exact words—collocations, idioms, four-character compounds, and tone/register in context. Switch between them with 1 tap inside the popup (`Clarify` ↔ `Phrasing`, cached separately; longer selections keep `Close`, and popups always close via top-right `×` or tapping outside).
- **Book & paragraph context:** Sends the book title, author, chapter, reading progress `%`, and surrounding text (`~1,200` chars before / `~150` after for Latin & Cyrillic; `~450` before / `~60` after for Japanese, Chinese, and Korean; tight sentence-bounded `after` on PDF when mid-sentence) so Gemini understands references and partial expressions without spoiling later paragraphs.
- **Follow-ups & 1-tap Save:** The popup includes 2 follow-up chips, an **Ask…** box (up to 5 turns), and a **Save** button that attaches notes directly to KOReader's native highlight notes (EPUB and PDF, saving `[Clarify]` and `[Phrasing]` side by side without overwriting your manual notes).
- **9 output languages:** Defaults to the book's language (`Book`), with a 2-column **Lang** picker for **Book + EN / VI / JA / ZH (Simplified) / KO / FR / DE / RU** and a 12-entry per-mode/language cache in memory.
- **Built for older Kindles:** Runs HTTPS in a background subprocess with a `7s` fast-fail + 1 automatic fresh-socket retry on stalled Wi-Fi wake or transient `503`, toggleable **Card / Compact** loading indicator (1-bit pixel spark, zero extra font assets), live **API status** test in **Tools → Clarify**, and 4 pure-Lua files (`keysetup.lua` is lazy-loaded only during QR setup). Verified on **Kindle Paperwhite 3** (`KOReader v2026.03`).

---

## `Clarify` vs `Phrasing` — Output Example

Both actions work on the same highlight, but answer two different questions:

- **`Clarify` (*What does this mean here?*)** — explains the story context, references, and stakes up to your current page without spoiling later chapters.
- **`Phrasing` (*Why is it worded like this?*)** — assumes you understand the basic meaning and unpacks word choice, tone/register, and what would be lost if the author had phrased it more plainly (also great for idioms, collocations, and foreign-language expressions).

Real output on **`"It doesn't matter. It's all the same."`** from Cixin Liu's *The Dark Forest* *(late-book spoiler warning for that novel)*:

| Mode | Real output (`gemini-flash-lite-latest` on PW3) | Follow-up chips |
| :--- | :--- | :--- |
| **Clarify** | Zhang Beihai realizes he and his crew are about to be destroyed by the attacking ship Blue Space in the mutually assured annihilation of the doomsday battle. Having hesitated for a crucial final second due to lingering human warmth, he accepts his fate with serene detachment, knowing that humanity's survival seed is already sailing onward in Bronze Age, making individual death ultimately meaningless. | `Natural Selection destructio…` · `Blue Space attack` |
| **Phrasing** | These words constitute a deliberate, fatalistic surrender of the self, stripping away the complex geopolitical and survivalist weight of the preceding two centuries. By repeating the demonstrative pronoun *all*, the author signals a total collapse of distinction between the mission, his failure, and his life itself. Using 'It doesn't matter' instead of a more descriptive apology or explanation rejects the logic of war entirely. Without this stark simplicity, the scene would lose its chilling sense of finality, replacing a profound moment of human resignation with mere tactical frustration, which would fail to capture the character's sudden, devastating release from duty. | `vs It is irrelevant` · `the word all` |

---

## Installation

> [!IMPORTANT]
> Download **`clarify.koplugin.zip`** from the [Latest Release](https://github.com/luowng/clarify.koplugin/releases/latest) (or install from **Storefront**). Do not use GitHub's **Code → Download ZIP** button—it adds a `-main` wrapper folder that KOReader won't load.
>
> **Upgrading from `askreader.koplugin`?** Delete `koreader/plugins/askreader.koplugin/` first. Clarify migrates your existing `koreader/settings/askreader.lua` (and API key) into `clarify.lua` automatically on first launch.

### 1. Get a Gemini API Key
1. Sign in at [Google AI Studio](https://aistudio.google.com/) (the free tier works with no credit card needed, or use a paid key).
2. Click **Get API key** → **Create API key** and copy the key (`AIza...`).

### 2. Copy `clarify.koplugin` to Your E-Reader
Unzip [`clarify.koplugin.zip`](./clarify.koplugin.zip) into your device's KOReader `plugins/` folder:

| Device | KOReader Plugins Directory |
| :--- | :--- |
| **Kindle** (USB / SSH) | `koreader/plugins/` (`/mnt/us/koreader/plugins/`) |
| **Kobo** | `.adds/koreader/plugins/` |
| **Android** | `/sdcard/koreader/plugins/` |
| **PocketBook** | `applications/koreader/plugins/` |
| **Linux / macOS** | `~/.config/koreader/plugins/` |

Resulting layout:
```text
koreader/plugins/clarify.koplugin/
├── _meta.lua
├── main.lua
├── gemini.lua
└── keysetup.lua
```

### 3. Restart KOReader & Set Your API Key Once (3 Ways)
Restart KOReader so it creates `koreader/settings/clarify.lua` (preserved across plugin updates), then enter your key once using whichever method is easiest:

- **Option A — Scan QR on Phone or Open Short URL on PC (Same Wi-Fi):**
  Open **Tools → Clarify → Set API key… → Scan QR (Phone / PC)** (or just tap **Clarify** on a highlight before setting a key). Scan the QR on your phone—or open the printed LAN URL (`http://<ip>:8091/<6-char>`) on a PC browser on the same Wi-Fi—paste your key, and hit **Save**. The temporary local server shuts down right away (auto-expires after 3 minutes and removes its temporary Kindle `iptables` rule).
- **Option B — Type on Device:**
  Pick **Type on device** in the setup prompt or under **Tools → Clarify → Set API key…**—handy if your Wi-Fi has AP/Client Isolation enabled.
- **Option C — USB / SSH (`clarify.lua`):**
  Plug into a computer and edit the settings file for your device:

| Device | `clarify.lua` Settings File Path |
| :--- | :--- |
| **Kindle** (USB / SSH) | `koreader/settings/clarify.lua` (`/mnt/us/koreader/settings/clarify.lua`) |
| **Kobo** | `.adds/koreader/settings/clarify.lua` |
| **Android** | `/sdcard/koreader/settings/clarify.lua` |
| **PocketBook** | `applications/koreader/settings/clarify.lua` |
| **Linux / macOS** | `~/.config/koreader/settings/clarify.lua` |

```lua
return {
    ["api_key"] = "PASTE_YOUR_GOOGLE_AI_STUDIO_KEY_HERE",
    ["model"] = "gemini-flash-lite-latest",
    ["fallback_model"] = "",
    ["output_language"] = "auto",
    ["loading_style"] = "card",
}
```

Changes to `clarify.lua` take effect on the next **Clarify** / **Retry** without restarting KOReader.

---

## Configuration

| Key | Default | Description |
| :--- | :--- | :--- |
| `api_key` | `"PASTE_YOUR_GOOGLE_AI_STUDIO_KEY_HERE"` | Your Google AI Studio key. Sent only in the `x-goog-api-key` HTTPS header and redacted from logs and errors. |
| `model` | `"gemini-flash-lite-latest"` | Tracks the latest Gemini Flash-Lite release automatically. You can pin a specific model ID here anytime. |
| `fallback_model` | `""` *(disabled)* | Optional backup model tried once if the primary times out (10s) or returns `429` / `404` / `503`. Empty by default—the card shows a **Retry** button after any failure. |
| `output_language` | `"auto"` | `"auto"` (book language), `"English"`, `"Vietnamese"`, `"Japanese"`, `"Chinese"` (Simplified), `"Korean"`, `"French"`, `"German"`, or `"Russian"`. |
| `loading_style` | `"card"` | `"card"` (3-step pills with progressive 3-star cluster) or `"compact"` (minimal rounded pill holding only the 3 progressive 1-bit stars: 3 hollow → 2 hollow → 1 hollow → all filled). Toggleable in **Tools → Clarify → Loading style**. |
| `disable_thinking` | `true` *(implicit)* | Minimizes hidden reasoning tokens (`thinkingLevel = "minimal"` for Gemini 3.x / `*-latest`, `thinkingBudget = 0` for Gemini 2.5) so they don't eat into the answer budget. Set `false` to omit `thinkingConfig`. |

---

## Usage

1. Highlight a word, phrase, or passage and tap **Clarify** (meaning in context) or **Phrasing** (available on short phrases for expression/wording nuance).
2. Tap outside the loading indicator at any time to cancel and restore Wi-Fi; if a request fails, tap **Retry** (or **Set API key…** on HTTP `401`/`403`) right on the card.
3. In the popup, tap either follow-up chip, **Ask…**, **Save**, **Lang**, or switch directly between **Clarify ↔ Phrasing** on short selections; close via top-right **×** or tapping outside.
4. Check your setup anytime under **Tools → Clarify → API status** (tap to run a quick live test and return straight to the menu).

---

## Common Issues

| Issue | Fix |
| :--- | :--- |
| **HTTP `401` / `403` (API key rejected)** | Tap **Set API key…** right on the error card to re-enter your Google AI Studio key, or verify there are no extra quotes or spaces in `clarify.lua`. |
| **HTTP `429` (rate limit reached)** | Per-minute or daily API quota was hit. Wait a minute (RPM) or check your usage in Google AI Studio. |
| **HTTP `503` or timeout** | Gemini is briefly busy or Wi-Fi is weak—tap **Retry** on the card. |
| **QR setup page won't open on phone/PC** | Make sure both devices are on the same Wi-Fi without AP/Client Isolation (a phone hotspot works), or use **Type on device** / USB instead. |
| **TLS verification failed** | Check that your e-reader's date and time are accurate and `koreader/data/ca-bundle.crt` exists. |

---

## Privacy & Security

- Your API key is stored locally in `koreader/settings/clarify.lua` and sent directly to `generativelanguage.googleapis.com` over HTTPS (`verify = "peer"`, TLS 1.2+, redirects disabled)—there is no third-party proxy server.
- **Free-Tier API notice:** Requests made with an unpaid Google AI Studio API key fall under Google's **Unpaid Services** terms, which allow Google to use prompts and responses (including highlighted excerpts and book/chapter metadata) to improve its products. Don't use a free-tier key on private or confidential documents.

---

## Development & Testing

```bash
# Syntax check + 62 automated LuaJIT 2.1 tests
luajit -bl clarify.koplugin/_meta.lua >/dev/null \
  && luajit -bl clarify.koplugin/gemini.lua >/dev/null \
  && luajit -bl clarify.koplugin/main.lua >/dev/null \
  && luajit -bl clarify.koplugin/keysetup.lua >/dev/null \
  && luajit tests/run_tests.lua

# Repackage release zip
rm -f clarify.koplugin.zip && zip -r clarify.koplugin.zip clarify.koplugin -x '*.DS_Store'
```

Optional local PW3 browser simulator: `GEMINI_API_KEY="YOUR_KEY" python3 simulator/server.py` (then open `http://127.0.0.1:8765`).

---

## License

[MIT License](./LICENSE)
