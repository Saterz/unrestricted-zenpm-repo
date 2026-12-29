# v0.2.2 · 2026-12-26

Fixes the optional away-from-home link, which could stay down after restarting KOReader.

**Fixed**

- **The dashboard could not be reached after a KOReader restart:** the link's start script took the old link, still shutting down, for a running one. It then gave up and left nothing running. It now waits for the old link to stop before starting a new one.

**Using the away-from-home link?** Please update it:

1. Run `git pull`.
2. In the `dashboard` folder, run:

   ```bash
   python3 scripts/setup_kindle.py send --ip <kindle-ip> --to /mnt/us/aviato ../travel-mode/travel.sh
   ```

3. On the Kindle, tap ☰ > **Exit** > **Restart KOReader**. Give the link about 15 seconds to connect.

You do not need to sign in to Tailscale again.

**Not using the away-from-home link?** You do not need to do anything.

**New here?** Start with the [step-by-step guide with pictures](https://github.com/k3shavgupta/kindle-companion/blob/v0.2.2/docs/step-by-step.md). The link is optional: [how to set it up](https://github.com/k3shavgupta/kindle-companion/blob/v0.2.2/docs/6-away-from-home.md).

**Good to know**

- The fault was seen on a Kindle 8th gen. With the fix, three quick stop and start cycles of the link on that Kindle reconnected in 4 to 13 seconds. It has not yet been tried with a full KOReader restart, and other models have not been tested.
- This public version has not yet been installed on a Kindle from scratch, and its Docker setup has not been tested.
- Jailbreaking is at your own risk.

If you try it, please [open an issue](https://github.com/k3shavgupta/kindle-companion/issues) and say which Kindle you used and how it went.

**All changes:** https://github.com/k3shavgupta/kindle-companion/compare/v0.2.1...v0.2.2

# v0.2.1 · 2026-12-24

Fixes a freeze in the optional idle sleep patch from v0.2.0.

**Fixed**

- **KOReader could stop answering taps:** this happened when the Kindle had been idle for 10 minutes but did not go to sleep, for example while plugged in. The cause is a timer in KOReader that the patch did not guard against.

**Using the sleep patch from v0.2.0?** Please update it:

1. Run `git pull`.
2. In the `dashboard` folder, run:

   ```bash
   python3 scripts/setup_kindle.py send --ip <kindle-ip> --to /mnt/us/koreader/patches kindle/patches/2-kindle-idle-sleep.lua
   ```

3. On the Kindle, tap ☰ > **Exit** > **Restart KOReader**. The fix does not load until you do this.

**Not using the sleep patch?** You do not need to do anything.

**New here?** Start with the [step-by-step guide with pictures](https://github.com/k3shavgupta/kindle-companion/blob/v0.2.1/docs/step-by-step.md). The patch is optional: [how to add, change or undo it](https://github.com/k3shavgupta/kindle-companion/blob/v0.2.1/docs/7-extras.md#sleep-when-idle).

**Good to know**

- The freeze was seen on a Kindle 8th gen. A test that repeats it with a simulated clock fails on the old patch and passes on the new one, run on that Kindle. Other models have not been tested.
- This public version has not yet been installed on a Kindle from scratch, and its Docker setup has not been tested.
- Jailbreaking is at your own risk.

If you try it, please [open an issue](https://github.com/k3shavgupta/kindle-companion/issues) and say which Kindle you used and how it went.

**All changes:** https://github.com/k3shavgupta/kindle-companion/compare/v0.2.0...v0.2.1

# v0.2.0 · 2026-12-24

Your Kindle can now sleep when you are not using it, even with the dashboard open.

**New**

- **Sleep when idle (optional):** the Kindle sleeps after 10 minutes without a touch, in books and on the dashboard. Without it, the dashboard keeps the Kindle awake as before. [How to add, change or undo it](https://github.com/k3shavgupta/kindle-companion/blob/v0.2.0/docs/7-extras.md#sleep-when-idle)

**Fixed**

- The Claude Code setup skill now uses KOReader's current name for the sleep setting, **Autosuspend timeout**.

**Already using v0.1.0?** Run `git pull`, then follow the link above if you want the patch. Nothing else needs reinstalling.

**New here?** Start with the [step-by-step guide with pictures](https://github.com/k3shavgupta/kindle-companion/blob/v0.2.0/docs/step-by-step.md).

**Good to know**

- The patch was tested on a Kindle 8th gen. Other models have not been tested.
- This public version has not yet been installed on a Kindle from scratch, and its Docker setup has not been tested. The author uses an earlier version of the same code.
- Jailbreaking is at your own risk.

If you try it, please [open an issue](https://github.com/k3shavgupta/kindle-companion/issues) and say which Kindle you used and how it went.

**All changes:** https://github.com/k3shavgupta/kindle-companion/compare/v0.1.0...v0.2.0

# v0.1.0 · 2026-12-24

First release. Turn a jailbroken Kindle into a tappable dashboard and an AI reading companion, run from your own computer.

**Start here:** [step-by-step guide with pictures](https://github.com/k3shavgupta/kindle-companion/blob/main/docs/step-by-step.md)

**What's in it**

- Dashboard: tasks, habits, weather, calendar, quotes, lyrics and news
- Your own book library, downloaded to the Kindle with one tap
- AI Reader: explain a page, ask about a book without spoilers, flashcards and a morning newspaper
- Sleep screens, a web browser for KOReader, and access away from home

**Good to know**

- Built and used on a Kindle 8th gen. Other models have not been tested.
- This public version has not yet been installed on a Kindle from scratch, and its Docker setup has not been tested. The author uses an earlier version of the same code.
- Jailbreaking is at your own risk.

If you try it, please [open an issue](https://github.com/k3shavgupta/kindle-companion/issues) and say which Kindle you used and how it went.

MIT, except the web browser plugin (GPL-3.0). Based on [kairothq/kindle-trmnl](https://github.com/kairothq/kindle-trmnl) and TRMNL's [KOReader plugin](https://github.com/usetrmnl/trmnl-koreader).
