# Send to Telegram

Send quick notes and book highlights from KOReader directly to a Telegram
bot of yours. The plugin adds two entry points:

- a single **Send note to Telegram** item under the *Tools* menu, which
  opens a small writing screen, and
- an optional **Send to Telegram** button inside the highlight popup, so
  that any selected book text can be shipped to your bot with an
  optional comment.

Multiple bots can be declared in the configuration file, the active one
is picked from the gear icon on the writing screen, and messages that
are composed while Wi-Fi is off are held and flushed automatically as
soon as the device comes online again.

---

## 1. Create a Telegram bot

You only need the Telegram app on your phone to complete these steps.
No command line, no account on any other service.

1. Open Telegram and search for the user **@BotFather**
   (blue check mark, "Telegram's official bot"). Tap **Start**.
2. Send the message `/newbot`.
3. BotFather asks for a *name* (anything, e.g. "My reading notes") and
   a *username* that must end with `bot`
   (e.g. `myreadingnotes_bot`).
4. When the name is accepted, BotFather replies with a long string that
   looks like
   `123456789:AAEXAMPLETOKENREPLACEWITHYOURS`.
   That string is your **bot token**. Keep it private: anyone who has it
   can send messages as your bot.

> Tip: you can run `/mybots` in the chat with BotFather at any time to
> get the token back, and from there edit the bot's picture, name or
> description.

### Start the bot once

Before the bot can send you a message, **you must talk to it first**.
Telegram blocks bots from contacting a user who has never opened the
conversation.

1. Open Telegram, search for the username you just chose
   (`t.me/myreadingnotes_bot` in the example above).
2. Open the chat and press **Start** (or send any message).

That single tap is all it takes. If you forget it, the plugin will
report *"Forbidden: bot can't initiate conversation with a user"* when
sending.

---

## 2. Find your chat id

The plugin needs to know *who* to deliver the note to. That "address"
is your Telegram **chat id** (a numeric id, not your username).

The easy way:

1. In Telegram search for **@userinfobot** and open the chat.
2. Tap **Start** or send any message.
3. The bot replies with a short profile block that starts with
   `Id: 987654321`. Copy that number.

If you want notes delivered to a **group** or **channel** instead of
your personal chat:

1. Add your own bot to the group/channel.
2. In that group, add `@getidsbot` (or the built-in `@userinfobot`)
   and send any message.
3. Copy the group id (groups and channels have negative ids, e.g.
   `-1001234567890`). Put that number into `chat_id`.

---

## 3. Configure the plugin

The plugin reads its configuration from a Lua file inside the plugin
folder. You only edit it once, from your PC.

1. On the reader, open **Tools → Send note to Telegram** *once*. This
   makes sure the plugin folder is discovered.
2. On your computer, copy
   `send2telegram_configuration.sample.lua` to
   `send2telegram_configuration.lua` in the same folder.
3. Open the copy in any text editor and replace the placeholders with
   your own values:

   ```lua
   local CONFIGURATION = {
       default_bot = "personal",

       bots = {
           personal = {
               name    = "My notes bot",
               token   = "123456789:AAEXAMPLETOKENREPLACEWITHYOURS",
               chat_id = "987654321",
               parse_mode = "HTML",
           },
       },
   }

   return CONFIGURATION
   ```

4. Save and copy the file back to the reader (the plugin folder is
   `koreader/plugins/send2telegram.koplugin/`).

### Multiple bots

You can define as many bots as you want under the `bots = { ... }`
table. Each entry has its own token and `chat_id`. The active bot is
the one named in `default_bot` (or the first one defined if that key
is missing); you can switch bots at any time from the gear icon on
the note screen, or from *Tools → Send note to Telegram → Settings*.

Use this to route notes for different purposes to different chats —
for example a personal "scratch pad" bot and a shared "book club" bot.

### Parse mode

Each bot entry may declare a `parse_mode` field:

- `"HTML"` (default in the sample): notes support basic HTML such as
  `<b>`, `<i>`, `<code>`, `<blockquote>`. The plugin escapes any
  HTML-sensitive characters in book excerpts automatically.
- `"MarkdownV2"`: Telegram's stricter Markdown flavour. You are
  responsible for escaping reserved characters.
- `nil` / omitted: the message is sent as plain text.

---

## 4. Using the plugin

### Send a free-form note

*Tools → Send note to Telegram* opens a small writing screen titled
after the active bot ("Send to My notes bot"). Type the note and tap
**Send**. If the reader is offline you get a one-line notice that the
note is queued, and it will leave as soon as the device reconnects.

### Send a book excerpt

1. Select text in the book as you usually would.
2. In the highlight popup, tap **Send to Telegram**.
3. A writing screen opens with the quoted excerpt shown above the
   input box. Optionally type a comment.
4. Tap **Send**.

The message that lands in Telegram looks like:

```
📖 Book title — Author · p.42/320

<quoted excerpt>

your comment
```

The book header can be turned off from the gear icon (*"Include book
title/page"*) for users who prefer to keep the note minimal.

### Quick-switch bots

On the writing screen, tap the gear icon at the top-left corner.
A small pop-up shows every bot configured in
`send2telegram_configuration.lua`; tap one to make it active. The
title of the note screen updates immediately, so you always know
which bot is going to receive the message.

### Hide the highlight button

If you do not like the extra entry in the highlight popup:

- either open *Tools → Send note to Telegram → Settings* and toggle
  **Show button in highlight menu** off,
- or use the same toggle from the gear icon's quick-settings screen.

The setting takes effect immediately.

### Test a bot

*Tools → Send note to Telegram → Settings → Test active bot connection*
sends a `getMe` call to Telegram and reports whether the token works
and what the bot's username is. Use this after editing the config
file to make sure the token is valid before you try to send a real
note.

---

## Troubleshooting

| Symptom                                                         | Likely cause                                                  |
|-----------------------------------------------------------------|---------------------------------------------------------------|
| `Telegram API error 401: Unauthorized`                          | Token wrong or deleted in BotFather.                          |
| `Telegram API error 400: chat not found`                        | `chat_id` wrong, or you forgot to press *Start* on your bot.  |
| `Telegram API error 403: bot was blocked by the user`           | You blocked your own bot in Telegram; unblock it.             |
| `Telegram API error 403: bot is not a member of the ...`        | Add the bot to the group/channel it is supposed to post to.   |
| `Network error: ...`                                            | No Internet connection, or Telegram is unreachable.           |
| "Offline — the note will be sent once online."                  | Expected. The note is queued and leaves once Wi-Fi is back.   |

If a note should have been sent but never shows up:

1. Check the active bot via the gear icon — it might be pointing at
   a different Telegram chat than you expected.
2. Re-run *Settings → Test active bot connection*. A failure there
   means the problem is with the configuration file, not with the
   plugin.

---

## Files

| File                                       | Purpose                                           |
|--------------------------------------------|---------------------------------------------------|
| `main.lua`                                 | Plugin entry point, menu and highlight wiring.    |
| `_meta.lua`                                | Plugin metadata (name, description, version).    |
| `send2telegram_configuration.sample.lua`   | Copy this to `send2telegram_configuration.lua`.   |
| `send2telegram_configuration.lua`          | Your private config (not shipped).                |
| `send2telegram_api.lua`                    | Telegram Bot API HTTP client.                     |
| `send2telegram_note_dialog.lua`            | Note composer widget and message builder.         |
| `send2telegram_settings.lua`               | Settings menu and quick-settings pop-up.          |

## Credits
This project was created with assistance from Windsurf (AI).