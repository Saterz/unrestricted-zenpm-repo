# Anki+ plugin for KOReader

KOReader plugin enabling Anki note generation for words looked up in the internal dictionary.

This is a fork of [Ajatt-Tools/anki.koplugin](https://github.com/Ajatt-Tools/anki.koplugin) (AGPLv3
— see `LICENSE`); all credit for the original plugin goes to that project and its contributors.
This fork adds one feature on top: optional sentence translation via the
[DeepL API](https://www.deepl.com/pro-api), documented under [DeepL translation](#deepl-translation)
below. It is independent of, and does not touch, the upstream KOReader-Translator-based
`translated_context_field` feature — you can use either, both, or neither. Everything else
(dictionary lookup, AnkiConnect sync, profiles, offline notes, extensions) behaves exactly like
upstream.

## Installation

1) Install [AnkiConnect](https://ankiweb.net/shared/info/2055492159) to enable this plugin to communicate with Anki.

   **NOTE:** as mentioned in the Anki-Connect [documentation](https://foosoft.net/projects/anki-connect/), you will not be able to connect to Anki-Connect from your e-reader without updating the default settings.

   > By default, Anki-Connect will only bind the HTTP server to the 127.0.0.1 IP address, so that you will only be able to access it from the same host on which it is running.
   > If you need to access it over a network, you can change the binding address in the configuration.
   > Go to Tools->Add-ons->AnkiConnect->Config and change the “webBindAddress” value.
   > For example, you can set it to 0.0.0.0 in order to bind it to all network interfaces on your host. This also requires a restart for Anki.

2) Download the plugin, unzip it in the `koreader/plugins` directory, make sure the folder is named `ankiplus.koplugin`, this is necessary for KOReader to load it.

   Alternatively, use KOReader's built in SSH server:

   ```sh
   git clone "<this repo's URL>" ./ankiplus.koplugin
   sshfs -p 2222 root@<IP-address>:/mnt/onboard/.adds/koreader <local_folder>
   # be careful to not add a trailing / to the source directory, this creates the folder on your device
   rsync -Pruv --exclude=".git/" ./ankiplus.koplugin <local_folder>/plugins/
   ```

## Quick start (step by step)

This walks through everything needed to go from a fresh install to actually creating cards,
including the two translation features added by this fork.

### 1. Connect the plugin to Anki

1. Make sure AnkiConnect is installed and reachable (see [Installation](#installation) above).
2. On the device: **Search icon (🔍) → Settings → Anki Settings → "anki-connect settings"**.
3. Enter the AnkiConnect URL (e.g. `http://192.168.1.xxx:8765`) and, if you configured one, the
   API key. Tap **"Test"** — it should say "Connection succesful!". If not, fix the URL/network
   before continuing (nothing else will work until this passes).
4. Tap **"Save"**.

### 2. Create a profile

A profile tells the plugin which Anki deck/note type/fields to use. Nothing works without one.

1. **Anki Settings → Edit profiles → "Create new profile"**, give it a name.
2. Tap into the new profile and set these **4 required** fields (the plugin refuses to use a
   profile missing any of them, and will show an error rather than crash if you try):
   - **Anki Deckname** — an existing deck name in your Anki collection (case-sensitive; use `::`
     for subdecks, e.g. `Japanese::Mining`).
   - **Anki Note Type** — an existing note type name (e.g. `Basic`, or a custom one — see step 3
     if you're using `Basic` and want translations too).
   - **Word Field** — the field on that note type that should receive the looked-up word/phrase
     (e.g. `Front`).
   - **Glossary Field** — the field that should receive the dictionary definition (e.g. `Back`).

   To find your actual deck/note-type/field names: on your computer, open Anki → **Browse** for
   deck names, or **Tools → Manage Note Types → (select type) → Fields...** for field names.

3. Optional fields, same profile, same way (tap each, type the field name):
   - **Context Field** — sentence the word occurred in.
   - **Translated Context Field** — required by *both* translation features below (Google
     Translate-powered); see the next section below if your note type doesn't have a spare field
     for this.
   - **Metadata Field**, **Forvo Audio Field**, **Image Field** — see [Features](#features) below.
   - **Previous/Next Sentence Count** — how many sentences of context to auto-include (default 1
     each).

### 3. If you're using the `Basic` note type and want translations

`Basic` only has `Front`/`Back` — no spare field for a translation. Recommended: clone it rather
than editing it directly, so any other cards using plain `Basic` elsewhere aren't affected.

1. On your computer, in Anki: **Tools → Manage Note Types → select "Basic" → Clone**.
2. Select the clone → **Rename** → e.g. `Basic + Translation`.
3. Still selected → **Fields... → Add** → name it e.g. `Translation` → **Save**.
4. **Easy to miss:** adding the field alone doesn't make it appear on the card — you also need to
   edit the template. Still selected → **Cards...** → in the **Back Template**, add somewhere
   (e.g. at the bottom): `<br>{{Translation}}` → save and close.
5. Back on the device, in your profile: set **Anki Note Type** to `Basic + Translation` (not plain
   `Basic`), and **Translated Context Field** to `Translation`.

### 4. Set your translation target language (Google Translate)

This is a native KOReader setting (not specific to this plugin), and applies to both translation
features below.

1. **Search icon (🔍) → "Translation settings"** (in the same menu tab as search/dictionary
   settings, separate from "Anki Settings").
2. Tap **"Translate to: ..."** at the bottom, pick your language. This is saved globally — you
   won't be prompted again.
3. Other options in that same menu, if relevant: "Translate from book language" (use the book's
   metadata language as source when available), "Auto-detect source language" (on by default),
   "Show romanizations" (Latin transliteration for non-Latin scripts).

### 5. Optional: set up DeepL instead of, or alongside, Google Translate

DeepL is a *separate*, independent translation feature — see [DeepL translation](#deepl-translation)
below for full setup (API key, Free/Pro endpoint, target language, `deepl_field`). It's off by
default. You don't need it at all if Google Translate (step 4) is enough for you.

### 6. Using it while reading

- **Single word → dictionary card:** tap a word → dictionary popup opens → tap **"Add to Anki"**.
- **Preview a translation before saving:** in that same popup, tap **"Preview Translation"**
  instead — shows the original sentence and its translation side by side; only tapping
  **"Add to Anki"** in that dialog actually creates the note (needs `translated_context_field`
  set — you'll be told if it isn't). **"Close"** just dismisses it, nothing is saved.
- **Translate a phrase without any dictionary lookup:** drag-select a phrase/sentence → in the
  small toolbar that pops up (Highlight / Wikipedia / Dictionary / Translate / Search) → tap
  **"Translate"** → shows original + translation. This is a free "what does this mean" lookup —
  it does **not** require any Anki configuration to use. Tapping **"Add to Anki"** in that dialog
  creates a minimal card (just the phrase + translation); **"Close"** just dismisses it.
- **Long-press "Add to Anki"** for extra options: custom tags, custom context (manually pick how
  many sentences/characters before/after), undo the last card, or change profile. See
  [Extra options](#extra-options) below.
- **Offline:** if AnkiConnect wasn't reachable when you added a card, it's queued locally.
  **Anki Settings → "Sync (N) offline note(s)"** pushes them once you're back online.

### Troubleshooting

- **"Set 'Translated Context Field' on this profile first"** — expected if you haven't done step
  3/2 above; it just means the plugin doesn't know which field to save the translation into. You
  can still preview translations freely; this only blocks the *save* step.
- **A new field doesn't show up when reviewing the card** — you likely added the field in Anki but
  didn't add it to the card template (see step 3.4 above).
- **"The following required configuration options are missing: ..."** — your profile is missing
  one of the 4 required fields (step 2); fill them in via **Anki Settings → Edit profiles**.

## Usage

When the plugin has been installed succesfully, there will be an extra button present on the reader's dictionary popup window, allowing the user to create an Anki note.

The plugin can be configured via the menu, under Search (looking glass icon) - Settings - Anki Settings. This is where you configure the anki-connect URL and optional [API key](https://git.sr.ht/~foosoft/anki-connect#authentication).


![image](https://user-images.githubusercontent.com/34285115/228915515-b6d3eef6-d9e3-4899-9922-db040a29f2b3.png)

When pressed, the add-on will generate a note for the looked up word.

![image](https://github.com/Ajatt-Tools/anki.koplugin/assets/34285115/641bbb46-d23f-488f-9c1a-72c2e9db4125)

## Features
The information extracted from the dictionary and book is sent to separate fields on the note.

Below is a list of all fields, along with the setting that defines which field on your note it ends up on.
These settings are configured via a user profile, see [Profiles](profiles/README.md) for more info.

<details>
  <summary>Available fields</summary>
  
  #### Selected word (`word_field`)
  The word selected in the book.
  #### Sentence context (`context_field`)
  The full sentence that the word occured in, extracted from the book.
  #### Translated Sentence (`translated_context_field`)
  The translation of the sentence context mentioned above. The target language is inherited from the translation settings in KOReader itself.
  #### DeepL Translation (`deepl_field`)
  A second, independent translation of the sentence context, via the DeepL API. See [DeepL translation](#deepl-translation) below for setup.
  #### Previous sentence count (`prev_sentence_count`)
  Define the amount of sentences which should be prepended to the word you looked up. Set this to `1` to have it complete the sentence the word occured in.
  #### Next sentence count (`next_sentence_count`)
  Define the amount of sentences which should be appended to the word you looked up. Set this to `1` to have it complete the sentence the word occured in.
  
  
  The exact context stored can be modified by pressing and holding the 'Add to Anki' button, and choosing the 'custom context' entry on the menu that pops up.
  
  #### Dictionary definition (`def_field`)
  The dictionary entry that was selected when pressing the button.
  #### Audio (`audio_field`)
  The plugin will query Forvo to get audio for the lookupword. The language used is determined by the dictionary's language, or by the book's language as fallback.
  #### Metadata (`meta_field`)
  Some information about the book: author, title and page number.
  
  This info is retrieved from the EPUB's metadata, or by parsing the filename with a Lua pattern (`"^%[([^%]]-)%]_(.-)_%[([^%]]-)%]%.[^%.]+"`)
  
  The pattern expects filenames with the following format: `[Author]_Title_[extra_info].epub`. The extension can be anything.
</details>

### Offline usage
Notes are saved locally on the device when the remotely running Anki isn't available. When it becomes available again, the user will be reminded they have unsynced notes. 

This can also be done manually through the aforementioned settings.

### Preview Translation

Alongside "Add to Anki", the dictionary popup also has a **"Preview Translation"** button (fork
addition). It translates the sentence context via KOReader's own translator (Google Translate —
the same engine/settings used by `translated_context_field`, see [Translated Sentence](#translated-sentence-translated_context_field)
above; not DeepL), and shows both the original text and the translation side by side, so you can
actually judge whether it's a good translation instead of just reading the output blind. This is
a pure "what does this mean" lookup — it does **not** require any Anki profile/field to be
configured, so you can use it purely to check meaning and never save anything. Only if you tap
"Add to Anki" in that preview does it check that `translated_context_field` is set on the active
profile (prompting you to set it if not) and create the note; tapping "Close" just dismisses it.

### Translate a phrase directly (no dictionary lookup)

For translating a selected phrase/sentence as-is, rather than looking a word up in the dictionary:
drag-select the phrase, and in the small toolbar that pops up (Highlight / Wikipedia / Dictionary
/ Translate / Search), tap **"Translate"** (fork addition, added at the end of that row). This
translates *exactly* the text you selected (via Google Translate, same as above) — unlike
"Preview Translation" in the dictionary popup, it does not expand to the surrounding sentence and
does not involve a dictionary definition at all. Like "Preview Translation", this works with zero
Anki configuration — it's a standalone meaning-lookup for any selected phrase. Original text and
translation are both shown; tapping "Add to Anki" only then checks for `translated_context_field`
and creates a minimal note with just `word_field` (your selected phrase) and
`translated_context_field` (the translation) — every other field (`def_field`, `context_field`,
audio, metadata, etc.) is left blank, since there's no dictionary lookup in this flow. Tapping
"Close" just dismisses the preview.

### Extra options

As mentioned earlier, when pressing and holding the 'Add to Anki' button, a separate menu is shown:

![image](https://github.com/Ajatt-Tools/anki.koplugin/assets/34285115/932df377-c9fe-4083-8964-8536780b2920)

##### Custom tags
This allows the user to allows the user to create a card with custom tags.
##### Custom context
By default, the complete sentence the word occured in is stored on the note. In cases where this is too little or too much context, the user can modify it by pressing this button. This pops up a menu where the exact amount of text can be selected.
#### Undo latest note
It's also possible to undo the creation of the latest card, which can be handy when deciding you want to add some extra context to the note.
#### Change profile
Link the currently opened document with a different user profile.

## Configuration

Configuration is done by defining profiles, See [Profiles](profiles/README.md) for more info. This can also be done through the menu settings

When editing a profile which is *not* the default one, it's possible to 'unset' a setting (meaning it falls back on whatever is present in the `default.lua` profile). This is done by pressing and holding the setting you would like to reset.

## DeepL translation

This fork can optionally send the sentence context to [DeepL](https://www.deepl.com/pro-api) and
store the translation on the note, using its own field (`deepl_field`) separate from the
upstream `translated_context_field`.

To use it, **all** of the following must be true:

1. You have a DeepL API key (Free or Pro account) and have entered it under Search (looking glass
   icon) → Settings → Anki Settings → **DeepL Settings** → "DeepL API key / target language".
2. A target language is set in that same dialog (e.g. `EN-US`, `DE`, `JA`). The source language is
   always auto-detected by DeepL; there's nothing to configure for it.
3. "Use Pro endpoint" is toggled to match your DeepL account type (off = Free/`api-free.deepl.com`,
   on = Pro/`api.deepl.com`). Using the wrong one for your account will fail every request.
4. "Enable DeepL translation" is toggled on. **This is off by default** — DeepL translation is
   opt-in, since enabling it means sentence text starts being sent to a third-party API.
5. The active profile has `deepl_field` set to an Anki field name (e.g. `SentenceTranslation`) on
   its note type.

If any of these aren't set, the field is simply left empty and no request is made — note creation
is never blocked by missing DeepL configuration.

Translation happens automatically when you press "Add to Anki" (or use "Add with custom context"),
using the same context text as `context_field`/`translated_context_field`. Repeated calls for the
same text and target language within a session (e.g. re-saving a note after adding custom tags) are
served from an in-memory cache rather than re-querying DeepL.

If the DeepL request fails for any reason (no internet, invalid key, quota exceeded, rate limit,
DeepL downtime), a short on-screen message is shown, the DeepL field is left empty on that note,
and note creation / AnkiConnect sync proceeds normally — a DeepL problem never blocks the rest of
the plugin.

**Security note:** like the AnkiConnect API key, your DeepL API key is stored **in plaintext** in a
KOReader settings file on-device (`settings/anki_deepl.lua`). Anyone with filesystem access to your
device can read it. Do not use this plugin with a DeepL key you can't afford to have exposed if your
device is lost, stolen, or backed up somewhere insecure.

## FAQ

<details>
  <summary>Plugin can't detect the language of the word</summary> 
  When the user has defined a value for the `audio_field` in the config, the plugin needs to know the language of the word you looked up, so it can look for the correct audio file.


  It looks for this language in 2 places
  - Stardict's `.ifo` file
  
    Each dictionary installed has its own folder consisting of, among other files, an `.ifo` file with some info about this dictionary, looking something like this:
    ```
    StarDict's dict ifo file
    version=2.4.2
    wordcount=18244
    idxfilesize=405703
    bookname=Dutch-English dictionary
    date=2009.01.30
    sametypesequence=x
    description=Copyright: Converted by swaj under GNU Public License; Version: 1.1
    ```
    In this case (Dutch-English), add the following line: `ifo_lang=nl-en` (just `ifo_lang=nl` would work too).
  
    This field is parsed by KOReader, and used by this plugin when available. This should already be present for dictionaries downloaded internally.
  
  - the language of the document
  
    In some documents, like `.epub` files, it is possible to define the language of the text with it. When this info is available, the plugin will use it.
  
    KOReader also allows you to edit a document's metadata manually, by opening the top menu > Hamburger menu > Book information > Tap and hold "Language" > Set custom.
  
    The expected format of this language is, like above, the ISO2 code. For example, to specify French, fill in 'fr'
  
  If you don't care about having audio, you can leave the `audio_field` blank. This will cause this step to be skipped completely.
    
</details>
