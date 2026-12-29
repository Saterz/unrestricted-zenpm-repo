# v1.0.0 · 2026-12-08

First release of **Story So Far (AI Recap)**, a KOReader user patch for the [X-Ray plugin](https://github.com/ultimatejimmy/xray.koplugin). It adds a spoiler-free AI recap of the story up to your current page, without changing any of the plugin's files.

### Installation
1. Download **`2-xray-story-so-far.lua`** below. The ZIP has the same file plus the README files and the license.
2. Copy it to `koreader/patches/` (Kobo: `.adds/koreader/patches/`, PocketBook: `applications/koreader/patches/`).
3. Restart KOReader. *Story So Far (AI Recap)* now appears in the X-Ray menu, right after *Images & Maps*.

### What's included
- **Story So Far (AI Recap)** in the X-Ray menu. It is built from the X-Ray timeline for the chapters you have finished plus the text you read most recently, with strict anti-spoiler rules.
- **Offer after a break:** on by default, after 3 days away. A one-time message says so and links to the setting.
- **Settings:** recap length (short, medium, detailed) and the break offer (never, or after 1, 3, 7 or 14 days).
- **20 languages:** the menus and dialogs, and recaps written in your X-Ray output language.
- **Safety:** the patch turns itself off if the X-Ray plugin changes in an incompatible way, and stays inactive if the plugin gets its own recap.

### Compatibility
- **Tested with:** X-Ray 26.12.5-beta, and checked weekly against the plugin's latest code.
- **Requires:** a KOReader version with `userpatch.registerPatchPluginFunc`.

Not an official part of the X-Ray plugin. MIT License.

**SHA-256**
```
8e2bd549dde95c7e87bab02b4e39e6296323a07b3661dba2f25763d95739e881  2-xray-story-so-far.lua
a4a303b6dca73d61bd3a5015f8596c16ea9074f363b076302c122af9ab48f19b  xray-story-so-far-v1.0.0.zip
```
