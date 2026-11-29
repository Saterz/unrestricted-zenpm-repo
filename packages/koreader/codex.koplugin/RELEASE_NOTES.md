# v1.0.12 · 2026-08-01

**Full Changelog**: https://github.com/lolwierd/codex.koplugin/compare/v1.0.11...v1.0.12

# v1.0.11 · 2026-08-01

**Full Changelog**: https://github.com/lolwierd/codex.koplugin/compare/v1.0.10...v1.0.11

# v1.0.10 · 2026-08-01

**Full Changelog**: https://github.com/lolwierd/codex.koplugin/compare/v1.0.9...v1.0.10

# v1.0.9 · 2026-08-01

**Full Changelog**: https://github.com/lolwierd/codex.koplugin/compare/v1.0.8...v1.0.9

# v1.0.8 · 2026-06-15

Fix unsupported reasoning effort errors.

- Replaces the invalid `minimal` option with the backend-supported `none` value.
- Automatically migrates devices that previously saved `minimal` to `none`.
- Normalizes unknown stale reasoning settings to the safe `medium` default.
- Updates the documented supported range.

Lua compilation and release ZIP integrity checks pass.
