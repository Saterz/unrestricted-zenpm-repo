# v0.1.0-rc.1 · 2026-11-09

Test release of the merged UX/UI overhaul, built from main at da94f2a4ff55a4d8dfe757a0c00377b883f4f9c2.

## What's new

- Custom card and board action panels with a distinct primary action and compact secondary controls.
- Unified draft-based editor for title, multiline notes, labels and checklist, with discard protection and one-step undo.
- Active-filter strip with Clear, separate card metadata and label badges, and card creation on every page.
- Black-and-white text, outlines and controls for e-ink readability.
- Improved Bookshelf module layout and typography.
- Hold and release opens card actions; hold and slide continues to move cards.

## Install on KOReader

1. Download **kanban.koplugin.zip** below (not GitHub's source-code archives).
2. Close KOReader, extract the ZIP, and replace the `kanban.koplugin` folder inside KOReader's `plugins` directory.
3. Restart KOReader and open **Tools → Kanban board → Open board**.

The ZIP contains the installable plugin folder directly. Existing board data lives separately in KOReader's settings directory.

## Validation

Real KOReader widget checks pass in portrait and landscape, including editing, keyboard layout, rotation, saving/cancelling, filtering, dragging and undo. Standalone Bookshelf and GitHub transport checks pass. The archive contents were compared byte-for-byte with the tagged commit and ZIP integrity was checked; a SHA-256 checksum is attached.

This is a prerelease for physical-device testing. The full `busted` suite and X11 smoke harness were not run in this environment. Device refresh behavior and touch ergonomics still need e-reader validation.

# v0.0.0 · 2026-11-08
