# SyncNotes Plugin for KOReader

![Lua](https://img.shields.io/badge/Lua-5.1%20%7C%205.5%20%7C%20LuaJIT-blue?logo=lua)
![KOReader](https://img.shields.io/badge/KOReader-Plugin-green)
![GitHub Sync](https://img.shields.io/badge/GitHub-API_Integration-181717?logo=github)

KOReader plugin for synchronizing Markdown notes and folder hierarchies from a private GitHub repository directly over Wi-Fi.

## Synchronization Protocol & Architecture

`syncnotes.koplugin` uses the GitHub REST API (Git Trees endpoint) to implement differential synchronization:

1. **Remote Manifest Fetch**: Queries `GET /repos/{owner}/{repo}/git/trees/{branch}?recursive=1` using HTTPS to retrieve all file paths and SHA-1 blob hashes in the remote repository.
2. **Differential Comparison**: Compares the remote tree against the local ledger (`.sync_manifest.json`):
   - **Created Files**: Remote files absent from the local manifest are downloaded via the raw blob API.
   - **Updated Files**: Remote files with differing SHA hashes overwrite existing local copies.
   - **Deleted Files**: Local files no longer present in the remote tree are deleted from the device filesystem.
3. **Atomic Manifest Update**: The local `.sync_manifest.json` ledger is written upon successful transfer completion.

## Security & Credentials

Authentication uses a GitHub Personal Access Token (PAT):
- Use a **Fine-Grained Personal Access Token** scoped strictly with **Read-Only access** for **Repository Contents** on the target repository.
- Tokens are stored locally under KOReader's private settings directory.

## Installation & Configuration

1. Copy `syncnotes.koplugin` to the KOReader plugins directory:
   ```bash
   cp -r syncnotes.koplugin /mnt/kobo/.adds/koreader/plugins/
   ```
2. Restart KOReader and enable the plugin under **Tools → Plugin management**.
3. In KOReader, configure repository target:
   - **Tools → Sync Notes → Configure Repo**: Enter `owner/repo@branch` (e.g. `denialbb/notes@main`).
   - **Tools → Sync Notes → Set/Change Token**: Enter your GitHub access token.

## Operations & Error Handling

- **Sync Now**: Connects to active Wi-Fi, fetches the remote tree, downloads changes, and updates the local note tree.
- **Open Notes Folder**: Opens KOReader's file manager at the synchronized notes root.
- **Error Conditions**:
  - `401 Unauthorized`: Token is invalid or expired.
  - `404 Not Found`: Configured repository or branch does not exist.
  - `Network Timeout / DNS Failure`: Network connection failure handled gracefully with UI error notification without interrupting KOReader execution.

