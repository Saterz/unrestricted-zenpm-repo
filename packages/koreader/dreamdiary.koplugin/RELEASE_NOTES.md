# v0.1.0 · 2026-07-20

Dream Diary v0.1.0 is the first public release of a local, offline-first dream journal for KOReader.

## Highlights

- Capture-first editor with the dream body focused immediately.
- Dashboard, paginated history, detail view, editing, and confirmed deletion.
- Optional Title and Mood fields.
- Wake-up, sleep, or record date assignment with a configurable night boundary.
- English and Brazilian Portuguese interface.
- Optional PIN modes: Off, History only, and Full protection.
- Separate KOReader actions for the dashboard and immediate dream capture, including gesture and SimpleUI support.
- Local SQLite storage with no account, telemetry, or runtime network requests.

## Installation

Download `dreamdiary.koplugin-v0.1.0.zip`, extract it, and copy the resulting `dreamdiary.koplugin` directory into KOReader's `plugins` directory. Restart KOReader and open **Tools → Dream Diary**.

The PIN is an interface privacy barrier, not database encryption. Back up `dreamdiary.sqlite3` and `dreamdiary_settings.lua` with KOReader fully closed.

This release passed 63 automated KOReader tests and physical acceptance on the target Kindle Paperwhite. Other models remain unverified until tested.
