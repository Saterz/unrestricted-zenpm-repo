# inkagent

Read and steer your [Claude Code](https://claude.com/claude-code) sessions from a jailbroken Kindle.

<p align="center">
  <img src="docs/screenshot.png" width="380" alt="Claude View on a Kindle Paperwhite 2 (night mode): Claude Code welcome banner with the mascot, the suggested prompt in grey and the status footer">
</p>

inkagent is a KOReader plugin plus a few small scripts on your PC. The Kindle shows your
live Claude Code session as clean, reflowed text in a reading font: the whole conversation
from the start, not just the last screen. You can switch between sessions with tabs and
type prompts back. It is built for e-ink: no terminal emulator, no flashing on every
spinner tick, no keyboard in the way while you read.

```
 PC                                                     Kindle (KOReader)
 ┌──────────────────────────────┐                       ┌─────────────────────────┐
 │ claude  (in tmux, one        │   SSH, restricted     │ Claude View plugin      │
 │          session per claude) │   key: watch/send     │  ● full history         │
 │ kindle-feed   screen + full  │ ────────────────────► │  ● live output          │
 │ kindle-render transcript →   │     plain text        │  ❯ grey input line      │
 │               plain text     │ ◄──────────────────── │  status footer, tabs    │
 │ kindle-gate   the only thing │     prompts           │  prompt box             │
 │               the key can do │                       └─────────────────────────┘
 └──────────────────────────────┘
```

## Features

- **Readable text, not a terminal.** Claude's output is reflowed in your choice of font
  (Bookerly, Palatino, Baskerville, Noto Sans/Serif, Free Serif, Droid Sans Mono) and size.
- **Whole conversation.** Claude Code draws a full-screen UI, so tmux has no scrollback.
  inkagent rebuilds the history from Claude's transcript (prompts, replies, one line per
  tool call) and joins it seamlessly onto the live screen.
- **E-ink friendly.** Only real text changes cause a redraw: timers, token counts and the
  spinner are ignored, and every automatic redraw uses KOReader's non-flashing mode.
  A refresh button gives one deliberate full flash to clear ghosting.
- **Status footer.** The spinner/status and mode line ("auto mode on · 10 agents") shown
  small at the bottom instead of in the text. Claude's "Tip:" hints are dropped.
- **Grey input line.** Whatever is in Claude's input box (its suggested next prompt, or
  text you're typing on the PC) is shown once, in grey, above the footer.
- **Tabs.** One tab per running Claude session, labelled with the name you gave it
  (`/rename`), with ‹ › paging for more than three.
- **Prompt box.** Type a prompt on the Kindle and send it to the session you're viewing.
  A tab button takes the grey suggestion; half-typed drafts are kept per session.
- **Follows new output**, and stops following when you scroll back so you keep your place.
- **Keys for Claude's menus.** ↑ ↓ ← → ⏎ Esc to answer Claude's multiple-choice
  questions, or ↑ to recall your last prompt into the input box.
- **Welcome banner.** A fresh session shows Claude's mascot (drawn as pixels, so it stays
  crisp in any font) with the version, model and folder beside it.
- **Portrait and landscape.**
- **Fold-away toolbars**, like KOReader's own reader menus: tap the top or bottom edge.

## Tested on

| | |
|---|---|
| Kindle | Paperwhite 2 (6th gen, 2013), firmware 5.6.5, jailbroken, KUAL |
| KOReader | v2026.07.1 (`kindlepw2` build) |
| PC | Pop!_OS (Linux), tmux 3.4, OpenSSH server, Python 3 |
| Claude Code | 2.1.283 |

It should work on any Kindle that runs current KOReader and on other Linux distributions.
macOS is untested (the installer uses `ip route` to find your address; set it by hand).
Other KOReader devices (Kobo, PocketBook) are untested; the plugin itself has nothing
Kindle-specific except the Kindle system fonts in the font list.

## Requirements

- A **jailbroken Kindle with KOReader**. See
  [kindlemodding.org](https://kindlemodding.org/) for jailbreaking and installing KOReader.
- A **Linux PC** with `tmux`, `python3` and an SSH server (`sudo apt install openssh-server`).
- The Kindle and the PC on the **same WiFi network**, and the network must let devices
  reach each other (some guest networks don't; a phone hotspot works).
- Kindle WiFi is **2.4 GHz and WPA2 only** on older models.

## Install

### 1. PC

```sh
git clone https://github.com/5aeidi/inkagent
cd inkagent
./pc/install-pc.sh
```

This installs three scripts into `~/.local/bin`, creates an SSH key for the Kindle,
adds a `claude` shell function to `~/.bashrc` and two lines to `~/.tmux.conf`, and writes
`kindle-files/claude-view/` (the Kindle's config and key). It's safe to run again.

Make sure the SSH server is running and reachable from your network:

```sh
sudo systemctl enable --now ssh
sudo ufw allow from 192.168.0.0/16 to any port 22   # if you use ufw; adjust to your network
```

Give the PC a **fixed address** (a DHCP reservation in your router), because the Kindle
connects to the address written in its config.

### 2. Kindle

Connect the Kindle by USB and copy:

| From | To (on the Kindle drive) |
|---|---|
| `kindle-files/claude-view/` | `claude-view/` |
| `kindle/koreader/plugins/claudeview.koplugin/` | `koreader/plugins/claudeview.koplugin/` |

Eject, start KOReader and open **Tools (wrench) → Claude View**.

If the PC's address changes, edit `claude-view/config` on the Kindle.

## Usage

Run `claude` on the PC as usual. It now starts inside its own tmux session (named after
the folder, e.g. `claude-myproject`); the terminal looks and behaves the same. Running it
again starts another session, which appears as another tab.

On the Kindle:

| Action | How |
|---|---|
| Scroll back / forward | Tap the left third / right side, or swipe down / up |
| Toolbars | Tap the top or bottom edge; tap anywhere else to hide them |
| Close | ✕ in the top toolbar |
| Rotate | Rotate icon in the top toolbar |
| Clear ghosting | Refresh icon in the top toolbar (one full flash) |
| Switch session | Tabs in the top toolbar (‹ › for more than three) |
| Type a prompt | Pencil icon in the bottom toolbar; ✓ sends, ✕ keeps it as a draft |
| Answer Claude's menus | ↑ ↓ ← → ⏎ Esc row in the bottom toolbar (stays open for several presses) |
| Use Claude's suggestion | The ⇥ button in the prompt box |
| Font / size | Font and size icons in the bottom toolbar |

## Security

The Kindle's key is locked down in `~/.ssh/authorized_keys` with
`command="…/kindle-gate",restrict`: it can only stream a Claude session as text or type a
prompt into one. It can't open a shell, forward ports or read files.

**But typing a prompt into Claude is powerful.** If Claude runs in auto mode or with broad
permissions, anyone holding the Kindle's key can make Claude run commands on your PC.
Treat the Kindle like an unlocked laptop:

- Don't leave KOReader's own SSH server running with "Login without password".
- Use it on networks you trust.
- To revoke access, delete the `inkagent-kindle` line from `~/.ssh/authorized_keys`.

## How it works

- **`kindle-feed`** (PC) captures the chosen tmux session every 3 seconds, splits out the
  status line and the input box, and sends a frame only when the words change.
- **`kindle-render`** (PC) finds the session's transcript through
  `~/.claude/sessions/<pid>.json`, renders it as plain text and splices it onto the live
  screen, cutting the overlap.
- **`kindle-gate`** (PC) is the SSH forced command: `feed [session]`, `send session`
  or `key session KEY` (only Up, Down, Left, Right, Enter, Escape).
- **`fetch.sh`** (Kindle) keeps an SSH connection open and writes the latest text, status,
  tabs and input line to files in `/tmp`.
- **`main.lua`** (Kindle) polls those files and draws the view with KOReader widgets.

`~/.claude/sessions/*.json` and the transcript format are Claude Code internals, not a
public API; a Claude Code update could change them. The live screen keeps working either
way; only the older history would disappear.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Claude View" missing from Tools | Restart KOReader after copying the plugin |
| Stuck on "Connecting to …" | Check `claude-view/config`; can the PC be reached from the Kindle's network? Is `sshd` running and port 22 open? |
| "(no claude session running on PC)" | Start `claude` in a new terminal (the `claude` function needs a new shell after install) |
| Tab list empty or old sessions missing | Only sessions started through the `claude` function (tmux sessions named `claude*`) are shown |
| KOReader crashes | Send the end of `koreader/crash.log` with an issue |

## Extras (optional)

Two things built along the way for ad-supported ("Special Offers") Kindles. They are
**not needed** for inkagent and change system behaviour; use them only if you understand them.

- **`extras/cut-amazon/`**: a KUAL extension that adds Amazon's ad, update, sync and
  telemetry servers to `/etc/hosts` (with a backup and an Undo entry). Stops ads and
  forced firmware updates (which can remove a jailbreak) from coming back over WiFi.
  Also blocks the Kindle Store and Whispersync.
- **`extras/no-ad-screensaver/`**: two KOReader user patches (copy into
  `koreader/patches/`). On Special Offers Kindles, KOReader leaves the sleep screen to
  Amazon's ad screensaver; these unload it while KOReader runs so KOReader's own sleep
  screen (Settings → Screen → Sleep screen) shows, and restore it on exit.

## Similar projects

- [kmux](https://github.com/qingshan/kmux): a native Kindle terminal client for remote
  tmux sessions (Kindle Oasis 10, firmware 5.16). A general terminal rather than a
  reading view.
- [PaperTTY](https://github.com/joukos/PaperTTY): renders a TTY or VNC on e-ink panels.
- Phone-oriented remote Claude Code setups such as
  [claude-code-remote](https://github.com/buckle42/claude-code-remote) (ttyd + tmux +
  Tailscale) and [Codeman](https://github.com/Ark0N/Codeman).

## License

MIT, see [LICENSE](LICENSE). Not affiliated with Anthropic or Amazon.
