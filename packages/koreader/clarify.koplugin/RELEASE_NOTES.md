# v1.0.0 · 2026-12-28

## Clarify v1.0.0 (`clarify.koplugin`)

A lightweight KOReader plugin that explains highlighted passages using the Gemini API directly from your e-reader (works with Google AI Studio's free tier or a paid key).

### Highlights
- **`Clarify` & `Phrasing` side by side:** Tap **Clarify** for what a passage means in context (book title, author, chapter, progress `%`, earlier story context, and surrounding text without spoilers), or **Phrasing** (auto-shown on short single-line selections `≤ 80` Latin/Cyrillic or `≤ 30` CJK/Hangul chars) to unpack *why* the author chose those words (idioms, collocations, four-character compounds, tone/register).
- **1-tap mode switch, follow-ups & native Save to Note:** Switch between **Clarify ↔ Phrasing** in 1 tap inside the popup, tap either follow-up chip or **Ask…** (up to 5 turns), and **Save** `[Clarify]` / `[Phrasing]` blocks side by side into KOReader's native EPUB/PDF highlight notes without overwriting manual notes.
- **9 output languages (`Book` + 8 languages):** 2-column quick picker for **Book (Auto), EN, VI, JA, ZH (Simplified), KO, FR, DE, RU** with a 12-entry session cache.
- **3-way one-time API key setup:** **Scan QR (Phone / PC)** over local Wi-Fi, **Type on device**, or edit `koreader/settings/clarify.lua` via USB/SSH.
- **Built for older e-ink Kindles:** Non-blocking forked HTTPS subprocess (`verify = "peer"`, TLS 1.2+), `7s` fast-fail + 1 automatic fresh-socket retry on stalled Wi-Fi wake or transient `503`, toggleable **Loading style: Card / Compact** (custom 1-bit pixel 3-star spark, `0.1s` completion flash), and a 4-row **Tools → Clarify** menu with live **API status** test.

### Installation
Download **`clarify.koplugin.zip`** below and unzip `clarify.koplugin/` into your KOReader `plugins/` folder (or install via **Storefront**).

### Verification
- Tested on **Kindle Paperwhite 3** (`KOReader v2026.03`).
- `62/62` automated LuaJIT 2.1 tests passing.
- `clarify.koplugin.zip` SHA-256: `B995598FE54B9C55A5C6F8D675E1146618C51057EA71F1BD98811FF6648EAD45` (`46,389 bytes`).
