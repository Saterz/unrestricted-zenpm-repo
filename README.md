# Unrestricted ZenPM Repo

An unofficial package repository for [Zen Package Manager (ZenPM)](https://github.com/xZenLabs/zen-pm) on jailbroken Kindle and Kobo devices.

> [!WARNING]
> This repository is unofficial and is not affiliated with, endorsed by, or sponsored by Zen Package Manager, KOReader, or the authors of any package listed here.
> Packages are discovered automatically from public GitHub repositories. I have no control over and assume no responsibility for the content, safety, legality, or functionality of any listed package, and I do not review or validate them.
> All packages are provided "as is" and "as available", without warranty of any kind, express or implied. **I shall not be liable for any damages, losses, or harm — including the installation of malware or other unwanted software — arising from the use of this repository or any package obtained through it.** You are solely responsible for reviewing a package's source and deciding whether to install it. Use at your own risk.

## Install

Add this repo from ZenPM Sources page: enter the URL `https://unrestricted-zenpm-repo.saterz.dev/`.

Or add it to your ZenPM instance:
```sh
zenpm repo add unrestricted-zenpm-repo https://unrestricted-zenpm-repo.saterz.dev/
zenpm repo refresh
```

## Requirements for automatic inclusion

KOReader plugins, user patches, and ZenOS icon packs are discovered from GitHub every hour.
To get a new package added automatically, meet **all the common requirements**
and the **plugin, patch, or icon pack requirements** below. No pull request to this repo is
needed for automatic discovery. Other package types are outside this process.

### Common requirements

- **Public GitHub repository.** Forks are eligible too. The scraper does not
  require a minimum star count or recent activity.
- **Not archived.**
- **Not a duplicate:** the repository must not already be cataloged, its
  generated package ID must not already be taken, and its normalized
  owner/repository identity must not match an existing package. Package IDs
  are derived from repository names, so a name collision can prevent addition
  even when the repositories have different owners. Icon packs receive a numeric
  suffix when their generated ID is already taken, allowing a converted pack
  to coexist with its original plugin.

Repository name and topic checks are case-insensitive for plugins and patches.

**A GitHub release is not required.** The scraper uses ZIP assets from the
newest stable release when available; otherwise it uses the default-branch
source ZIP. Authors must still provide a layout that ZenPM can install;
catalog discovery does not validate the plugin's archive layout or functionality.

### Specific discovery requirements

#### Plugin

Your repository must match **at least one** of these discovery signals:

- Its **repository name contains `koplugin`**, such as `example.koplugin`.
- Its **GitHub topics include `koplugin`, `koreader-plugin`, or
  `koreader-plugins`**.

A `.koplugin` folder inside a larger repository does **not** qualify by itself.

#### User patch

Your repository must match **at least one** of these discovery signals:

- Its **GitHub topics include `koreader-user-patch`**.
- Its **repository name contains `KOReader.patches`**.

It must also contain at least one file on the default branch whose filename
**starts with a digit and ends with `.lua`**, such as `2-example.lua`.
Subdirectories are scanned. Matching Lua files are installed directly, so
no release or ZIP is required.

Patch discovery rejects repositories containing a directory ending in
`.koplugin`; mixed plugin/patch repositories are not supported by that scanner.

#### ZenOS icon pack

- Add the **`zen-icon-pack` GitHub topic** to your repository. This topic
  classifies the package as **Icon Packs** (`category=iconpacks`), including
  repositories whose names contain `koplugin`.
- Publish a **stable GitHub release with at least one uploaded `.zip` asset**.
  Each ZIP is listed separately for installation, like individual user patches.
  Source-code archives are not used for icon packs.
  Packs without a stable release ZIP are excluded from the catalog; an existing
  scraped entry is removed when a successful refresh confirms it has none.
- Each ZIP must contain one `<pack-id>/` folder with a schema version 1
  `pack.json` whose `id` matches the folder, and root-level SVG or PNG icons.
  ZenPM validates the pack before installing it under
  `koreader/icons/zen/<pack-id>/`. Restart KOReader and select the pack in ZenOS.
- Set `color` in each ZIP's `pack.json` to the boolean `true` for color icons
  or `false` for monochrome icons. The scraper copies it to `assets.N.color`
  in `.meta` and each asset's `color` field in the manifest and `versions.json`.
  Missing or invalid flags remain unspecified; filenames are not used to infer color.
  Results are cached in `.meta` as `icon_pack_colors`, keyed by download URL and
  asset digest (or GitHub's asset update timestamp), so unchanged ZIPs are not downloaded again.

#### Exceptions and scan results

ZenFM (`xzenlabs/zen-fm`) and ZenPM (`xzenlabs/zen-pm`) are explicitly listed in
`EXTRA_PLUGIN_REPOS` in [scrape_koplugins.py](.github/scripts/scrape_koplugins.py).
They bypass the plugin name/topic requirement. The other eligibility checks
still apply.

These rules govern **new additions**. Blacklisted repositories are excluded
from both additions and refreshes. GitHub API failures or rate limits can
delay discovery or addition, even when a repository qualifies.

## Repository format

This repo follows the [ZenPM repository format](https://github.com/xZenLabs/zen-pm#repository-format) (schema v1).

- `manifest.json` — package catalog with all metadata (machine-readable)
- `packages/<platform>/<id>/versions.json` — generated version-picker data for one package
- `packages/<platform>/<id>/scripts/install.sh` — install script
- `packages/<platform>/<id>/scripts/uninstall.sh` — uninstall script
- `packages/<platform>/<id>/assets/` — optional icon (`icon.png`) and featured image (`featured.png`)

### Packages

| Package | Version | Platform | Dependencies |
|---|---|---|---|
| KUAL | 2.7.37 | Kindle | — |
| Zen Reader | 1.0.0 | Kindle | kual |
| NickelMenu | 0.6.0 | Kobo | — |
| ZenPM (Kobo Launcher) | 0.1.0 | Kobo | nickelmenu |
| KOReader (Kobo) | 2026.03.0 | Kobo | ZenPM-kobo |

### Plain KOReader images

Add each wallpaper under `packages/koreader/wallpapers/<slug>/` as a `.jpg`
file, or each screensaver under `packages/koreader/screensavers/<slug>/` as a
`.png` or `.jpg` file. Each image directory also needs a `.meta` file; copy the
template from the category's README. Images are hosted and installed directly,
without wrapping them in a ZIP archive.

## Contributing

### KOReader plugins, patches, and ZenOS icon packs

See [Requirements for automatic inclusion](#requirements-for-automatic-inclusion)
for the exact rules for getting a new KOReader plugin, patch, or icon pack added.

During each scan, the
repository README, the five latest stable and non-alpha prerelease notes, and up
to 100 installable releases are cached in the repository metadata.
`generate-manifest.sh` writes each release list to the package's `versions.json`
and keeps only its `versions_url` in the catalog. Documentation content hashes
are included in the manifest, allowing clients to refresh only when the
corresponding content changes. Cached releases let clients populate their
version pickers without calling the GitHub API. When a release has no uploaded
ZIP asset, its automatically generated GitHub source-code ZIP is cached instead.

When an upstream repository is renamed or transferred, the next scan follows
GitHub's redirect and updates the package's `source` and download URLs. The
display `name` follows too, unless it was set by hand (it differs from the name
the scraper derives from the repository name). The package `id` and directory
never change, because ZenPM tracks installed packages by ID.

### Refreshing KOReader packages locally

Run both scrapers with a GitHub token, then regenerate the manifest:

```sh
GITHUB_TOKEN=your_github_token python3 .github/scripts/scrape_koplugins.py
GITHUB_TOKEN=your_github_token python3 .github/scripts/scrape_kopatches.py
sh generate-manifest.sh
```

The token avoids GitHub's unauthenticated API limit and is required for a full
README cache refresh. GitHub Pages signs the generated manifest during deploy.

### Local development

Serve the repository, including `manifest.json` and its relative package files,
with Python's standard library:

```sh
python3 .github/scripts/dev.py
```

The manifest is then available at `http://localhost:8000/manifest.json`.
