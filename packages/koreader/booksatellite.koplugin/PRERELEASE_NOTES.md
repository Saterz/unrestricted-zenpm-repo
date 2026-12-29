# v1.1.0-rc.1 · 2026-12-28

Based on the BookOrbit plugin v2.7.0 ([ccc47765](https://github.com/bookorbit/bookorbit/commit/ccc47765b8e5651f3d5dd6e461e2b8a1e0bd39d8)).

This is the first release candidate for BookSatellite 1.1.0, an unofficial fork of the BookOrbit plugin for KOReader. It’s ready for on-device testing. [BookSatellite v1.0.0](https://github.com/aig787/booksatellite/releases/tag/v1.0.0) remains the stable release.

### What’s new

- **Browse offline.** Search the books on your device, change ratings and reading status, and queue downloads for when you reconnect.
- **Control Wi-Fi after sync.** When a sync turns Wi-Fi on, BookSatellite follows KOReader’s “Action when done with Wi-Fi” setting afterward.
- **Connect through an access gateway.** Configure [custom HTTPS headers](https://github.com/aig787/booksatellite/blob/v1.1.0-rc.1/koreader-plugin/README.md#behind-an-access-gateway) for Cloudflare Access, Pangolin and other gateways. BookSatellite keeps gateway credentials separate from the official plugin.
- **Sync highlights more reliably.** The plugin handles merged highlights, long notes and large uploads. Downloads keep fetching highlights when the server returns an empty page with more results pending.

### Install and choose a release channel

Download [booksatellite.koplugin.zip](https://github.com/aig787/booksatellite/releases/download/v1.1.0-rc.1/booksatellite.koplugin.zip), extract the `booksatellite.koplugin/` folder into `koreader/plugins/` and restart KOReader. If you’re upgrading from v1.0.0, install this candidate manually. ZenPM and the v1.0.0 updater offer stable releases only.

Open **Settings → About & updates → Release channel**. **Stable** is the default and offers final releases only. **Beta** also offers release candidates. Installing this RC leaves your channel unchanged. Choose Beta to receive later candidates, or stay on Stable to receive the final 1.1.0 release.

### What to test

Try opening a freshly downloaded book offline, syncing collections after a series rename, and syncing highlights and bookmarks. Please [report issues](https://github.com/aig787/booksatellite/issues) with your device model, KOReader version, BookOrbit server version and steps to reproduce. Omit credentials and gateway tokens.
