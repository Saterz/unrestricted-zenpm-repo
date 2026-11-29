# Paperless Export for KOReader

A lightweight KOReader plugin that exports book highlights, clippings, and personal notes directly to your self-hosted **Paperless-ngx** instance as clean, formatted Markdown documents.

---

## Features

* **One-Click Export:** Seamlessly send all highlights and annotations of the active book to Paperless-ngx.
* **Automatic Metadata:** Extracts the author and assigns them automatically as the Paperless *Correspondent*.
* **Smart Deduplication:** Re-exporting an updated book replaces older notes without creating duplicates.
* **Network-Aware:** Leverages native KOReader network handling (prompts to enable Wi-Fi if offline).
* **Safe Execution:** Robust runtime error handling to prevent e-reader freezes or UI crashes.
* **Workflow-Ready:** Integrates directly with Paperless-ngx Workflows for automated tagging and categorization.

---

## Installation

1. Download the latest release or clone this repository.
2. Connect your e-reader to your computer (e.g. via USB, FileBrowserPlus, or SSH).
3. Copy the entire folder into your KOReader plugins directory:
   `koreader/plugins/paperless_export.koplugin/`
4. Restart KOReader.

---

## Configuration

1. In KOReader, open the top menu and navigate to **Tools ➔ Paperless Export ➔ Settings**.
2. Fill in your instance details:
   * **Paperless URL:** Your instance address (e.g. `https://paperless.yourdomain.com` or `http://192.168.1.100:8000`).
   * **API Auth Token:** Your Paperless API token (found in Paperless under *User Profile ➔ API Tokens*).
3. Tap **Save**.

---

## Usage

1. Open any document or e-book with highlights/notes in KOReader.
2. Open the top menu: **Tools ➔ Paperless Export ➔ Export current book clippings**.
3. KOReader will connect to your network, prepare the markdown payload, and ingest the notes into Paperless-ngx.

---

## Paperless-ngx Automated Workflow (Recommended)

To automatically assign tags (e.g., `KOReader` or `Book Notes`) and document types to incoming notes:

1. In Paperless-ngx, go to **Manage ➔ Workflows ➔ Add Workflow**.
2. **General:** Set a name (e.g., `KOReader Notes Ingestion`).
3. **Trigger:**
   * **Type:** `Document added`
   * **Sources:** `API` (and consumption directory)
   * **Filter Rules:**
     * `Filename` ➔ `Starts with` ➔ `Notes - *.md `
     * `Matching Algorithm` ➔ `None`
4. **Actions:**
   * **Assign Tags:** Add your preferred tag (e.g. `KOReader`).
   * **Assign Document Type:** Select `Note` or `Book Note`.
5. Click **Save**.

---

## Screenshots

<p align="center">
  <img src="docs/images/koreader-menu-1.png" width="400" alt="KOReader Export Menu" />
  <img src="docs/images/koreader-menu-2.png" width="45%" alt="KOReader Settings" />
</p>

### Formatted Notes in Paperless-ngx

<img src="docs/images/paperless-1.png" width="400" alt="KOReader Export Menu" />
<img src="docs/images/paperless-2.png" width="45%" alt="KOReader Settings" />

---

## License

Distributed under the MIT License. See `LICENSE` for more information.