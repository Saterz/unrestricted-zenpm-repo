# v1.3.0 · 2026-11-25

Native rendering now follows the ARM Linux CPU and process ABI. The same ZIP works with soft-float ARM, hard-float ARM and AArch64 KOReader builds. On soft-float ARM, Toumo uses the NEON library when the kernel reports support and otherwise tries the generic library. If loading fails, it falls back to Lua.

Tested on a physical Kindle Paperwhite 3. In QEMU, the `kindle`, `kindlepw2`, `kindlehf`, `kobo` and `remarkable-aarch64` builds of KOReader Tategumi v2026.10.1 produced the same pixels as the Lua renderer. Android and desktop platforms outside these Linux ARM targets keep using the Lua renderer.

Download **toumo-v1.3.0.zip**, close KOReader, replace `plugins/toumo.koplugin/`, and reopen it. Your existing Toumo settings carry over.

# v1.2.0 · 2026-11-25

Toumo adds paper grain and faint impressions of neighboring EPUB pages to KOReader. This release uses the name **toumo** for the plugin directory, Lua modules and PW3 accelerator.

- Menus and plugin metadata follow KOReader’s interface language: English, Chinese (Simplified and Traditional), or Japanese. Other locales use English.
- The English README includes a single, captioned gallery of Chinese horizontal, Japanese vertical and English horizontal text rendered on a Paperwhite 3.
- Rendering, image-page support and single-frame composition have been regression-tested on the PW3 with KOReader Tategumi v2026.10.1.

**Install:** close KOReader, extract **toumo-v1.2.0.zip** into `koreader/plugins/`, then restart. The installed directory should be `plugins/toumo.koplugin/`. For a previous preview installation, remove its old plugin folder before starting KOReader.

[Screenshots](https://github.com/shxxyz/toumo#screenshots)
