# KOReader GitHub Quotes

Automatically sync KOReader highlights and notes over Wi-Fi to a private GitHub repository, rendered into clean Markdown files via GitHub Actions. No server, no USB cables, no subscription.

Works on PocketBook, Kobo, Kindle, Android, and Linux.

## Example output (`2026_book_quotes.md`)

```markdown
# 2026 Book Quotes

## Piranesi
*Susanna Clarke*

> The Beauty of the House is immeasurable; its Kindness infinite.

## Dune
*Frank Herbert*

> I must not fear. Fear is the mind-killer.
>
> Note: Litany against fear
```

You can also switch to per-book files (`books/Dune.md`), YAML frontmatter, chapter headings, Obsidian callouts (`> [!quote]`), and page/date footers by editing a few lines in `.github/workflows/sync-quotes.yml`.

## Setup

### 1. Create your private quotes repository

Click **Use this template > Create a new repository** at the top of this page and set visibility to **Private** (so your highlights and notes stay private).

### 2. Create a fine-grained Personal Access Token

1. Open **GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens**.
2. Click **Generate new token** and set an expiration.
3. Under **Repository access**, choose **Only select repositories** and select your new private quotes repo.
4. Under **Repository permissions**, set **Contents** to **Read and write** (leave everything else off).
5. Generate and copy the `github_pat_...` token.

### 3. Install the KOReader plugin

Download `githubquotes.koplugin.zip` from the [Releases](../../releases) page (or copy `koplugin/githubquotes.koplugin/` from this repo) and unzip it into KOReader's `plugins/` folder:

| Device | Plugin folder | Default books folder (auto-detected) |
| --- | --- | --- |
| **PocketBook** | `/mnt/ext1/applications/koreader/plugins/` | `/mnt/ext1` (SD card: `/mnt/ext2`) |
| **Kobo** | `.adds/koreader/plugins/` | `/mnt/onboard` |
| **Kindle** | `/mnt/us/koreader/plugins/` | `/mnt/us` |
| **Android** | `/sdcard/koreader/plugins/` | `/storage/emulated/0` |

Create your config file from `config.example.lua` at `<koreader>/settings/githubquotes_config.lua` (recommended, survives plugin upgrades) or `githubquotes.koplugin/config.lua`:

```lua
return {
    owner = "your-github-username",
    repo = "your-private-quotes-repo",
    token = "github_pat_replace_me",
}
```

Restart KOReader.

### 4. Test and sync

1. Open **Tools > GitHub Quotes Sync > Test connection** to verify your token, push permission, and local highlight count.
2. Tap **Sync now** to push `data/highlights.json`. GitHub Actions will commit your rendered Markdown files within a minute.

After that, auto-sync runs quietly when you close a book on Wi-Fi and whenever Wi-Fi connects (both can be toggled in the same menu).

## Customizing Markdown output

Edit the `env:` block at the top of `.github/workflows/sync-quotes.yml` directly in GitHub's web UI. Saving that file triggers a re-render automatically.

| Variable | Values | Default |
| --- | --- | --- |
| `LAYOUT` | `yearly`, `books`, `both` | `yearly` |
| `OUTPUT_DIR` | Any relative path in the repo | `.` |
| `CHAPTERS` | `true`, `false` | `false` |
| `FRONTMATTER` | `true`, `false` | `false` |
| `STYLE` | `blockquote`, `callout` | `blockquote` |
| `SHOW_PAGE` | `true`, `false` | `false` |
| `SHOW_DATE` | `true`, `false` | `false` |

### Obsidian preset

```yaml
env:
  LAYOUT: "books"
  OUTPUT_DIR: "."
  CHAPTERS: "true"
  FRONTMATTER: "true"
  STYLE: "callout"
  SHOW_PAGE: "true"
  SHOW_DATE: "true"
```

## Local rendering and tests

`render.py` uses only the Python 3 standard library:

```bash
python3 render.py --dry-run
python3 -m unittest discover -s tests -v
```

## Security note

Your config file sits in plaintext on your e-reader's unencrypted storage. Set an expiration on the fine-grained PAT, revoke it immediately if the device is lost or sold, and do not store other sensitive Actions secrets in your quotes repository.
