# v2.3.0 · 2026-12-14

Recaps in your book's language. Your API key, saved recaps and Book Memory are kept.

New
- Recaps, brief chapter summaries, Book Memory, This Chapter So Far and Page Range are written in the book's language, taken from the language recorded in the EPUB. If none is recorded, Gemini is asked to match the book's text.
- Settings → Recap Language can be set to Always English instead.
- Saved recaps keep the language they were written in; use Generate Again to redo one.
- English books are asked exactly as before. Menus and messages stay in English.

Compatibility and testing
Checked by the automated tests and one real Gemini request on a short German passage. This version has not yet been tried on a device; 2.2.0 was tested on a Kindle Paperwhite 4 running KOReader 2026.07.01.

Installation
Download the manual-install ZIP, extract it, and copy the complete chapter_summariser.koplugin folder into koreader/plugins/, replacing the old one (including its chapter_summariser subfolder). Restart KOReader.

AI and data handling
Requires the reader's own Google Gemini API key. Relevant book text and context are sent to Google's Gemini API for requested generations. See the repository README for privacy, data-handling, compatibility, and troubleshooting details.

# v2.2.0 · 2026-12-14

Chapter Summariser v2.2.0

Keep reading while your recap is made, plus tidier screens and reliability fixes. Your API key, saved recaps and Book Memory are kept.

New
- Recaps are made in the background (where curl is available, as on Kindle). Carry on reading; a "Recap ready" box offers Read now or Later, and Stop generating is in the plugin menu. This Chapter So Far and Page Range are not saved, so read them before closing KOReader.
- Previous chapter and Next chapter buttons on recaps. Next only reaches chapters you have finished.
- The chapter list opens at the chapter you are reading, and the other lists stay open so Back returns to them.
- Settings is a normal KOReader menu with a tick beside the chosen length.
- A recap needing more than 5 Gemini requests asks before starting.
- Story chapters are recapped with the same detailed instructions as other sections. Saved recaps are kept; use Generate Again to redo one.

Fixes
- Book Memory is no longer erased when a book file or its table of contents changes.
- Catching up Book Memory saves after each chapter, so stopping or a failure keeps the finished ones.
- The last chapter now ends before back pages such as About the Author and Acknowledgements.
- Brief chapter summaries are no longer garbled or cut off.

Compatibility and testing
Tested by the maintainer on a Kindle Paperwhite 4 running KOReader 2026.07.01. Other devices and KOReader versions have not been independently verified. Devices without curl show the cancellable progress screen instead of working in the background.

Installation
Download the manual-install ZIP, extract it, and copy the complete chapter_summariser.koplugin folder into koreader/plugins/, replacing the old one (including its chapter_summariser subfolder). Restart KOReader.

AI and data handling
Requires the reader's own Google Gemini API key. Relevant book text and context are sent to Google's Gemini API for requested generations. See the repository README for privacy, data-handling, compatibility, and troubleshooting details.

# v2.1.5 · 2026-12-10

Chapter Summariser v2.1.5

Adds Summarise Page Range: a detailed recap of exactly the pages you choose. Everything else is unchanged; your API key, saved recaps and Book Memory are kept.

New
- Summarise Page Range (menu and gesture). Enter a start and end page to get a detailed recap of just those pages, at your chosen summary length (Short, Standard or Extended). The boxes start filled in with the first page of your current chapter and the page you're on.
- Useful for books with very long chapters, or numbered sections that are not in the table of contents.
- Spoiler-safe: the end page can't be after the page you're on, so nothing unread is sent to Gemini.
- Temporary, like This Chapter So Far: nothing is saved. Existing Book Memory for earlier chapters is used as background only and is never changed.
- Long ranges are split and combined automatically, and use the automatic retry when Gemini is busy.

Compatibility and testing
Tested by the maintainer on a Kindle Paperwhite 4 running KOReader 2026.07.01. Other devices and KOReader versions have not been independently verified.

Installation
Download the manual-install ZIP, extract it, and copy the complete chapter_summariser.koplugin folder into koreader/plugins/, replacing the old one (including its chapter_summariser subfolder). Restart KOReader.

AI and data handling
Requires the reader's own Google Gemini API key. Relevant book text and context are sent to Google's Gemini API for requested generations. See the repository README for privacy, data-handling, compatibility, and troubleshooting details.

# v2.1.4 · 2026-11-30

Chapter Summariser v2.1.4

A reliability update: fixes, one small new option, and automatic retries when Gemini is busy. Menus, gestures, prompts and saved data are unchanged; your API key, saved recaps and Book Memory are kept.

Fixes
- "A Gemini operation is already in progress" no longer gets stuck after a request was started with Wi-Fi off or the Wi-Fi prompt declined.
- Better chapter detection. Books with numbered chapters under Parts, a single "book title" entry wrapping the table of contents, German chapter labels, or Parts-only tables of contents are now read correctly (checked against 152 real EPUBs). This fixes This Chapter So Far, Summarise Previous Chapter and the current-chapter marker on books such as Lonesome Dove.
- If the plugin can't place you in a chapter, the message now says how many chapters it found and the first one, so problems are easy to report.

New
- Delete Saved Summary: when you pick a chapter that already has a saved summary, you can now delete it (with confirmation). Book Memory is not affected.
- When Google replies that Gemini is busy ("spikes in demand", HTTP 500/502/503/504), the plugin waits and tries again up to three more times (10, 30 and 60 seconds). Busy replies are not processed by Google, so this costs nothing extra. Timeouts and quota errors are still never retried.

Under the hood
- The code is split into focused files inside a new chapter_summariser/ subfolder, and the repository now includes a test suite (not part of the install zip).

Compatibility and testing
Tested by the maintainer on a Kindle Paperwhite 4 running KOReader 2026.07.01. Other devices and KOReader versions have not been independently verified.

Installation
Download the manual-install ZIP, extract it, and copy the complete chapter_summariser.koplugin folder into koreader/plugins/, replacing the old one. The folder now contains a chapter_summariser subfolder, which must be copied too. Restart KOReader.

AI and data handling
Requires the reader's own Google Gemini API key. Relevant book text and context are sent to Google's Gemini API for requested generations. See the repository README for privacy, data-handling, compatibility, and troubleshooting details.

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
