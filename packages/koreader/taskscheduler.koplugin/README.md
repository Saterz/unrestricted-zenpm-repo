# Task Scheduler

A generic scheduler for [KOReader](https://github.com/koreader/koreader). You pick a
set of **actions** — the same ones you can bind to a key or a gesture — and it runs
them automatically on triggers:

- **Timer** — wake the device from sleep on an interval and run the actions.
- **On sleep** — run them as the device goes to sleep (a catch-up for the timer).
- **On Wi-Fi connected** — run them when the network comes up.
- (more device events to come)

Because it drives KOReader's shared action registry (the Dispatcher), it can automate
a plugin that only offers a **manual menu entry** — export annotations, download news,
sync your progress — without that plugin having to grow its own scheduler.

## How it behaves

- **Every trigger is throttled.** A trigger means "check if it's due", not "run now".
  The actions run at most once per configured interval (default 24 h, minimum 1 h), so
  binding several triggers — or reconnecting to Wi-Fi repeatedly — won't run them over
  and over.
- **Nothing runs while you're reading.** Work happens around sleep, or on a self-wake
  just after the device sleeps, never blocking the screen mid-session.
- **Long tasks are handled.** For actions that take minutes (a full sync), the device
  is kept awake until the task finishes (or a cap), then allowed back to sleep.
- **Off until configured.** Installing it does nothing until you pick actions and a
  trigger.

## Action picker

Only background-safe actions are offered (network, device, file-browser, screen). In-book
actions (page turns, typography, formatting) are excluded — they make no sense on a timer.

## Status

Early scaffold: capability gate and menu placeholder are in place; the action-set editor,
triggers, throttle and keep-awake loop are being built. The RTC-wake behaviour still needs
validation on real hardware (does the wake resume far enough to bring Wi-Fi up and run the
task, and how does it re-suspend).

## Install

Distributed through the KOReader **App Store** plugin, or copy the `taskscheduler.koplugin`
folder into KOReader's `plugins/` directory and restart.

## License

GPL-3.0-or-later (see LICENSE).
