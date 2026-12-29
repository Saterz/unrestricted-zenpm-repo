# v2.1.0-rc1 · 2026-12-03

Matches books by embedded Goodreads id/ISBN (from doc_props.identifiers) before falling back to a title/author search - fixes series books with custom sort-order filenames not matching well (see CHANGELOG.md).

# v2.0.0-rc7 · 2026-12-03

Holistic UX pass before finalizing 2.0.0: groups the three sign-in methods and three shelf overrides into submenus, shows the pending queue count, and reorders the menu (see CHANGELOG.md). No behavior changes.

# v2.0.0-rc6 · 2026-12-03

Raises the session-rotation retry cap from 1 to 3, so a fresh sign-in's multi-hop rotation settles within one Test connection call instead of needing a second try (see CHANGELOG.md).

# v2.0.0-rc5 · 2026-12-03

Fixes the no-linked-books fallback reintroducing id 1's infinite loop; now honestly reports a weaker 'reachable only' result instead (see CHANGELOG.md).

# v2.0.0-rc4 · 2026-12-03

Test connection now uses a real linked book id instead of the arbitrary id 1, which was looping forever on its own regardless of cookie freshness (see CHANGELOG.md).
