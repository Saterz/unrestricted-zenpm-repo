# Literotica for KOReader

This plugin imports a publicly accessible Literotica story from its URL and saves an EPUB in `books/Literotica/` under KOReader's file-manager home folder. Use **Tools → Literotica → Import story from URL** to download a story, or choose **Open Literotica downloads** to browse the saved files.

The plugin validates the URL host, uses the story API for metadata and initial content, and retrieves remaining pages from the public HTML story pages. The API's current `page` query parameter can repeat the first page, so the plugin does not rely on it for pagination. It preserves basic text formatting and embeds the title, author, description, and source URL in EPUB metadata. Downloads are sequential and paced; the progress dialog can be tapped to cancel.

Story text is only retrieved when the supplied URL is publicly accessible. The plugin does not sign in, bypass paywalls, or circumvent access controls. Literotica's API is unofficial and may change.

## Installation

Copy `literotica.koplugin/` into KOReader's `plugins/` directory and restart KOReader. The plugin stores download history in KOReader's settings directory and writes EPUB files in the home folder's `books/Literotica/` directory.
