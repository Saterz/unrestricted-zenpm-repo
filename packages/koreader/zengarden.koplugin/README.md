# Zen Garden for KOReader

A quiet Japanese garden builder for e-ink, a plugin for [KOReader](https://github.com/koreader/koreader) (Kindle, Kobo, PocketBook…).

<img src="screenshot.png" width="420" alt="Zen Garden ground preview">

- Place trees, stones, lanterns, bridges and water on a hidden 8×10 grid. Every item is available from the start, with no currency or unlocks.
- Tools: **Add**, **Select** (move, turn, resize, bring forward or send back), **Rake** (sand patterns), **Remove**, **Undo / Redo**
- Ground covers (sand, raked lines, waves, circles, gravel, water) and paths join up with their neighbours automatically.
- **Several gardens:** gallery with new, duplicate and delete. Each garden has a landscape background: mountains, lake or temple.
- **Contemplate** mode hides the UI.
- Russian and English. Autosave, with a confirmation before clearing a garden.

## Install

1. Download `zengarden.koplugin.zip` from [Releases](../../releases/latest) and unzip it.
2. Connect the device over USB and copy the `zengarden.koplugin` folder into `koreader/plugins/`.
3. Restart KOReader (menu → Exit → Restart KOReader).
4. Open it: top menu → 🔧 **Tools** → **Zen Garden** (at the end of the list, maybe on page 2).

Gardens are saved in `koreader/settings/zengarden.lua`.

## Custom art

Every picture lives in `zengarden.koplugin/assets/` (`obj/`, `tiles/`, `paths/`, `ground/`, `bg/`).
To replace an item, put your own PNG in its place with the same file name. Objects need an `_f` copy for the turned version.
Item list and sizes: `zengarden.koplugin/catalog.lua`.

## Development

```sh
luajit test_logic.lua                          # rules, autotiling, catalog/asset/translation checks
python3 tools/build_assets.py                  # rebuild assets/ from tools/sheet*.png and tools/src/ (needs Pillow)
python3 tools/preview_garden.py                # compose a sample garden to tools/preview_garden.png
```

`main.lua` is a thin loader that re-reads `game.lua` every time the garden opens. After copying new files you only need to close and reopen the garden, without restarting KOReader.
`logic.lua` and `autotile.lua` have no KOReader dependencies. `ground.lua` composes the ground into a single 8-bit buffer.

---

## По-русски

Дзен-сад для KOReader: тихий конструктор японского сада для электронной книги.

**Установка:**
1. Скачай `zengarden.koplugin.zip` из [Releases](../../releases/latest) и распакуй.
2. Скопируй папку `zengarden.koplugin` в `koreader/plugins/`.
3. Перезапусти KOReader.

Сад открывается из меню **Инструменты (🔧) → Дзен-сад**. Картинки можно заменить своими: положи PNG с тем же именем в `zengarden.koplugin/assets/`.

MIT License
