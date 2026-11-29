# v0.16.0 · 2026-09-26

## KOReader Plugin

Download `crossbill.koplugin.zip` and extract it to your KOReader plugins directory.

Readers already running the plugin can install this from the device:
**Crossbill → Check for Updates → Install**.

`crossbill.koplugin.zip.sig` is the Ed25519 signature the plugin
checks before installing anything. It is of no use when installing
by hand.


## What's Changed
* Create a book with a single EPUB upload by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/55


**Full Changelog**: https://github.com/Crossbill-App/koreader-plugin/compare/v0.15.1...v0.16.0

# v0.15.1 · 2026-09-22

## KOReader Plugin

Download `crossbill.koplugin.zip` and extract it to your KOReader plugins directory.

Readers already running the plugin can install this from the device:
**Crossbill → Check for Updates → Install**.

`crossbill.koplugin.zip.sig` is the Ed25519 signature the plugin
checks before installing anything. It is of no use when installing
by hand.


## What's Changed
* Count what the pull actually brought down by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/54


**Full Changelog**: https://github.com/Crossbill-App/koreader-plugin/compare/v0.15.0...v0.15.1

# v0.15.0 · 2026-09-06

## KOReader Plugin

Download `crossbill.koplugin.zip` and extract it to your KOReader plugins directory.

Readers already running the plugin can install this from the device:
**Crossbill → Check for Updates → Install**.

`crossbill.koplugin.zip.sig` is the Ed25519 signature the plugin
checks before installing anything. It is of no use when installing
by hand.


## What's Changed
* Keep the test build's meta out of the production plugin's way by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/44
* Post highlights and sessions to the server's sync endpoints by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/45
* Consolidate book identification hashes into BookIdentity module by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/46
* Simplify WiFi handling with Network.whenOnline by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/47
* Implement token refresh retry for 401 responses by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/48
* Extract session storage into a dependency-injected store by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/49
* Simplify: one return shape, raised refusal, split ui.lua, inline uploader, settings API by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/50
* Hygiene tier of the architecture audit by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/51


**Full Changelog**: https://github.com/Crossbill-App/koreader-plugin/compare/v0.14.0...v0.15.0

# v0.14.0 · 2026-08-23

## KOReader Plugin

Download `crossbill.koplugin.zip` and extract it to your KOReader plugins directory.

Readers already running the plugin can install this from the device:
**Crossbill → Check for Updates → Install**.

`crossbill.koplugin.zip.sig` is the Ed25519 signature the plugin
checks before installing anything. It is of no use when installing
by hand.


## What's Changed
* Let the reader install the update from the device by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/43


**Full Changelog**: https://github.com/Crossbill-App/koreader-plugin/compare/v0.13.0...v0.14.0

# v0.13.0 · 2026-08-23

<img width="400" alt="image" src="https://github.com/user-attachments/assets/42bc625c-750e-4ba1-8323-e0105215e308" />

## A big update. **Please update both Koreader plugin and Crossbill server!**

**Major change on how syncing with the server is done**. New plugin supports:
- Bidirectional sync between server and client
- Syncing of highlights and notes between multiple devices using Crossbill server as a master copy
- Deleting highlights on web ui deletes them on the devices
- Deleting highlights on device, only deletes them on devices. Highlights are kept on the server until deleted from web ui. 
- Plugin lets user to check their plugin version and possible updates.


Download `crossbill.koplugin.zip` and extract it to your KOReader plugins directory.


## What's Changed
* Skip page bookmarks when extracting highlights by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/29
* Add Makefile with install, lint and format targets by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/30
* Add busted unit testing setup with specs for pure-logic modules by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/31
* Run the checks as a pre-commit hook via prek by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/32
* Sync pushes then pulls highlights (server as master) by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/28
* Give the importer sole ownership of what it can import by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/34
* Remember the server highlights each book last applied by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/35
* Propagate highlights deleted on the device as removals by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/36
* Flag highlights made on this device with is_new by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/37
* Stay inactive on anything but an EPUB by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/38
* Stamp the highlight snapshot with the file that wrote it by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/39
* Send the plugin version to the server and handle its refusal by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/40
* Tell the reader which version they are running by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/41
* Tell the reader when a newer plugin has been published by @Tumetsu in https://github.com/Crossbill-App/koreader-plugin/pull/42


**Full Changelog**: https://github.com/Crossbill-App/koreader-plugin/compare/v0.10.2...v0.13.0
