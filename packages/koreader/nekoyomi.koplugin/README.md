<p align="center">
  <img src=".github/images/icon.png" width="128" alt="Nekoyomi icon">
</p>

<h1 align="center">nekoyomi · ねこよみ</h1>

<p align="center">
  A manga reader for <a href="https://github.com/koreader/koreader">KOReader</a>, powered by <a href="https://github.com/Aidoku/Aidoku">Aidoku</a> extensions.
</p>

Find, organise, download and read manga on your e-ink reader. Nekoyomi runs Aidoku (WebAssembly) extensions on the device itself, so no server is needed, and it is designed around e-ink: pages instead of scrolling, no animations and big touch targets.

> **Beta:** Nekoyomi is in beta. Expect bugs and changes.

<p align="center">
  <img src=".github/images/hero.png" alt="Nekoyomi: the shelf, a source and the page of a manga" />
</p>

## Features

**Find**
- Add the Aidoku repositories you trust and install sources from them. Nekoyomi ships without any.
- Browse a source by listing, genre and filters, or search several sources at once.

**Organise**
- A shelf with covers or lists, categories, filters, unread counts and **Continue**.
- Check your shelf for new chapters when you ask; nothing runs in the background to do it.
- Language and translation group can be chosen per title.
- Manual and weekly automatic backups.

**Read**
- Chapters open in KOReader's own reader, with its page turning and settings.
- Read page by page, or fetch the whole chapter first or in the background.
- Download chapters as CBZ and read them offline.

**Made for e-ink**
- Layout scales with screen size and density, with an adjustable interface size.
- Interface in English, Español, Français, Português (BR), 日本語, 한국어, 简体中文 and 繁體中文.
- **More → Settings** groups every option by subject: reading, languages, shelf, search, appearance, storage and privacy.

**Safe by default**
- Extensions run in a WebAssembly sandbox and cannot reach your local network. It is not a guarantee: only add repositories you trust.
- No account, backend or telemetry. See [privacy](docs/privacy.md).
- In-plugin updates install only signed releases, and can be rolled back.

<table align="center">
  <tr>
    <td align="center"><img src=".github/images/downloads.png" width="260" alt="Downloads"/><br/><sub>Downloads</sub></td>
    <td align="center"><img src=".github/images/more.png" width="260" alt="More"/><br/><sub>More</sub></td>
  </tr>
</table>

<sub>Covers and titles in the screenshots belong to their publishers and are shown for demonstration only. Nekoyomi ships without sources or content.</sub>

---

## Requirements

- KOReader 2026.07.1 or newer
- A supported processor: Kindle, Kobo, PocketBook, Android or Linux (see [compatibility](docs/compatibility.md))
- Network access to add repositories and read online

## Installation

The plugin includes a native runtime, so cloning this repository into `plugins/` is **not** enough. Use a package.

1. Download the ZIP for your device from the [Releases](https://github.com/akachiina/nekoyomi.koplugin/releases) page:

   | Device | Package |
   | --- | --- |
   | Kindle, Kobo, PocketBook | `-linux-armv7.zip` |
   | Android | `-android.zip` |
   | Linux PC | `-linux-x86_64.zip` |
   | Linux ARM 64-bit | `-linux-aarch64.zip` |

2. Extract it into KOReader's `plugins/` directory:

   | Platform | Path |
   | --- | --- |
   | Kindle | `koreader/plugins/` |
   | Kobo | `.adds/koreader/plugins/` |
   | Android | `koreader/plugins/` (in the KOReader data folder) |
   | Linux (desktop) | `~/.config/koreader/plugins/` |

3. Restart KOReader.

More detail is in [install and update](docs/install.md).

To build from source, see [build and test](docs/development.md).

## Getting started

1. In KOReader's file manager, open the top menu and select **Nekoyomi** under the magnifying glass.
2. Add a repository in **More → Repositories**, then install a source in **More → Extensions**.
3. Open **Browse**, pick a manga and add it to your shelf.
4. Start reading.

## Updating

**More → About Nekoyomi → Update Nekoyomi** downloads a signed release, checks it and switches to it on the next restart. The previous version is kept so you can go back.

## Documentation

| Use | Develop |
| --- | --- |
| [Install and update](docs/install.md) | [Build and test](docs/development.md) |
| [Known limitations](docs/limitations.md) | [Architecture](docs/architecture.md) |
| [Privacy](docs/privacy.md) | |
| [Compatibility](docs/compatibility.md) | [Sign and publish](docs/signing.md) |

## Contributing

Issues and pull requests are welcome. For bugs, include the device, the KOReader and Nekoyomi versions and the steps to reproduce; tapping the version three times in **More → About Nekoyomi** enables a diagnostic report (remove repository URLs and other private data before sharing it). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

For code changes, see [build and test](docs/development.md). If you add or change user-facing strings, update `locales/` too. Do not submit GPL or AGPL code.

## Acknowledgements

- [Aidoku](https://github.com/Aidoku/Aidoku) and [aidoku-rs](https://github.com/Aidoku/aidoku-rs): the extension format and host interface. The host includes code adapted from `aidoku-rs`. Nekoyomi is an independent project and is not affiliated with Aidoku.
- [KOReader](https://github.com/koreader/koreader): the platform that makes all of this possible.
- [Lucide](https://lucide.dev) icons, and the Fredoka and Zen Maru Gothic fonts.

## License

[MIT](LICENSE). Third-party licences are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
