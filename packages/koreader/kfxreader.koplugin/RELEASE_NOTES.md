# v0.16.1 · 2026-12-22

# KFXreader v0.16.1

This release introduces the KFXreader name and includes the latest reading and synchronization improvements.

- Open supported DRM-free Kindle KFX books directly from the existing Kindle library in KOReader. No EPUB mirror required.
- Reuse the on-device HTML and image cache for faster reopening.
- Full-page rendering for compatible single-image KFX comics.
- Manual two-way reading-position and annotation synchronization with the Kindle stock reader, plus optional Readest WebDAV annotation integration and reading-statistics upload.
- Existing document provider, cache paths, and sync shortcuts retain their IDs.

## Installation / upgrade

Download the ZIP below. Exit KOReader and move the old azwreader.koplugin directory out of the plugins folder, if installed. Extract kfxreader.koplugin into koreader/plugins/. Install the companion readest-webdav-annotations.koplugin if you use Readest, replacing its earlier version. Restart KOReader.

See the English and Chinese READMEs for supported formats and synchronization requirements.

# v0.14.0-local.1 · 2026-12-18

## Improvements

- Fix JPEG XR conversion for grayscale images and fall back to a compatible pixel format where needed.
- Validate PNG output to avoid incomplete converted illustrations.
- Use versioned KFX caches and distinct image base paths to reduce stale image references.
- Includes the Kindle ARM image decoder and previous KFX extraction improvements.

## Installation

Download **azwreader-v0.14.0-local.1.zip**, extract the `azwreader.koplugin` folder, copy it into `koreader/plugins/`, and restart KOReader.

This build supports DRM-free files. Complex KFX layouts may still differ from the native Kindle reader. See the repository README for upstream credits and license information.

SHA-256: `6d991e9a4c83c124349962b7d2212cba8884a2148c381dfd7b3d14c5109c4c5a`
