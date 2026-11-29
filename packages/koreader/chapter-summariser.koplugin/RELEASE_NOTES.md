# v2.0.0 · 2026-11-04

Chapter Summariser v2.0.0

Chapter Summariser 2.0 brings together the latest tested improvements to chapter recaps, navigation, settings, and source fidelity.
Highlights
- Current chapter indicator: The chapter picker shows the chapter currently being read and marks it in the list.
- Summarise Previous Chapter: A main-menu shortcut and assignable gesture open an existing saved recap or generate the previous chapter when no valid recap exists.
- Settings submenu: The Gemini API key and detailed summary-length preference are grouped under Settings.
- Three recap lengths: Short (125–175 words), Standard (250–300 words), and Extended (400–450 words), with Standard selected by default.
- More source-grounded recaps: Stronger instructions check names, locations, dates, quantities, event order, cause-and-effect, and uncertainty against the supplied chapter text.
- Better long-chapter consolidation: Section notes and final consolidation are instructed not to guess when details conflict.
- Duplicate chapter labels: EPUB chapters with repeated display labels remain distinct internally; internal sequence indexes are not presented to Gemini as chapter numbers.
Preserved behaviour
- Chronological, spoiler-safe Book Memory processing.
- This Chapter So Far remains temporary and is not saved as a permanent chapter recap.
- Existing gesture actions, saved recap formats, and local API-key/settings storage are preserved.
- The summary-length preference affects detailed chapter recaps only; it does not alter Book Memory notes, Brief Chapter Summary, or This Chapter So Far.
Compatibility and testing
Tested by the maintainer on a Kindle Paperwhite 4 running KOReader 2026.07.01. Other devices and KOReader versions have not been independently verified.

Installation
Download the manual-install ZIP, extract it, and copy the complete chapter_summariser.koplugin folder into koreader/plugins/. Restart KOReader.
AI and data handling
Requires the reader's own Google Gemini API key. Relevant book text and context are sent to Google's Gemini API for requested generations. See the repository README for privacy, data-handling, compatibility, and troubleshooting details.

# v1.1.5 · 2026-11-03

## Chapter Summariser v1.1.5 - First Public Release

The first public release of Chapter Summariser for KOReader.

### Features
- Generate and save individual chapter summaries.
- Build spoiler-safe chronological Book Memory.
- Browse saved summaries using Brief Chapter Summary.
- Track progress using Chapter Progress List.
- Generate temporary summaries with This Chapter So Far.
- Assign convenient KOReader gesture shortcuts.

### AI model
Google Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`).

### Compatibility
Tested on KOReader 2026.07.01 running on a Kindle Paperwhite 4.

Other devices and versions have not yet been independently verified.

See the README for installation instructions, API setup and privacy information.
