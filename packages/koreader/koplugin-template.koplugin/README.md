# koplugin-template

Starting point for a [ko-toolbox](https://github.com/ko-toolbox) plugin for
[KOReader](https://koreader.rocks/). It is a small working game (a dice roller) with the
fleet's structure, its specs and the shared CI: replace the game, keep the structure.

## What you get

| File | Role |
| --- | --- |
| `main.lua` | KOReader entry point: module guard, lazy loading of the screen (nothing heavy at startup) |
| `_meta.lua` | display name, description, version (no `name`) |
| `screen.lua`, `board.lua`, `board_widget.lua` | the game: screen on game-common's ScreenBase, logic, drawing |
| `i18n_fr.lua` | translations (fr, es, de) |
| `test_*_spec.lua` | specs: game logic, and the startup-cost check |
| `common` | link to the shared library (`../game-common` inside the koreader-plugins monorepo) |
| `.github/workflows/release.yml` | calls the shared CI: specs on every push and pull request, then the release when `_meta.lua` has a new version |
| `CHANGELOG.md`, `LICENSE` (GPL-3.0), `.busted` | |

Contributing guide, issue and pull request templates and the security policy come from the
organisation ([ko-toolbox/.github](https://github.com/ko-toolbox/.github)): nothing to copy.

## Start a new plugin

The usual way is the monorepo script, which creates the repo from this template and wires it
in (submodule, catalogue):

```bash
cd koreader-plugins && scripts/new_plugin.sh <id> "<Display name>"
```

By hand: **Use this template** → name the repo `<id>.koplugin`, then:

1. `main.lua`: `name = "<id>"` (the directory name without `.koplugin`), `menu_text`, the class name.
2. `_meta.lua`: `fullname`, `description`; `i18n_fr.lua`: their translations.
3. Replace the game in `screen.lua`, `board.lua`, `board_widget.lua` and its specs.
4. `CHANGELOG.md`, this README (screenshot in `images/<id>.png`, badges with
   `scripts/dev/readme_badges.py` in the monorepo).

The checklist and the content rules are in the monorepo:
[docs/dev/NEW_PLUGIN.md](https://github.com/ko-toolbox/koreader-plugins/blob/master/docs/dev/NEW_PLUGIN.md).

## Run the specs

Inside the koreader-plugins monorepo (where `common` resolves):
`scripts/dev/run_specs.sh <id>`. The CI does the same on every push.

This template is checked by its own CI against the current game-common, so it cannot silently
fall behind the fleet.
