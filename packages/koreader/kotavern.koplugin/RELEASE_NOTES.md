# v1.1.0 · 2026-12-25

# KOTavern 1.1.0

A larger update focused on reading, customization, SillyTavern compatibility, and making extensions a more capable part of KOTavern.

## Highlights

- **Book mode.** The action bar can now be collapsed to leave more room for reading. Internal book updates preserve the reading position and avoid flashing the main interface. Tap the cover preview to view it at full size and browse its pages.
- **Appearance.** Redesigned theme galleries and editors, previews rendered by the actual List and Book theme engines, improved built-in themes, and more consistent typography and navigation.
- **Context Inspector.** See how much context a conversation uses before sending a message, compare it with the configured context window, and inspect the last request and its prompt sources.
- **Impersonate.** Generate editable Persona replies with optional guidance and multiple alternatives. Review, edit, regenerate, or discard them before sending. The prompt is customizable through presets.
- **Character Studio (experimental).** Create and revise Character Cards and Personas through a conversation with an AI. Includes writing projects, editable prompt templates, proposal review, playtesting, and native Library integration.
- **Visual Novel (experimental).** An optional conversation mode with character sprites, expressions, backgrounds, dialogue choices, and support for group conversations. Import your own sprite packs using SillyTavern expression conventions.

## Extensions

- Expanded the experimental API v3 with native List sessions, Library actions, paged collections, custom interfaces over the Book, text readers, and richer input dialogs.
- Improved the extension manager with ZIP installation feedback, explicit update sources, and safer activation and cancellation behavior.
- Refined Memory, Translator, and the bundled provider extensions. Translations can be switched back to the original text without losing saved translations.
- Added developer documentation, a UI reference, SDK examples, and Lua language-server definitions.

## Fixes and improvements

- Better handling of long conversations, prompt ordering, context budgets, Lorebook entries, and imported SillyTavern data.
- Individual Persona export in SillyTavern-compatible JSON format.
- Fixed several data integrity issues involving saved messages, presets, Lorebooks, and backup restoration.
- Improved generation, regeneration, cancellation, and connection error handling.
- Restored horizontal paging gestures and improved small-screen layouts, native keyboard behavior, inverted-mode contrast, and translations across all supported languages.
- Reduced redundant storage reads and unnecessary redraws.
- Fixed version metadata used by external plugin managers.

## Known limits

- Visual Novel, Character Studio, and the extension and theme APIs remain experimental.
- Native Claude and Gemini providers and tool calling were tested against controlled endpoints; real-provider behavior may vary.
- Tested on KOReader desktop, both with and without ZenOS.

## Install

Download `kotavern.koplugin-1.1.0.zip` and extract it into KOReader's `plugins/` folder, keeping the folder named `kotavern.koplugin`. Existing installations can update from inside the plugin. Back up your data before updating.

Full changelog: https://github.com/akachiina/kotavern.koplugin/compare/v1.0.1...v1.1.0

# v1.0.1 · 2026-12-15

# KOTavern 1.0.1

A maintenance release focused on speed with long chats and big libraries, plus fixes found on a real Kindle.

## Highlights

- **Long chats open fast.** The List mode now measures only the messages around the screen instead of the whole history. A 3000-message chat that took seconds to appear now paints in a fraction of a second on a PC (about 6 s down to 0.08 s). Measured heights are still cached.
- **Remote images no longer freeze the screen.** Pictures in a chat download in the background, one request per address, and are cleaned up when you leave the page.
- **Less memory.** Card portraits and chat avatars come from small cached thumbnails instead of decoding the full card on every paint, and the full decode is freed right after the thumbnail is made.
- **Providers and connections.** A single grouped Providers picker (cloud / on your computer / other) that leads straight to the API key. Testing a connection now announces itself, stops by itself and says what to fix.
- **Cards.**
  - Card view lists every alternate greeting, numbered, with its size in tokens.
  - Viewing a card from its chat adds a "This chat" tab and a "Back to the chat" button.
- **Library.** Quick Replies moved to the Library, and Import there offers a file (card or chat, detected automatically) or a folder of cards. Data keeps storage, data folder and backup.

## Fixes

- **Card editor:** multi-line fields and alternate greetings opened as a single line with a broken "Clear" button. They now open as proper multi-line editors, and editing, adding and deleting greetings persists.
- **Lists:** previews in editors collapsed to "…" and now show the text. A long first message no longer pushes the greetings list off the screen.
- **Paging:** group headers no longer end a page alone, and a group that spans pages repeats its header. Swipe left for the next page and right for the previous one; the page counter and arrows update with it.
- **Card Summary** shows all its blocks on short screens, and landscape card actions are no longer cut off.
- **Margins:** editor lists and toolbar buttons line up with the rest of the app.
- **Settings:** Network, Data and Updates rows show a chevron when they open a page; an empty Status row is hidden. Portuguese strings in Updates were corrected.
- **Chat menu** and lorebook lookup read only the chat header (about 38 ms down to 0.02 ms on a 1500-message chat).

## Known limits

- The scrollbar of a long List-mode chat is approximate until the whole chat has been measured.
- Chats under the experimental Lua themes still measure every message.
- Speed numbers above were measured on a PC; the Kindle is several times slower, though the improvement is noticeable there.

## Install

Download `kotavern.koplugin-1.0.1.zip` and unzip it into KOReader's `plugins/` folder. The folder must stay named `kotavern.koplugin`. Existing installs can update from inside the plugin.

# v1.0.0 · 2026-12-11

# KOTavern 1.0.0

The first stable release. KOTavern is a SillyTavern-style AI chat client that runs inside KOReader, built for e-ink readers.

This release is a full overhaul: a new look, a new core, a real extension API and much closer SillyTavern compatibility.

## Highlights

- **New design.** A "tavern book" look with serif type, rules instead of boxes, and a bottom bar (Home, Chats, Library, Settings). Landscape gets a side rail and the chat beside its list.
- **Two chat modes.**
  - **Book:** the conversation opens in KOReader's reader, with an action bar and the full conversation menu over it.
  - **List:** a script-style page by default; balloons are a theme.
- **Themes.** Appearance has App, Chat and Book tabs with a live preview. Chat theme packages can add a background and message frames. SillyTavern chat themes can be imported.
- **Extensions (API v3).** There is a manager and a recovery mode for extensions that crash KOReader. Bundled extensions cover Memory, Translator, text completion, and the native Claude and Gemini APIs.
- **SillyTavern compatibility.** Included:
  - Card V3 fields, CharX import and alternate greetings as swipes.
  - Example dialogue and the card's system prompt.
  - Personas, group chats, variable macros, regex scripts and quick replies.
  - Lorebooks with regex keys, inclusion groups and recursion.
  - Chat branches and search inside a chat.
  - Function calling for extension tools, off by default and enabled per connection.
- **Pictures.** Attach an image to a message.
- **Reader integration.** Send a selected passage from a book to the last chat.

## Reliability and speed

- One generation path, with partial replies saved on suspend.
- Chats reopen much faster: measured message heights are cached.
- Emoji inside escaped JSON no longer turn into broken characters.
- Fixed: the Regex count always showed (0), and the theme editor opened the wrong look.
- Fixed: dark chat themes had unreadable italics and header icons.

## Known limits

- The first time a very long chat is opened it is still slow, because every message is measured once.
- The native Claude and Gemini providers and function calling were tested against fake servers, not the real APIs.
- Dense background patterns in themes may ghost on some e-ink screens.

## Install

Download `kotavern.koplugin-1.0.0.zip` and unzip it into KOReader's `plugins/` folder. The folder must stay named `kotavern.koplugin`. Existing installs can update from inside the plugin.

# v0.2.0 · 2026-12-04

**v0.2.0: Book mode, HTML chat rendering and customization** (110 commits since v0.1.1)

**Book mode**
- Chats can now open in KOReader's native reader, with page navigation and reading controls
- Write messages, continue or regenerate replies, use Quick Replies, and access message actions from the book
- Customize the book with themes, covers, speaker titles, spacing, and optional character and persona images
- Book mode is now the default; switch back under Settings > Appearance > Chat mode > List

**HTML rendering in chat**
- The List view now renders chat message bodies as HTML using MuPDF
- Supported model-generated HTML and Markdown are rendered with formatting such as bold, italics, lists, tables, and links
- Spoilers and expandable sections can be opened in the chat
- Model-provided HTML is restricted to a supported subset rather than executed as arbitrary HTML or scripts

**Chat themes**
- New theme manager for the List view, with import, export, duplication, and per-chat selection
- More options for fonts, backgrounds, avatars, message layout, and custom CSS

**Updates and languages**
- Background update checks and an improved What's New page for Stable and Commit channels
- Update notices after later package changes, once an installation baseline has been established
- Added German, French, Italian, Japanese, Korean, and Simplified Chinese

**Performance**
- Faster startup and character loading for larger libraries
- Improved scrolling and memory use in long chats
- Connection tests now run in the background

**Bug fixes**
- Fixed a crash when editing or deleting a saved Quick Reply
- Fixed an invalid Clear action that could crash the Author's Note and System Note dialogs
- Fixed nested menus returning the underlying page to the top instead of its previous position

**Known issue**
- The Compact and Minimal book themes currently hide some in-book action links, including per-message actions. Choose another theme or adjust those options in a custom theme to keep the links visible.

**Install**: download `kotavern.koplugin-0.2.0.zip` below, extract it into KOReader's `plugins` folder, and restart KOReader. Back up your KOTavern data before updating.

**Full changelog**: https://github.com/akachiina/kotavern.koplugin/compare/v0.1.1...v0.2.0

# v0.1.1 · 2026-10-10

**v0.1.1 — bug-fix release** (16 commits since v0.1.0)

**Cards & dashboard**
- Uniform slots: names align across any tags/meta/preview mix
- Fixed grid heights + two-row viewport cap: 6 cards fit with zero scroll, 7+ scroll at the same size (no more shrinking)
- Fixed double-gap exact-fit and scroll step double-count (phantom scroll/dead band)

**Taps & controls**
- List favorite tap works again (was shadowed by the row)
- Disabled rows/actions no longer tappable; toggle hit rect fixed
- Prompt-manager phantom kebab removed; sheet Cancel labeled correctly
- KtHTML overlay order fixed

**Dialogs**
- Chat composer + impersonate are real multiline (tall ~5-line box)
- Edit Prompt/Quick Reply: bounded input + role picker (long text exploded past the screen)
- Header close X removed (quit via kebab → Quit); every toolbar pill has an icon

**Install**: kotavern.koplugin-0.1.1.zip below → KOReader plugins folder.
