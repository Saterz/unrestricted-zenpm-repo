# v1.2.17 · 2026-12-11

Words you delete from KOReader's Vocabulary builder now stay deleted.

Before, a deleted word came back on the next pull, because the cloud copy kept every word it had ever seen. A deletion is now synced as its own record, so the word is removed on your other devices too (and from MoonSync's word notes). Adding the word again later brings it back. The first sync after updating only records which words you have, so deletions count from then on.

Also: Syncest now clears away leftovers of interrupted statistics uploads (`stats.json.syncest-*.tmp` and `.tmp.bak`) and `stats.json.corrupt-*` copies from older versions. It does this during a stats upload while it holds the lock, so it never touches a file another device is uploading.

# v1.2.16 · 2026-11-27

Syncs each book's X-Ray analysis between devices, so a book only has to be processed once.

When the X-Ray plugin is installed, Syncest pulls the open book's analysis (characters, locations, terms, timeline, author) when you open it, and pushes it when you close the book if X-Ray changed it. The copy analysed furthest into the book wins; a less-analysed copy never replaces a more-analysed one, and empty placeholders are never pushed.

X-Ray stores page numbers, and pages differ between devices, so each page number travels as a position in the book's text and is converted to the receiving device's own pages. X-Ray's spoiler protection stays accurate on every device.

Also: Push/Pull X-Ray in the book menu and as gestures, X-Ray in Push all/Pull all, and sync-setting and notification toggles. Everything is hidden when X-Ray isn't installed.

Validated live: Neuromancer analysed on a phone appeared on a Boox Go 7 on book open, with page numbers converted to the Boox's layout.

# v1.2.15 · 2026-11-13

Fixes manual and chapter pushes sometimes stalling on Android.

Before every sync, Syncest checked that it was online by looking up a hostname on KOReader's main thread. Behind a slow resolver (such as a VPN's) that could freeze reading for seconds, so manual pushes lagged and a chapter push looked like it waited for the next page turn. Syncest now only checks that a network is connected (Wi-Fi, mobile data or Ethernet); the background request still reports a failure if the network isn't usable.

Also: the Silverfish pet is pushed only when it changes, silently, instead of on every pause.

# v1.2.14 · 2026-11-12

Fixes Silverfish sync not updating the pet you see.

Syncest looked the Silverfish plugin up by the wrong name, so a pulled pet was written to the save file while Silverfish kept showing its old pet, and would later have saved the old pet back over it. A pulled pet is now applied to the running plugin, and Syncest never writes the save file behind it.

Validated live: a pet pushed from a phone was pulled onto a Boox Go 7 and shown there with its name and progress.

# v1.2.13 · 2026-11-12

Syncs the Silverfish reading pet between devices when the Silverfish plugin is installed.

- The pet is stored as `silverfish.json`. The most-fed copy wins: later generation, then more letters eaten; between two different pets with equal progress the older one wins, so a fresh egg on a new device never replaces an existing pet.
- A push that finds a more-fed pet on the server adopts it instead of overwriting it.
- Pushes on book close and sleep; pulls on app open and wake (at most every two minutes).
- Manual Push/Pull Silverfish now, dispatcher actions, Push all/Pull all support, sync-setting toggles, and a notification toggle. None of it appears when Silverfish is not installed.

Validated with Lua syntax checks, unit tests of the most-fed rule, and a clean plugin load on device. A live cross-device sync has not been verified yet.
