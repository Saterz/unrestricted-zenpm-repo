# v0.12.2 · 2026-07-25


**The actual reason ZenPM delegation found no updates.** v0.12.1 fixed three
real bugs but would still have updated nothing, because Fetcher was talking to
the wrong ZenPM database entirely.

- ZenPM keeps all its state — including the record of what's installed — in a
  SQLite DB under `ZENPM_HOME`. ZenPM's own plugin points that at KOReader's
  `settings/ZenPM/`. Fetcher ran the backend without setting `ZENPM_HOME`, so
  it fell back to the backend's built-in default (`~/.zenpm`): a different,
  empty database. Every query returned "nothing installed", so no package
  could ever look like it needed an update. Verified directly against ZenPM
  v1.0.0: the old invocation lists zero installed packages where the correct
  one lists them all.
- Fetcher also never passed `ZENPM_KOREADER_DIR` / `_PLUGIN_DIR` / `_PATCH_DIR`
  (so the backend had to guess where to install things), and passed
  `ZENPM_PLATFORM=koreader` where ZenPM uses `kindle,koreader` /
  `kobo,koreader` — which changes catalog filtering.
- Fetcher now prefers **ZenPM's own CLI wrapper script** (`/usr/local/bin/zenpm`
  on Kindle, `<koreader>/zenpm` elsewhere), which has the correct environment
  baked in and stays correct if ZenPM changes its layout. Failing that it uses
  the managed backend in `settings/ZenPM/backend/`, then the bundled one, in
  both cases rebuilding the full environment itself.
- The chosen invocation route is logged, so `fetcher.log` shows whether the
  wrapper or a raw binary was used.

# v0.12.1 · 2026-07-25


Fixes three bugs in v0.12.0's ZenPM delegation, all found by testing against
a live ZenPM v1.0.0 daemon rather than mocks:

- **Wrong JSON field name.** Fetcher read `installed_ver`; ZenPM actually
  emits `installed_version`. The field was always nil, so *no package ever
  looked like it needed updating* — this is why ZenUI and Bookends updates
  showed in ZenPM but never in Fetcher.
- **Tag-vs-version mismatch.** ZenPM reports `latest_version` as the release
  *tag* (`v5.22.0`) while `installed_version` is the plain version
  (`5.22.0`). The old raw string compare treated these as different, so once
  the field bug was fixed it would have reinstalled up-to-date packages on
  every sync. Fetcher now prefers ZenPM's own `update_available` flag
  (computed with its semver comparator) and only falls back to a comparison
  that normalises the leading `v`.
- **Summary lumped both categories into one line.** A ZenPM-delegated sync
  now reports "Plugins: N updated ✓" and "Patches: M updated ✓" on separate
  lines, exactly like a non-ZenPM sync, including per-category failure lists.

Also adds detailed per-package logging (id, category, installed/latest
version, update flag) to `settings/fetcher.log`, so a future "why didn't X
update?" is answerable from the log alone.

# v0.12.0 · 2026-07-24


- **ZenPM delegation now covers patches too.** Previously v0.10.x delegated
  by shelling out to `zenpm package update`, but reading ZenPM's Go source
  confirmed that command iterates only the installed-plugins table — patch
  files live in a separate SQLite table (`PatchFileEntry`) that
  `package update` never touches. Result: on any device running Fetcher +
  ZenPM, patches silently stopped updating.
- Fetcher now starts ZenPM's HTTP daemon transiently on port 18080, hits
  `GET /packages?check_updates=1` (the one endpoint that enumerates both
  plugins AND patches with installed state + latest version), stops the
  daemon, then runs `zenpm package install <id>` per package that has an
  update available — the CLI's install path works for both categories.
- Summary now reports real per-category counts across both, e.g.
  "ZenPM: 2 plugins, 1 patch updated ✓".
- Classification is primary-driven by the daemon's `category` field
  (populated from catalog metadata), with the id-name heuristic as fallback.
- Backwards-compatible: `runZenPMUpdate` remains as an alias for the new
  `runZenPMSync`.

# v0.11.0 · 2026-07-19


- **Font sync** from [nicoverbruggen/ebook-fonts](https://github.com/nicoverbruggen/ebook-fonts):
  Fetcher can now install and keep updated a curated set of e-ink-optimised
  fonts (KF-prefixed for Kobo, NV-prefixed for other devices, side-by-side with
  the originals). Opt-in via **Fetcher → Settings → Enable font sync** — off by
  default. Once enabled, if the fonts aren't installed, Fetcher installs them
  next sync; from then on it re-downloads only when a new upstream release tag
  is out. Picks the right pack per device (`kobo-core-fonts.zip` on Kobo,
  `other-core-fonts.zip` on Kindle/Boox); a second toggle **Include extra font
  pack** adds the "extra" variant.
- Extraction is **additive** — any fonts you've dropped into KOReader's fonts
  dir manually are left untouched.

# v0.10.1 · 2026-07-14


- **ZenPM delegation now differentiates plugins from patches** in the summary.
  Instead of the generic "ZenPM: updates applied ✓", Fetcher diffs ZenPM's
  installed state before + after the run and reports e.g.
  "ZenPM: 2 plugins, 1 patch updated ✓". If nothing changed, "ZenPM: up to
  date ✓". Fetcher also now prompts a restart when ZenPM did any work — new
  plugin code needs a KOReader restart to load.
- Classification uses an id-name heuristic (matches ZenPM's own
  category-based classification for every package in the current ZenLabs
  catalog).
