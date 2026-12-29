# inkpane

**Turn your Kindle into a cursor-following e-ink sidecar for Neovim LSP docs, live Markdown preview, git diffs, and man pages.**

Instead of crowding your laptop screen with floating LSP popups or burning battery mirrors over VNC, `inkpane` streams only clean, readable text snapshots to your Kindle over local Wi-Fi — with content deduplication, pin-locking, and touchscreen jump-back into Neovim.

---

## Why not VNC / screen mirroring?

E-ink displays excel at static typography and struggle with 60fps scrolling. `inkpane` is built around e-ink ergonomics:

- **Cursor-follow LSP docs:** Pause on a symbol in Neovim -> its Markdown hover docs appear cleanly on your Kindle.
- **Live `.md` preview:** Edit READMEs, notes, or specs in Neovim and inspect formatted pages on paper.
- **Git diff & man-page review:** `:InkPaneDiff` and `:InkPaneMan` turn your Kindle into a focused review slate.
- **E-ink friendly deduplication:** Identical content hashes and pinned pages never trigger wasteful screen flashes (`204 No Content`).
- **Bidirectional jump-back:** Tap any `file:line` or diff hunk on Kindle to jump your Neovim cursor directly to that line.
- **Works with or without jailbreak:** Includes both a **native KOReader Lua plugin** and a **zero-install ES5 Web UI** for the stock Kindle browser.

---

## Architecture

```text
+-------------------+         HTTP / JSON          +----------------------+
|   Neovim (Lua)    | -------------------------->  |   inkpaned (Rust)    |
|  - LSP Hover      |   POST /api/v1/document      |  - FNV-1a dedup      |
|  - .md Auto-Push  |   GET  /api/v1/actions       |  - Sanitized MD->HTML|
|  - :InkPaneDiff   | <--------------------------  |  - Pin + Action Queue|
+-------------------+                              +----------+-----------+
                                                              |
                          +-----------------------------------+
                          |
                          v
          +-------------------------------+
          |      Kindle on Local LAN      |
          |  1. KOReader Plugin (Lua)     |
          |  2. Stock Kindle Browser (/)  |
          +-------------------------------+
```

---

## Quickstart

### 1. Run the Rust bridge daemon (`inkpaned`)

```bash
cargo run -- serve --bind 0.0.0.0:7432
```

On startup it prints your LAN URLs, e.g.:

```text
inkpaned listening on http://0.0.0.0:7432
Kindle Web UI:  http://192.168.1.10:7432/
KOReader URL:   http://192.168.1.10:7432
Neovim URL:     http://127.0.0.1:7432
```

You can also push any file or pipe text directly from the CLI:

```bash
cargo run -- push --title "README" --kind markdown --file README.md
git diff | cargo run -- push --title "git diff" --kind git_diff --stdin
cargo run -- status
```

### 2. Connect your Kindle

**Option A — Stock Kindle (no jailbreak needed):**
Open the built-in Kindle browser and navigate to `http://<YOUR_MAC_LAN_IP>:7432/`.

**Option B — Jailbroken Kindle with KOReader (recommended):**
Copy [`koreader/inkpane.koplugin`](koreader/inkpane.koplugin) into `koreader/plugins/inkpane.koplugin/` on your Kindle, restart KOReader, then open **Tools -> InkPane Sidecar -> Set Server URL** and **Open Live Sidecar**.

### 3. Install the Neovim plugin (`lazy.nvim`)

```lua
{
  "Faedyl/inkpane",
  init = function(plugin)
    vim.opt.rtp:append(plugin.dir .. "/nvim")
  end,
  config = function()
    require("inkpane").setup({
      url = "http://127.0.0.1:7432",
      auto_lsp = true,
      auto_markdown = true,
      debounce_ms = 450,
    })
  end,
}
```

### Neovim Commands

| Command | Action |
|---|---|
| `:InkPaneStart [bind]` | Start `inkpaned` in the background (defaults to `0.0.0.0:7432`) |
| `:InkPaneStop` | Stop the `inkpaned` process started by Neovim |
| `:InkPaneToggle` | Pause or resume automatic LSP / Markdown sync |
| `:InkPaneMarkdown` | Force-push the current buffer as Markdown |
| `:InkPaneDiff [args]` | Push `git diff [args]` to Kindle with clickable hunk anchors |
| `:InkPaneMan [topic]` | Push formatted `man` page (defaults to word under cursor) |
| `:InkPanePin` | Lock/unlock the current Kindle page against cursor overwrites |
| `:InkPaneStatus` | Show revision, pin status, and deduplication counters |

---

## HTTP API Summary

| Endpoint | Purpose |
|---|---|
| `GET /` | Monochrome ES5 Kindle web reader |
| `GET /api/v1/health` | Daemon status, revision, and dedup counters |
| `GET /api/v1/document?since=<rev>` | Returns `204` if unchanged, else rendered snapshot + anchors |
| `POST /api/v1/document` | Push LSP hover, Markdown, git diff, or man page |
| `POST /api/v1/pin` | Toggle or explicitly set pin lock |
| `POST /api/v1/action` | Queue `jump_to`, `toggle_pin`, or `request_refresh` from Kindle |
| `GET /api/v1/actions?after=<id>` | Poll pending Kindle actions from Neovim |

---

## Development & Tests

```bash
cargo test
```

## License

MIT — [Fadhil A. Kusuma (Faedyl)](https://github.com/Faedyl)
