# TXT TOC Extractor

A KOReader plugin that automatically extracts a table of contents (TOC) from plain text (TXT) files.

## Features

- **Auto-extract on open**: Silently generates the TOC every time a TXT document is opened. No persistent cache — regenerated fresh each time.
- **Two extraction modes** (remembered per-document):
  - **Strict pattern matching** (default): Recognizes `第X章/节/回/卷`, `X章` (e.g. `01章`), and `Chapter N` formats. Uses character-by-character UTF-8 matching to avoid false positives.
  - **Indent-based**: Uses leading spaces to determine hierarchy. A line is a heading only if the next non-empty line has exactly one more indent level; consecutive same-indent lines are treated as body text.
    - 0 spaces → Level 1
    - 4 spaces → Level 2
    - 8 spaces → Level 3 (max)
- **Custom regex**: User-defined regex patterns work as a secondary fallback (with chapter-keyword validation to prevent false positives).
- **Lazy position resolution**: TOC entry positions are resolved via crengine's native `findAllText()` only when you click an entry — keeping document opening fast.
- **Encoding support**: Handles UTF-8 (with/without BOM), GBK, and GB18030 (via iconv with a pure-Lua GBK lookup table fallback for platforms where iconv is unavailable).
- **Multi-level TOC**: Supports up to 3 depth levels with proper tree structure and depth clamping.
- **Logging**: Diagnostic logs written to `toc_extractor.log` in the plugin directory. Log is automatically cleared when a new document is opened.

## Installation

1. Download the latest `toc_extractor.koplugin.zip` from the [releases page](../../releases).
2. Extract the `toc_extractor.koplugin` folder into KOReader's `plugins/` directory:
   - Android: `/sdcard/koreader/plugins/`
3. Restart KOReader.

## Usage

### Menu

Open a TXT file, then go to **Settings (tool icon) → TXT TOC Extractor**:

| Menu item | Description |
|-----------|-------------|
| **Extract TOC** | Manually trigger extraction (shows progress and result count) |
| **Custom Regex** | Edit custom regex pattern (pipe `\|` separated alternatives) |
| **Indent-based extraction (4 spaces per indent)** | Toggle between strict and indent mode for the current document |
| **About** | Version, matching rules, and log path |

### Auto-extraction

When you open a TXT file, the plugin automatically extracts the TOC silently (no popup). The extracted TOC is available via KOReader's table of contents panel (bookmark icon in the top menu bar).

### Manual extraction

Use the **Extract TOC** menu item to manually trigger extraction. This shows a progress dialog and the result count.

### Jumping to a chapter

Click a TOC entry in the table of contents panel. The plugin resolves the exact position using crengine's native fulltext search (the same engine KOReader uses for its UI search) and jumps to the chapter. The result is cached, so subsequent clicks on the same entry are instant.

## Configuration

### Custom regex

The default pattern matches common Chinese and English chapter formats:

```
^\s*第[一二三四五六七八九十百千万零\d]+[章节回卷].*$|^\s*第\d+章.*$|^\s*\d+\s*[章节回卷].*$|^\s*Chapter\s+\d+.*$
```

You can override this with your own pattern in **Custom Regex**. The pattern is split on `|` into alternatives. Note that KOReader uses Lua patterns, which differ slightly from Perl regex (character classes `[]` match bytes, not UTF-8 characters — the built-in strict matcher avoids this by using character-by-character comparison).

### Extraction mode

The extraction mode (strict vs. indent-based) is saved per-document in the document's settings. The next time you open the same document, the same mode is used automatically.

## How it works

1. **Read**: The plugin reads the TXT file as binary, strips any BOM, and converts to UTF-8 (handling GBK/GB18030 via iconv or a pure-Lua lookup table).
2. **Scan**: The content is scanned line by line. In strict mode, each line is tested against the strict chapter matcher and custom regex patterns. In indent mode, the indent hierarchy is analyzed to identify headings.
3. **Build**: Matched titles are organized into a hierarchical TOC structure with depth levels.
4. **Inject**: The TOC is injected into KOReader by overriding `document:getToc()`.
5. **Jump (lazy)**: When a TOC entry is clicked, crengine's `findAllText()` locates the exact position and returns an xpointer, which KOReader uses to jump.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **No TOC found** | Try switching to indent mode if the document uses space-indented headings. Or add a custom regex pattern that matches your book's chapter format. |
| **Wrong entries matched** | Ensure your custom regex doesn't have `\s*` inside character classes `[]` (this causes byte-level false positives with Chinese text). The built-in strict matcher avoids this. |
| **TOC panel doesn't refresh** | If the TOC panel was already open when re-injecting, close and reopen the document for the panel to refresh (KOReader caches the TOC on document open). |
| **Jump doesn't land on exact chapter** | The lazy resolver uses crengine's native fulltext search. If a chapter title appears multiple times in the text (e.g. referenced in body text), the first occurrence is used. |
| **Check logs** | Open `toc_extractor.log` in the plugin directory for diagnostic information. |

## File Structure

```
toc_extractor.koplugin/
├── _meta.lua        # Plugin metadata
├── main.lua         # Core plugin logic
├── gbk_lookup.lua   # Pure Lua GBK→UTF-8 lookup table (fallback when iconv unavailable)
└── README.md        # This file
```

## License

AGPL v3 — same as KOReader. See [LICENSE](LICENSE) for details.
