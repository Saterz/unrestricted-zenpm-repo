# v0.5.0 · 2026-11-19

**New**

- **Page-turn buttons** (#6): on Kobos that have them, the buttons scroll the page one screen down or up, like a swipe. I don't own a Kobo with buttons, so please report how it works for you.
- **Modern page layouts.** Many current sites lay out wrongly on the 2013 engine in the Kobo firmware. The browser now rewrites newer page styles (selectors, media query ranges, two-value overflow) into ones that engine understands, so menus, columns and headers land where they should.
- **Site menu.** When a site's own menu button can't work, the browser lists that menu's links instead.
- **Links that rely on a site script** open anyway when the script can't run.
- **Back gesture:** a round arrow shows while an edge swipe is held, and swipes from the edge are caught more reliably.
- **Dark pages are shown black on white**, which reads better on e-ink.
- **Local storage** is on, and the browser fills in several newer JavaScript features sites expect.
- **Menu** opens faster and stays responsive while a page is loading.
- **Memory guard:** a page that grows too large is stopped before it can freeze the Kobo.
- **Other Kobo models.** KOReader now tells the browser about the model it runs on (touch panel, Wi-Fi interface, light, screen density), interface sizes follow the screen's dpi, and Phoenix touch panels are read. On Elipsa and Sage the plugin says the browser is not supported instead of starting one that shows nothing. See the model table in the README. Only the Clara BW is tested by me; the Libra Colour is reported working.
- **Device info for a bug report** in KOReader's Web browser menu: one screen with everything worth pasting into an issue.

**Fixes**

- Address bar: clean refresh when the last character is deleted.
- Ad blocking: the empty boxes pages reserve for ads are hidden.
- Touch: the first finger is whichever one goes down first.
- Script errors are written to the log without the page's address.

**Install:** download `kobo-webbrowser.koplugin-0.5.0.zip` below and unpack it over `.adds/koreader/plugins/`, then restart KOReader.

# v0.4.1 · 2026-11-15

**Fixes**

- **Kobo Libra Colour: touch.** Taps did nothing on the Libra Colour (#3). Its touch panel reports touches differently from the Clara BW's, and the browser read every tap as a two-finger gesture. Both panel types are now understood, and the touch orientation for the Libra Colour is set automatically, so the replacement `run.sh` from the issue is no longer needed. I can't test on a Libra Colour myself: please report back in #3 whether it works for you.
- Keyboard: delete-to-start-of-line clears everything before the cursor; the status line shows the page title again after Stop.
- Wake screen: the reconnect box sits below the page picture, with Close browser / Offline copy buttons.

**New**

- **Downloads:** tap a link to a book or document (PDF, EPUB, CBZ, DjVu, FB2, MOBI and the other formats KOReader opens) and it is saved to your library folder; you can open it in KOReader right away.
- **Page overview** (experimental, off by default; switch in KOReader's Web browser settings): every screen of the page as a small picture, tap one to jump there.

**Install:** download `kobo-webbrowser.koplugin-0.4.1.zip` below and unpack it over `.adds/koreader/plugins/`, then restart KOReader.

# v0.4.0 · 2026-11-12

Install: unzip `kobo-webbrowser.koplugin-0.4.0.zip` into `.adds/koreader/plugins/` and restart KOReader. Your bookmarks, history and settings are kept.

**New**
- Comics and manga: on a page of pictures, Save makes a CBZ comic (grayscale, sized for the screen, tall strips split into pages). On a list of chapters, save them as one comic or one per part.
- KOReader's own keyboard for all typing, straight into the page or address bar, with a web row (. / .com Enter). Tap the page to finish.
- KOReader turns with the browser, so its menu and keyboard match a rotated page.
- Minimize: step out to KOReader and resume on the same page from Tools → Web browser.
- Share: the page's address as a QR code for your phone.
- Hold the Menu button for a quick action (Reader mode by default).
- Text size is one button with a small bar along the bottom.
- Rotate screen offers all four orientations.
- Icons from KOReader's own set throughout.
- Settings submenu in Tools → Web browser: keep the browser's orientation, start the phone link with the browser, use the browser's own keyboard, type in a bar above the keyboard, hold Menu action.

**Better**
- Send to Kobo only runs once you open From phone; Minimize keeps it on, Stop turns it off.
- The Menu is regrouped into full rows with one text size; "Read in KOReader" is now Reader mode.
- Close web browser also ends a minimized session.

**Fixed**
- Contents jumped about half way to the heading.
- Long button labels were cut off.
- After sleeping in landscape, rotating could stop the screen from updating.
- The browser kept running in the background if KOReader restarted while it was open.

# v0.3.1 · 2026-11-12

Install: unzip `kobo-webbrowser.koplugin-0.3.1.zip` into `.adds/koreader/plugins/` and restart KOReader. Your bookmarks, history and settings are kept.

**New**
- Modern page styles: pages written for current browsers are translated on the fly for the firmware's 2013-era engine (prefixed transforms and flexbox, CSS variables, min()/max()/clamp()), so slide-in menus stay hidden and layouts hold together. Turn it off under Tools → Web browser → Fix modern page styles if a page looks worse.

**Fixed**
- Wide pages (for example with a big table) could open scrolled sideways, cutting off the start of every line.
- A series whose parts are named rather than numbered came out in alphabetical order; it now keeps the order the page lists them in.
- A rare crash when the browser closed while images were still loading.

# v0.3.0 · 2026-11-12

Install: unzip `kobo-webbrowser.koplugin-0.3.0.zip` into `.adds/koreader/plugins/` and restart KOReader. Your bookmarks, history, home page and text size are kept when you update over 0.2.0.

**New**
- One-row toolbar (Back, Fwd, address, Menu). The Menu groups everything into Go to, This page and Settings.
- Bookmarks, a home page of your choice, and browsing History (can be turned off). Both lists are also in KOReader's menu under Web browser, to open the browser straight onto a page. Long-press Web browser to open it right away.
- Read in KOReader: open the article, or a whole series, as a temporary book in KOReader. Closing it deletes it and asks whether to go back to the browser.
- Save a whole series: on a page that lists the parts of a series, Save fetches every part into one EPUB with a chapter list.
- Send to Kobo: scan the QR code (Menu → From phone) and paste a link on your phone to open it on the Kobo.
- Ad blocking with a built-in list, plus your own allowed and blocked sites (Tools → Web browser → Ad blocking).
- Readable text: a minimum font size and a remembered text size.
- An error page with Try again when a site can't be loaded.

**Better on e-ink**
- Only the area that changed is refreshed. A pop-up opening or closing shows in one clean flash with no leftovers.
- Flat buttons and a slim scroll position mark instead of beveled scrollbars.
- The keyboard opens only for a tap on a text box.

**Fixed**
- A long page title could push the toolbar buttons off the screen.
- Tapping a text box could crash the browser.
