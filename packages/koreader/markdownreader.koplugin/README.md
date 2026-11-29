# Markdown Reader Plugin for KOReader

![Lua](https://img.shields.io/badge/Lua-5.1%20%7C%205.5%20%7C%20LuaJIT-blue?logo=lua)
![KOReader](https://img.shields.io/badge/KOReader-Plugin-green)
![Status](https://img.shields.io/badge/Status-Stable-brightgreen)

KOReader plugin that intercepts `.md` note file opens and renders formatted HTML documents with LaTeX math typesetting for Crengine.

## Architecture & Rendering Pipeline

When a `.md` file is selected in KOReader's file manager, the plugin processes the document through a four-stage pipeline:

```text
Source Markdown (.md)
       │
       ▼
1. LaTeX Extraction & Tokenization (`markdown_interceptor.lua`)
   - Replaces inline (`$...$`) and display (`$$...$$`, `\[...\]`) math with unique placeholder tokens.
   - Preserves fenced code blocks, tilde blocks, and inline code spans.
       │
       ▼
2. Markdown Parsing (`luamd`)
   - Translates tokenized Markdown into HTML structure (headings, tables, lists, formatting).
       │
       ▼
3. Math Typesetting & Substitution (`math_renderer.lua`)
   - Routes extracted formulas to active math backend.
   - Substitutes rendered output (HTML markup or SVG image tags) back into HTML placeholders.
       │
       ▼
4. Reader Engine Display (`crengine`)
   - Writes generated document to `.rendered/<filename>.html` and opens via Crengine.
```

## Math Backends

1. **Pure-Lua Backend (`math_backend_lua.lua`)**
   - Default, zero-dependency backend.
   - Translates standard LaTeX math symbols, Greek characters, superscripts/subscripts, fractions, matrices, and environments into Unicode text and CSS-styled HTML tables.
   - Unsupported or complex constructs fall back safely to monospace LaTeX source without failing document rendering.

2. **Native MicroTeX Backend (`math_backend_microtex.lua` / `libmicrotex.so`)**
   - High-fidelity LaTeX math typesetting engine based on MicroTeX (cLaTeXMath).
   - Generates vector SVG markup parsed and rendered directly by Crengine's embedded **NanoSVG** engine.
   - Cross-compiled for Kobo Libra 2 (ARMv7-A 32-bit hard-float, glibc 2.19) using `zig c++` with `-Wl,-z,nodelete` and `kobo.ld` linker script (see [`docs/REPORT.md`](../../docs/REPORT.md) and [`docs/adr/0001-zig-cross-compilation-for-kobo-glibc.md`](../../docs/adr/0001-zig-cross-compilation-for-kobo-glibc.md)).

## File & Cache Layout

- **Rendered HTML**: Saved in a hidden `.rendered/` directory adjacent to each source `.md` file (e.g. `notes/algebra/.rendered/calculus.md.html`).
- **Math SVG Graphics**: Generated SVG formula files are cached in `<datadir>/markdownreader/math/` keyed by formula content hash.
- **Cleanup Tool**: Access **Tools → Markdown Reader → Delete generated files** to remove all generated HTML files, math SVGs, and legacy cache artifacts recorded in the plugin's file registry.

## Installation

1. Copy `markdownreader.koplugin` to the KOReader plugins directory:
   ```bash
   cp -r markdownreader.koplugin /mnt/kobo/.adds/koreader/plugins/
   ```
2. Restart KOReader.
3. Enable the plugin via **Tools → Plugin management**.

