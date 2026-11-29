# readmargin.koplugin

KOReader plugin that pushes your highlights to ReadMargin.

## What it does

Adds a "Push highlights to ReadMargin" item to KOReader's menu. On trigger, it reads the
current book's annotations and pushes them to your sync server's clippings API
(`PUT /api/v1/clippings/{document}`).

- Push-only, manual trigger
- Reuses your existing KOSync login. No separate credentials to enter
- Pushing twice won't duplicate anything (highlight IDs are content-derived)

## Requirements

- KOReader
- An account on a ReadMargin server (or any crosspoint-sync instance), logged in via
  KOReader's Progress sync settings

## Install

```sh
git clone https://github.com/mcsamuel/readmargin.koplugin.git <koreader>/plugins/readmargin.koplugin
```

## Setup

In KOReader's **Progress sync** settings, set the **Custom sync server** URL to your
ReadMargin or crosspoint-sync instance that supports the clippings API, then log in.

## Usage

Open a book with highlights, then choose **More tools → ReadMargin → Push highlights to ReadMargin**.
Push again after editing highlights or notes to sync your changes.

## Limitation

Deleting a highlight in KOReader does not remove its copy from ReadMargin.

## License

[MIT](LICENSE)
