# v1.3.0 · 2026-12-31

- **Open articles with the full text.** A new option, off by default, gets the whole article from its page each time you open a story. If the page has nothing more, the text of the feed opens.
- **Icons above the article**: full text, open original, favorite and mark as unread. The name of the feed, the date and the time now come before the title.
- **Feed logo in the articles.** Another new option, off by default.
- **Full text from link sites.** On sites like Menéame, whose pages only have a summary and comments, Full text now follows the link to the original story in the feed. It still does not work on every site.

ZenPM offers the update after refreshing the sources. By hand, replace `kofreshrss.koplugin` in the `plugins` folder and restart KOReader. Your account and articles are kept.

# v1.2.0 · 2026-12-31

- **Full text.** Many feeds only send the first lines. The new “Full text” button below an article fetches its page, keeps only the article and saves it for offline reading. “Feed text” goes back. It is also in the menu at the end of an article and when you hold a story in the list. It does not work on every site: some block it or need JavaScript or a subscription.
- It also works with old `http://` links, which are opened with HTTPS, and with pages that have moved.

It installs over the previous version and keeps your settings and articles.

# v1.1.1 · 2026-12-31

KO FreshRSS is now called **KO FreshInk**, so it is not mistaken for an official FreshRSS project. Nothing else changes: it installs over the previous version and keeps your settings and articles. The folder is still `kofreshrss.koplugin`.

# v1.1.0 · 2026-12-31

Works with servers without HTTPS. Enter an address that starts with `http://` and the plugin warns you before it connects, because the password travels unencrypted. Best kept to your home network or a VPN.

# v1.0.0 · 2026-12-30

First release. Reads FreshRSS articles offline in KOReader and syncs read and favorite states. Available in English, Spanish and Catalan.
