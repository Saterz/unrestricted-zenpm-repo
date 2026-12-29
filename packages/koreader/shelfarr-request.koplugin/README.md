# Shelfarr Request for KOReader

> **For public domain books only.** This plugin is meant to be used only to get public domain books from multiple sources. I do not approve of any piracy. Do not use it to get copyrighted books.

A [KOReader](https://koreader.rocks) plugin for people who run their own book server. Search for a public domain book on your e-reader, request it, choose a version, and have it appear on the device when it is ready.

It works with [Shelfarr](https://github.com/Pedro-Revez-Silva/shelfarr) through its API. This is an unofficial project, not affiliated with Shelfarr or KOReader.

| Search | Choose a version | Ready to read | Settings |
| --- | --- | --- | --- |
| ![Search results for Jane Austen](docs/search.png) | ![Choosing a version of Pride and Prejudice](docs/confirm.png) | ![The new book in KOReader's file browser](docs/arrived.png) | ![The settings screen](docs/settings.png) |

The screenshots show public-domain books from [Project Gutenberg](https://www.gutenberg.org).

## What it does

- Searches your server and requests ebooks.
- Shows the versions the server found, best match first, and lets you pick one.
- Lists your requests and their status.
- Downloads finished books in the background, if you also run the small [book catalog](#2-the-book-catalog-optional).
- Only adds files. It never deletes anything, and books you delete from the device do not come back.

It checks for finished books while KOReader is open and Wi-Fi is on, when Wi-Fi connects, and when the device wakes up. It cannot run while KOReader is closed.

**Tested with** KOReader v2026.07.1 for Linux, against a stand-in for the server. Reports from real e-readers are welcome.

## Install

You need KOReader on your device, a running Shelfarr that the device can reach, and an API token from **Shelfarr > Profile > API tokens** with the scopes `search:read`, `requests:read` and `requests:write`.

### 1. The plugin

**From a plugin store.** Once you have one of these community stores, search it for `shelfarr` and install:

- [App Store](https://github.com/omer-faruq/appstore.koplugin), on the device. If the plugin isn't listed yet, refresh its cache, or use **gear icon > Install plugin from URL** with owner `NunoFilipeSantos` and repository `shelfarr_request.koplugin`.
- [KoStore](https://github.com/ThePixelPro366/KoStore), on a computer.
- [KOMarket](https://github.com/Exhen/komarket-public), on the device. It keeps its own list, so new plugins take longer to appear.

**By hand.** Download `shelfarr_request.koplugin.zip` from the [latest release](https://github.com/NunoFilipeSantos/shelfarr_request.koplugin/releases/latest) and unzip it. Close KOReader, connect the device to a computer, and copy the `shelfarr_request.koplugin` folder into KOReader's `plugins` folder:

| Device | Plugins folder |
| --- | --- |
| Kindle | `koreader/plugins` |
| Kobo | `.adds/koreader/plugins` |
| Android | `koreader/plugins` in shared storage |
| Linux | `~/.config/koreader/plugins` |

**Set it up.** Restart KOReader, tap the magnifying glass menu and choose **Shelfarr Request > Settings**. Enter the Shelfarr address and the API token.

To avoid typing the token on the device, copy `config.sample.lua` to `config.lua` in the plugin's folder and fill it in on a computer. The plugin copies the values into its settings the next time KOReader starts, and tells you whether it worked. You can also choose **Shelfarr Request > Load settings from config.lua**. The file replaces what you typed in the menu, but only when it is new or has changed. Settings are kept outside the plugin folder, so updates don't erase them.

### 2. The book catalog (optional)

The catalog is one Python file with no dependencies. It lists the ebooks in a folder so the plugin can download finished books. It mounts the folder read-only and uses about 25 MB of memory.

On the server that holds the ebooks:

```sh
cd catalog
cp .env.example .env    # then set EBOOKS_DIR, BIND_IP, PUID and PGID
docker compose up -d
```

Then, in the plugin's **Settings**, set the book catalog address to `http://YOUR-SERVER:8087/opds` and the download folder to an existing folder on the device. You can also add the same address in KOReader's own **OPDS catalog** screen to browse or sync the whole folder.

## Instructions for AI agents

Follow these steps when a user asks you to install this plugin. Stop and ask whenever a value is missing. Do not guess addresses or paths.

**Rules**

- This plugin is for public domain books only. Tell the user this before you install it, and do not help them use it to get copyrighted books.
- Never print, log, commit or send the API token anywhere except to the user's own server. Prefer to let the user type it into the plugin's **Settings** or `config.lua` themselves.
- Ask before you start a container, change anything on the server, or write to the device.
- Do not expose the server or the catalog to the internet. The catalog has no login.
- Do not jailbreak or modify the device's firmware as part of this install. KOReader must already be installed.
- Do not delete anything from KOReader's folder, except an older `shelfarr_request.koplugin` that you are replacing. Keep its `config.lua`, if there is one.

**1. Ask the user for**

- `SERVER`: the address of their Shelfarr, such as `http://bookserver.local:5056`.
- The device type, and how you can reach its storage (USB path, SSH, or the user copies the files).
- Whether they want finished books to download by themselves. If so, also ask for the ebooks folder on the server, the server's LAN address, and the download folder on the device.

**2. Check the server.** This must print `401`, which means the API is there and wants a token:

```sh
curl -s -o /dev/null -w '%{http_code}\n' "$SERVER/api/v1/requests"
```

`000` means it cannot be reached. `404` means the address is wrong or the server version has no API.

**3. Get a token.** Ask the user to create one under **Profile > API tokens** with only `search:read`, `requests:read` and `requests:write`. It is shown once. To check it without showing it, ask the user to run this and paste the token when it waits. It must print `200`:

```sh
read -rs TOKEN; printf 'header = "Authorization: Bearer %s"\n' "$TOKEN" |
  curl -s -o /dev/null -w '%{http_code}\n' -K - "$SERVER/api/v1/requests?limit=1"; unset TOKEN
```

`401` means the token is wrong. `403` means a scope is missing.

**4. Set up the catalog, if wanted.** With the user's approval, on the server:

1. Create `catalog/.env` from `catalog/.env.example`. `PUID` and `PGID` must be able to read `EBOOKS_DIR`. Set `BIND_IP` to the LAN address, never `0.0.0.0`.
2. Run `docker compose up -d` in `catalog/`.
3. From another machine on the network, check that this prints `1`:

   ```sh
   curl -s "http://BIND_IP:8087/opds" | grep -c 'urn:ebooks:all'
   ```

**5. Install.** If the user already has a store from [the list above](#1-the-plugin), ask them to install it from there. Otherwise ask them to close KOReader, and copy the `shelfarr_request.koplugin` folder from the latest release into the plugins folder from the table above. The result must be `plugins/shelfarr_request.koplugin/main.lua`, not a folder inside another folder.

**6. Enter the settings.** Either ask the user to fill in **Shelfarr Request > Settings** on the device, or write `config.lua` in the plugin's folder, starting from `config.sample.lua`. It is Lua that returns a table. Leave out `catalog_url` and `download_dir` if the user does not want automatic downloads. `download_dir` must already exist and is a path on the device, such as `/mnt/us/ebooks` on a Kindle or `/mnt/onboard/ebooks` on a Kobo. The plugin reads `config.lua` when KOReader starts, and again only if the file changes or the user chooses **Load settings from config.lua**. Eject the device safely.

**7. Verify with the user.** Ask them to open KOReader, tap the magnifying glass menu, choose **Shelfarr Request > My requests**, and tell you what they see. A list, or "You have no requests yet", means it works. For anything else, use the table below. Do not send a test request without asking, because it starts a real one on their server.

## Troubleshooting

| Message | What to do |
| --- | --- |
| No **Shelfarr Request** entry | Check the folder path in step 5, then restart KOReader. |
| "Shelfarr Request is not set up yet" | Fill in **Settings**. If you used `config.lua`, it may have a typing error such as a missing comma or quote. |
| `config.lua` is ignored | Choose **Load settings from config.lua**, which says what is wrong with the file. |
| "did not accept the token" | Create a new token and enter it in **Settings**. |
| "book server can't be reached" | Check Wi-Fi and the Shelfarr address. Some devices cannot resolve `.local` names, so try the IP address. |
| "To download books, set the book catalog address..." | Fill in both in **Settings**, and create the folder on the device. |
| "book catalog can't be reached" | Check that the container is running and that its address ends in `/opds`. |

## Security

- The token is stored unencrypted on the device, in KOReader's `settings/shelfarr_request.lua`, and in `config.lua` if you used it. If you lose the device, revoke the token on the server.
- Traffic is unencrypted if `server` starts with `http://`. Use it only on a network you trust.
- Anyone on your network can download from the catalog.

## Development

`tests/run.sh` runs the plugin in desktop KOReader against a stand-in server and recreates the screenshots:

```sh
tests/run.sh path/to/koreader-linux path/to/public-domain-epubs
```

Run `git config core.hooksPath .githooks` once per clone. It blocks commits that contain private keys or LAN addresses.

### Releases

1. Update `version` in `shelfarr_request.koplugin/_meta.lua`.
2. Tag the commit with the same number, such as `v1.0.0`.
3. Run `./package.sh` and attach the `shelfarr_request.koplugin.zip` it makes to a GitHub release for that tag.

The repository needs the `koreader-plugin` topic, and the plugin must stay in a folder named `shelfarr_request.koplugin`. Stores use both to find and install it.

## Public domain only

This project exists to make public domain books from multiple sources easier to read on an e-reader. That is its only intended use. I do not approve of any piracy.

The plugin contains no books and no links to any. It cannot tell whether a book is in the public domain, and the rules differ between countries, so check before you request one. You are responsible for what you request.

## License

[MIT](LICENSE)
