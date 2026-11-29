# Tailscale for KOReader (Kindle)

A KOReader plugin that puts a jailbroken Kindle on your
[Tailscale](https://tailscale.com) network. Control it from **Network →
Tailscale** in KOReader's menu.

Optional [Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh) gives you
a root shell from any of your devices, with no SSH keys or open ports.
Tailscale keeps running after you leave KOReader, so the Kindle stays reachable
while you read in the built-in reader.

## Requirements

- A jailbroken Kindle with KOReader. Tested on a Kindle Paperwhite Signature
  Edition with firmware 5.19.4.
- Wi-Fi, a Tailscale account, and about 200 MB of free internal storage
  (`/var/local`) while installing. About 70 MB stays in use afterwards.

The plugin is Kindle-only: it relies on Kindle paths such as `/var/local`,
`/var/run` and the Kindle syslog. On other devices it disables itself.

## Install

1. Download this repository and copy the `tailscale.koplugin` folder into
   `koreader/plugins/` on the Kindle.
2. Restart KOReader.
3. Open **Network → Tailscale** and:
   1. Tap **Install Tailscale**. This downloads the official 32-bit ARM build
      from pkgs.tailscale.com, about 30 MB.
   2. Open **Sign in** and choose **Sign in with QR code**. Scan the code with
      your phone and approve the device. Alternatively, use **Sign in with an
      auth key…**.
   3. Make sure **Connected** is ticked.

Then disable key expiry for the device in the Tailscale admin console.

### Tailscale SSH

Allow SSH in your tailnet policy (login.tailscale.com → Access controls). With
`"action": "check"` you have to re-approve in a browser periodically; use
`"accept"` for unattended access:

```json
"ssh": [
  {
    "action": "accept",
    "src": ["autogroup:member"],
    "dst": ["autogroup:self"],
    "users": ["root"]
  }
]
```

Then run `ssh root@kindle` from any device on your tailnet.

## Settings

| Setting | Default | Notes |
|---|---|---|
| Start Tailscale with KOReader | off | |
| Stop Tailscale when KOReader exits | off | Off keeps the Kindle reachable from the built-in reader. Turn on to save battery. |
| Allow Tailscale SSH | on | Subject to the SSH rules in your tailnet policy. |
| Use tailnet DNS (MagicDNS) | off | Off leaves the Kindle's DNS alone. |
| Device name | `kindle` | |
| Network mode | automatic | Kernel TUN if available, otherwise userspace networking. |
| Forget the auth key after sign-in | on | |
| Send logs to Tailscale | off | Saves battery and data. Tailscale support needs these logs. |

There are also dispatcher actions, for gestures and hotkeys: toggle, connect
and disconnect.

## How it works

The plugin has two parts:

- **`tailscale.koplugin/tsctl.sh`** does all privileged work: install, start,
  stop, sign in. It validates every argument it receives.
- **`tailscale.koplugin/main.lua`** is the KOReader menu. It runs `tsctl.sh` as
  a background job with shell-quoted arguments and reads its `key=value`
  output.

Design decisions:

- **KOReader never blocks.** Every operation runs in the background, including
  downloads, sign-in and updates, so you can keep reading.
- **Secrets stay off the USB-visible storage.** Binaries, Tailscale's state
  (the device's private keys) and the auth key live in
  `/var/local/tailscale-koreader`. That is internal ext4, root-only (0700) and
  not exported over USB/MTP. The plugin refuses to use its directories if they
  are symlinks or not owned by root.
- **The auth key never appears on a command line or in a log.** The dialog
  passes it to `tsctl.sh` on stdin. `tailscale up` reads it from a file
  (`--auth-key=file:…`), and the file is deleted after a successful sign-in.
- **Downloads are checked.** The version comes from Tailscale's package index
  and is validated. The tarball is fetched over HTTPS only, redirects included,
  and must match Tailscale's published SHA-256. Both binaries must run on the
  device and report the expected version before they replace the old ones.
- **Updates are atomic and roll back.** An interrupted update is repaired on
  the next start. If the new version won't start, the previous one is restored.
- **Careful process handling.**
  - The daemon runs in its own session at normal priority, without file
    descriptors inherited from KOReader.
  - It is identified by its private socket, not by name, and stray copies are
    removed.
  - Stopping escalates from SIGTERM to SIGKILL. A force-killed kernel-mode
    daemon's interface, routes and firewall rules are cleaned up.
  - A lock serialises operations.
  - A tailscaled started by something else, such as a KUAL extension, is
    reported rather than clobbered.
- **Bounded logs.** Daemon output goes to syslog, which the Kindle rotates.
  **View log** shows the current file and the two most recent archives.
- **Low battery use.** Nothing polls in the background; status is only checked
  while the menu or a sign-in screen is open. Uploading logs to Tailscale is
  off by default.

### Known limitations

- The SHA-256 is fetched from the same server as the tarball. It proves the
  download is intact, but authenticity rests on HTTPS. The plugin does not
  verify Tailscale's package signatures.
- `/var/local` is world-writable on the Kindle. Another local process could
  rename the plugin's directory and stop it from working; it cannot take it
  over.
- Quitting KOReader with **Stop Tailscale when KOReader exits** on normally
  takes a second or two. If the daemon has to be force-stopped, it can take up
  to about 30 seconds.

## Development

```sh
tests/run_on_device.sh kindle-lan   # an ssh host for the Kindle's LAN address
```

This runs both test suites on the Kindle itself:

- **`tsctl.sh` tests** (`tests/run_tests.sh`) run under the real BusyBox, with
  fake `tailscale`, `tailscaled` and `curl` in `tests/stubs/`.
- **`main.lua` tests** (`tests/test_main.lua`) run under KOReader's LuaJIT, with
  its real JSON module and an anonymised status fixture captured from a real
  tailscaled.

If the plugin's own tailscaled is running, it is paused for the run, so connect
over the LAN rather than over Tailscale.

Lint with:

```sh
shellcheck -s sh tailscale.koplugin/tsctl.sh tests/*.sh tests/stubs/*
luacheck tailscale.koplugin
```

## Credits

These projects came first. This plugin was written from scratch with their
lessons in mind, and no code was copied from them:

- [mitanshu7/tailscale_kual](https://github.com/mitanshu7/tailscale_kual) (MIT):
  the original KUAL extension running Tailscale on a Kindle, including the
  userspace, proxy and kernel TUN modes.
- [victoria-riley-barnett/koreader-tailscale](https://github.com/victoria-riley-barnett/koreader-tailscale)
  (MIT): the KOReader plugin approach, QR-code sign-in, and keeping the on/off
  state.
- [TimmyKug/koreader-tailscale](https://github.com/TimmyKug/koreader-tailscale)
  (MIT): a minimal kernel-TUN plugin with Tailscale SSH.
- [KOReader](https://github.com/koreader/koreader) (AGPL-3.0): the plugin uses
  KOReader's plugin API. Its SSH plugin was the model for the menu layout and
  dispatcher actions.
- [KindleModding](https://kindlemodding.org) and the
  [MobileRead](https://www.mobileread.com/forums/forumdisplay.php?f=150)
  community: jailbreaks and tooling.

### Third-party software

The plugin downloads Tailscale's official binaries at install time. They are
not included in this repository. Tailscale is © Tailscale Inc. and contributors,
under the [BSD 3-Clause license](https://github.com/tailscale/tailscale/blob/main/LICENSE).
Tailscale is a trademark of Tailscale Inc.; this project is not affiliated with
or endorsed by Tailscale.

## License

[MIT](LICENSE)
