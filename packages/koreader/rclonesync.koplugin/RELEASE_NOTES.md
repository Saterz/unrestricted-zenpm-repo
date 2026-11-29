# v1.0.0 · 2026-11-26


First release.

- Syncs a local folder from any rclone remote, in the background, when Wi-Fi connects or on demand.
- Copy mode (never deletes) and mirror mode (deletes local files gone from the remote, with a safety check
  that refuses to mirror into a folder containing KOReader or its settings).
- Dry-run preview, last-sync log, and a setup check.
- Settings in the menu: source, destination, mode, auto-sync, exclude patterns, extra rclone flags.
- **Download rclone:** gets the official rclone v1.76.0 binary for the device from rclone.org, checks it
  against pinned SHA256 hashes, and keeps it in the settings folder, so plugin updates don't remove it.
- KOReader's `*.sdr` folders (reading progress, highlights) are excluded by default.
