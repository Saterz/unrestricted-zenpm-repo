# v0.1.6 · 2026-11-30

**Quote a reply, or copy from it.** Hold on a word in a thread and drag to select. **Copy** puts it on KOReader's clipboard (hold in any text box to paste). **Quote in reply** quotes it the way the app's Cite does: say something about the quote if you like, then Back to quote more, or Send. The app shows these as citations, and the agent gets them as quotes with your comments. Only the agent's replies can be quoted.

**Reply drafts are kept.** Back in the reply box now keeps what you typed, quotes and all, and Reply brings it back. Clear throws it away.

**New keyboards.** Text boxes get an iPhone-style keyboard: taller keys, 123 and #+= pages, one-letter shift (tap twice or hold for caps lock), sentence capitals and ". " on double space, a swipe on the space bar to move the cursor, and backspace that repeats while held. Settings → Keyboard switches to an Android style (Gboard's layout) or KOReader's own. The rest of KOReader keeps its keyboard.

**Also new**

- **One-command setup.** On the computer running T3, `python3 -m t3bridge setup` signs the bridge in to T3, makes the e-reader's token, asks how the e-reader reaches the computer, writes `.env`, installs the bridge as a service, and installs the plugin over USB. See [Setup](https://github.com/raywalz/t3kode#setup). Tested on Linux only so far.
- **"No project" first** in the New thread project list, found by the server's scratch folder as T3 does.
- **Nested bullets** are solid dots like their parent, not large hollow circles.

**Updating**

From 0.1.1 or later, tap the update line in the thread list. From 0.1.0, see the 0.1.1 notes.

Tested against T3 Code 0.1.13.

# v0.1.5 · 2026-11-28

**Call me: stay on the call.** Call me now keeps the call up while you read, so the phone works as the e-reader's microphone. What you say collects as a draft for the thread on screen ("Draft: 12 words", with Send and Hang up under it) without covering the page, and long pauses are fine. Tap the draft to see it (Back keeps it, Clear empties it). Press 1, say "send it", or tap Send, then go on to the next thread on the same call. With a text box open, the words go straight into it. This is the default now; Settings can switch back to one call per reply.

**Faster, more accurate transcription.** With `VOICE_OPENAI_API_KEY` in the bridge's `.env`, calls are transcribed with OpenAI's live transcription: Twilio streams the call's audio to the bridge, and the bridge sends only the speech to OpenAI. Without the key, or if OpenAI can't be reached, Twilio's speech recognition is used as before. See [Voice replies](https://github.com/raywalz/t3kode#voice-replies-optional).

**Also new**

- **Usage.** The list's menu has **Usage**: cost and tokens for today (by hour), the last 7 days, or this month (by day), by model and provider, from the same scan as T3's Usage page. The bridge's token needs the `diagnostics:read` scope; without it, the page says how to get one.
- **Secret cards with several fields.** When an agent asks for several values at once (say, an email and a password), the e-reader asks for each in turn, showing what you type only in fields that aren't secret. Before, T3 refused the answer. (These cards come from T3 Code 0.1.13.)
- **Menus stay on top.** A menu or dialog opened over a working thread no longer gets covered when the thread updates. The thread keeps updating behind it.
- **Model picker matches the app.** Favorites are in the app's Favorites tab order, and More models lists every provider's models, favorites included.

**Updating**

From 0.1.1 or later, tap the update line in the thread list. From 0.1.0, see the 0.1.1 notes.

Tested against T3 Code 0.1.11.

# v0.1.4 · 2026-11-28

**Fix: reconnecting after sleep.** When the e-reader turns Wi-Fi back on after waking, the plugin now waits up to 20 seconds for the bridge to answer (Tailscale can take a few seconds longer than Wi-Fi) before sending its first request. Before, a coding slip meant it skipped that wait, so the first request after waking could fail.

**Updating**

From 0.1.1 or later, tap the update line in the thread list. From 0.1.0, see the 0.1.1 notes.

Tested against T3 Code 0.1.11.

# v0.1.3 · 2026-11-28

**Voice replies: Call me.** Typing on an e-reader is slow, so the bridge can ring your phone instead. Tap **Reply → Call me** in a thread, or **Call me** in the box for a new thread. Talk, pausing as long as you like, and Twilio's speech recognition turns it into text. Press 1 to send it, or hang up (on the phone or the e-reader) and it opens in the reply box so you can check it first. The call only says "Go ahead". While it's on, the thread stays readable and scrollable, with the call's status and Hang up above its buttons.

- It's optional and needs a Twilio account with a phone number, plus a public HTTPS address for Twilio's webhooks. See [Voice replies](https://github.com/raywalz/t3kode#voice-replies-optional) in the README.
- Twilio's webhooks get their own listener behind a secret path, so only they need to be public, not the rest of the bridge.

**Also new**

- **More progress while working.** With "Show progress while working" on, each thought in the running turn shows as one line between the step lines. The bottom of the thread shows how long the turn has run, the step running now, and the reply being written.
- **Close instead of Refresh.** An open thread's Refresh button is now Close, same as the title bar's X: back to the parent thread, or to the thread list. An open thread already updates on its own.

**Updating**

From 0.1.1 or 0.1.2, tap the update line in the thread list. From 0.1.0, see the 0.1.1 notes.

Tested against T3 Code 0.1.11.

# v0.1.2 · 2026-11-23

**Preview: see a thread's simulator or emulator.** The thread's Browser button is now called Preview. It lists the thread's preview browser tabs and the iOS Simulators and Android Emulators open in it, and shows a grayscale snapshot of the one you pick. Refresh takes a new one. It's view only: nothing is tapped or clicked, and the agent keeps control.

- It only shows devices open in that thread.
- It needs no new token scope: listing devices and taking a screenshot need only `orchestration:read`.
- If T3 can't list devices, Preview still shows the browser tabs.

**Also new**

- The demo bridge (`python3 -m t3bridge --demo`) has a browser tab, an iOS Simulator and an Android Emulator, so Preview can be tried without a T3 server.
- New README screenshots.

**Updating**

From 0.1.1, tap the update line in the thread list. From 0.1.0, see the 0.1.1 notes.

Tested against T3 Code 0.1.11.
