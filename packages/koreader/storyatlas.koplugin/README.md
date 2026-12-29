# Story Atlas for KOReader

An early Kobo EPUB plugin for exploring people, places and changing relationships. Open **Tools → Story Atlas → Explore story so far**, select a name, then tap a linked name to move through the constellation. Tap the centre for the history and source passages. Squares mark places and circles mark people.

## Install

Download the repository ZIP from GitHub, extract it, and rename the folder containing main.lua to **storyatlas.koplugin**. Copy that folder to **.adds/koreader/plugins/** on your Kobo. Restart KOReader and open a reflowable EPUB.

## Build on the Kobo using X-Ray

1. Install and enable [ultimatejimmy’s X-Ray plugin](https://github.com/ultimatejimmy/xray.koplugin).
2. In Story Atlas choose **Link AI from phone or computer**. This opens X-Ray’s own provider menu. Choose **Set Key from Phone / PC** and follow its QR setup on your phone. If you already configured X-Ray, skip this step.
3. Choose **Build or resume with X-Ray**. The book text goes to the primary or fallback AI provider configured in X-Ray. API charges may apply. Each request can briefly hold up the reader.
4. Keep the book open while it builds. Closing it pauses after the current request. A checkpoint is saved beside the EPUB after each successful section. Reopen the menu to resume. Browsing the saved atlas works offline.

The integration calls the installed plugin’s provider menu and request helper. X-Ray handles its own setup service and credentials. These are upstream Lua interfaces and could change with X-Ray updates.

## Desktop alternative

Choose **Prepare book for atlas builder** and copy the resulting .atlas-source.json to your computer. Set OPENAI_API_KEY in your environment, then run:

    python3 tools/build_atlas.py "Book.epub.atlas-source.json" --send-to-openai

Copy Book.epub.atlas.json back beside the matching EPUB. One request per non-empty exported page. Rerun against the same export to resume. The source export contains book text and can be deleted after the build.

## Reading position

Facts unlock at the end of their source section. The default cut-off is the start of the current page. **Explore including this page** extends it to the end of that page. Going backwards hides later entries again. On-device sections cover up to three rendered pages, so a new fact can appear a few pages after its first mention. Source jumps take you to the start of that section. AI summaries can make mistakes even when an actual supporting phrase was found.

## Development

Run the reveal tests from the repository root with lua tests/atlas.lua. Test on a spare copy of a short EPUB before starting a long book. Physical Kobo testing and a live provider run are pending. Recent pages shows sections revealed during the last five completed pages. This chapter uses the current EPUB contents heading. Both filter by the end of each saved section, including when a section straddles the start of the range.

## Explore the map

Choose **Explore recent pages**, **Explore this chapter** or **Explore story so far**. Use **People only** or **Places only** to narrow the list. Selecting a name still shows all its connections inside the chosen reading range. The large ring marks your selection. Tap another marker to follow its connection, or tap the centre to open its card.

The map legend also filters connections. Tap **People** (circle), **Places** (square) or **Terms** (diamond) to toggle any combination. Counts refer to the selected entry’s connections in the current reading range. The centre stays in place while you filter. The overview fits up to 24 connections. Tap **+** to magnify up to 2.25× and see relationship labels. Drag the enlarged map to move around. Tap **−** to step back or **Fit** to recentre the overview. Larger casts use **Previous** and **Next** in groups of 24. **Card** opens the selected entry’s reading-range history. Newly built atlases can include named groups, objects and concepts as terms. Older atlases keep their existing entries.

Tap **Light mode** or **Dark mode** at the top right of the constellation to switch its appearance. The map starts in dark mode and remembers your choice across books. Switching keeps your current zoom, position and filters. Reader menus and cards use KOReader’s own appearance.

The directory has a top row of People, Places and Terms toggles. Tap the column control to switch between two and three columns. Colour mode uses amber, teal and pink backgrounds keyed to the three buttons and omits written type labels. Both layout preferences are remembered.

In Floating Dictionary’s small selection menu settings, enable Story Atlas under Other plugins (free one of the five slots if needed). In an EPUB, select a complete name and tap Story Atlas to open the map centred on that entry, showing connections revealed before the current page.

To assign a reader gesture, open an EPUB, open Gesture manager, choose Long-press on corner, pick a corner and select Story Atlas in the reader actions. Enable corner holds if ignored. The action opens Story so far, or the selected entry’s map when text is selected.

For an existing atlas, turn past the passage you want included, then choose **Tools → Story Atlas → Review relationships so far**. X-Ray checks older indexed sections up to the start of that page. Each checked section is saved before continuing, and previously reviewed sections are skipped. Provider charges may apply.
