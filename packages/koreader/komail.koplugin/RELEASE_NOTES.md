# v1.0.1 · 2026-12-06

KOMail v1.0.1 is a license and metadata release. There are no functional code
changes.

## License

KOMail is now distributed under the **GNU General Public License v3.0 only**
(`GPL-3.0-only`).

Copyright (C) 2026 Guaderxx. See [LICENSE](https://github.com/Guaderxx/komail.koplugin/blob/main/LICENSE).

## Changes

- Added the full `LICENSE` text and copyright notice.
- Added license information to the English and Chinese documentation.
- Bumped the plugin version to `1.0.1`.
- Updated documentation and release package.

## Install

Download `komail.koplugin-v1.0.1.zip`, extract it under KOReader's `plugins/`
directory, and restart KOReader:

```text
koreader/plugins/komail.koplugin/
```

## Package

- SHA-256: `31b0865b103874b5ff90d4351c35457d9db8f14be97f68434ed0a0a4b54e81f8`
- Asset: `komail.koplugin-v1.0.1.zip`

## Notes

- TLS certificate/hostname verification is disabled; use only on a trusted network.
- Account authorization codes are stored in plaintext inside the plugin data.
- Sending mail, attachments, OAuth, merged inboxes and permanent delete are out of scope.

# v1.0.0 · 2026-12-06

KOMail v1.0.0 is the first public release.

## Highlights

- Multi-account IMAP mailbox reader for KOReader.
- QQ Mail defaults (`imap.qq.com:993`, SSL, authorization code).
- Clean e-ink HTML documents with images, tables and links.
- Inbox cache and per-account generated-document cache.
- Mark read and hide, archive, move to folder and move to server trash.
- Per-account state, cache and document isolation.
- SimpleUI home shortcut; History filtering; sleep/resume and lock-screen guards.

## Install

Download `komail.koplugin-v1.0.0.zip`, extract it under KOReader's `plugins/`
directory, and restart KOReader. The final directory must be:

```text
koreader/plugins/komail.koplugin/
```

Open **Tools → 邮件**, or the SimpleUI **邮件** shortcut.

## Package

- SHA-256: `0c824ded5cbe7a0ac11539f69a31d29d645950ca98f8ddae2316a9dda537dfd7`
- Asset: `komail.koplugin-v1.0.0.zip`

## Notes

- TLS certificate/hostname verification is disabled; use only on a trusted network.
- Account authorization codes are stored in plaintext inside the plugin data.
- Sending mail, attachments, OAuth, merged inboxes and permanent delete are out of scope.

## Documentation

- [README](https://github.com/Guaderxx/komail.koplugin/blob/main/README.md)
- [中文文档](https://github.com/Guaderxx/komail.koplugin/blob/main/README.zh-CN.md)
- [Changelog](https://github.com/Guaderxx/komail.koplugin/blob/main/CHANGELOG.md)
