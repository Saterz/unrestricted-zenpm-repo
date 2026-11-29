# v1.2.2 · 2026-11-16

# Focus Reader v1.2.2

Corrected stable release built from the matching source commit.

Includes the intended Beta 5 experimental paragraph Reading Window
adjustment, plus the Toggle Focus Reader gesture/shortcut action.

The previous v1.2.1 and v1.2.1-beta.5 installation ZIPs
inadvertently contained Beta 4-era plugin code.

Install the attached ZIP's focusreader.koplugin folder into
KOReader's plugins directory and restart KOReader.

The paragraph-rendering improvement remains experimental on
physical Kindle/Kobo devices. Some display artifacts may persist.

# v1.2.1 · 2026-11-16

> **Packaging correction:** This release ZIP contains
> earlier Beta 4-era plugin code rather than the intended
> Beta 5 changes. Please install the corrected stable
> [v1.2.2 release](https://github.com/tvventykeys/focusreader.koplugin/releases/tag/v1.2.2).

# Focus Reader v1.2.1

Stable release based on v1.2.1-beta.5.

Includes Focus Reader's highlighting, Spotlight, Freeform,
paragraph navigation, reading preferences and shortcut support
as packaged in Beta 5.

The installable ZIP is identical to the Beta 5 ZIP.

Install by extracting focusreader.koplugin into KOReader's
plugins directory, then restarting KOReader.

Known limitations: compatibility varies by device, document
format and KOReader version. Not all hardware/PaperDots
acceptance checks have been independently verified.

# v1.2.0 · 2026-11-14

# 🎉 Focus Reader v1.2.0 — Custom Backgrounds & Better Focus

A major feature update for Focus Reader, the free, offline reading-focus plugin for KOReader!

Designed to make reading more comfortable, customizable, and distraction-free.

## ✨ What's New

- 🖼️ **Custom Spotlight Backgrounds** — Choose your own images from KOReader's screensavers folder to personalize your reading experience.
- 🌓 **Black or White Image Backgrounds** — Transparent PNGs display beautifully against either background while preserving the original artwork.
<p align="center">
<img width="350" alt="Reader_Kindred - Octavia Butler epub_p44_2026-11-14_073500" src="https://github.com/user-attachments/assets/0468ced6-1046-4081-a760-f40ad202aabe" />
<img width="350" alt="Reader_Kindred - Octavia Butler epub_p43_2026-11-14_073616" src="https://github.com/user-attachments/assets/5bbbafb5-e91a-4bd4-bbe8-e53296e41cc8" />
</p>
- 📖 **Reading Window & Reading Guide** — Focus on 1–5 lines at a time, with your choice of solid masks or custom images.
- 🔤 **Word-by-Word Focus** — Navigate one word at a time without text-to-speech, with improved handling of punctuation and contractions.
- 🖍️ **Color Highlighting** — Choose from six gentle highlighting colors.
- ✏️ **EPUB & PDF Underlining** — Underline-only highlighting and additional PDF highlighting options where supported.
- 🛡️ **Improved PDF Safety** — Better handling of missing text positions, reflow, rotation, and pages containing diagrams.
- 🎮 **Page-Turner Support** — Use your regular KOReader page buttons or compatible Bluetooth clickers.

## 📥 Installation

1. Download `Focus-Reader-v1.2.0-koplugin.zip` from the Assets section below.
2. Extract the ZIP.
3. Copy `focusreader.koplugin` into your KOReader `plugins` folder.
4. Restart KOReader.
5. Open a book and select **Tools → Focus Reader**.

## 🎨 Custom Backgrounds + Free Sample PNG

Love the illustrated background in the screenshots? 🖼️

I've included the exact transparent PNG I'm using as a free, optional download!

**📥 How to install it on Kobo:**

1. Download `Focus-Reader-Sample-Background.png` from the **Assets** section below.
2. Connect your Kobo to your computer using USB.
3. Open your Kobo's storage and navigate to:

   `.adds/koreader/screensavers/`

   💡 **Can't see `.adds`?** It's a hidden folder. On Windows, enable **File Explorer → View → Show → Hidden items**.
4. Copy the PNG into the `screensavers` folder. Create the folder if necessary.
5. Safely eject your Kobo.
6. Open a book in KOReader, go to **Tools → Focus Reader → Spotlight Focus**, and select your custom image.
7. Choose **Image background color → Black or White**.

✨ **Make it your own!** The included image is optional. You can use your own transparent PNGs or other compatible images.

*This changes Focus Reader's Spotlight background, not your Kobo's actual sleep screensaver.*

## ✅ Tested

- Custom backgrounds verified on **Kobo Libra Colour**.
- Automated Lua regression tests passed.
- Kindle Scribe PDF compatibility testing is still ongoing.
- Scanned PDFs without selectable text are not supported.

## ❤️ Thank You!

A huge thank you to everyone on Reddit who has been testing Focus Reader, reporting bugs, and suggesting features. Your feedback helped shape this release!

**Free • Open Source • Offline • No Tracking**

Enjoy reading! 📚

# v1.1.0 · 2026-11-14

New PDF support, EPUB/PDF underline highlighting, improved word-by-word navigation, and optional white Spotlight masks.
[Focus-Reader-v1.1.0-koplugin.zip](https://github.com/user-attachments/files/34844332/Focus-Reader-v1.1.0-koplugin.zip)

# v1.0.1 · 2026-11-09

KOReader plugin called **Focus Reader** for anyone who finds it difficult to concentrate on a full page of text or keep their place while reading.

It has two reading modes:

- **Highlight Focus:** A gentle colored highlight that follows your reading position, with six colors and 1–5 focused lines.
- **Spotlight Focus:** Black out everything except your reading window, or use a reading guide that gradually reveals the page from top to bottom.

It works with KOReader's regular page-turn buttons and compatible Bluetooth page-turn clickers.

It's completely offline, free, open source, and doesn't require accounts or subscriptions.

I've been testing it on my Kobo Libra Colour. Other devices haven't been verified yet, and there can still be brief color transitions depending on the e-ink display.
