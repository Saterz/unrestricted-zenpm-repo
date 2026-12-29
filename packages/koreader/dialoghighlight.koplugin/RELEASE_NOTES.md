# v2.7.0 · 2026-12-13

Install the attached dialoghighlight.koplugin.zip.

## What's Changed
* feat(speakers): use book-wide context to identify speakers and keep colors consistent https://github.com/leskaa/dialoghighlight.koplugin/pull/1
* fix(ci): restrict releases to PRs merged into main by the owner https://github.com/leskaa/dialoghighlight.koplugin/pull/2

**Full Changelog**: https://github.com/leskaa/dialoghighlight.koplugin/compare/v2.6.0...v2.7.0

# v2.6.0 · 2026-12-12

Highlight spoken dialogue automatically in reflowable books, including EPUBs. Choose from five pastels and three greys, adjust opacity, and read in light or night mode. Experimental Speaker Distinction uses nearby English dialogue cues to assign colors and falls back to your chosen tint when uncertain.

### Installation

1. Download **dialoghighlight.koplugin.zip** from Assets and extract it.
2. Copy the extracted **dialoghighlight.koplugin** folder into KOReader’s **plugins** directory.
3. Restart KOReader, open a book, and go to **Tools → More tools → Dialogue highlight**.

Speaker Distinction is off by default. Fixed-layout PDFs are unsupported.
