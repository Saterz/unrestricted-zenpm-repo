# Book Nuggets for KOReader

![Three e-readers showing key points, a character and a chapter recap](screenshots/banner.png)

**Book Nuggets pulls the good parts out of your books while you read.** Key points and action steps from self-help, a spoiler-free who's who for novels, and important terms and dates from textbooks and history. It works on its own, with no AI and no account.

## What it does

It guesses what type of book you're reading, and you can change it for any book.

![Picking the type of book, and the menu for each type](screenshots/book-types.png)

### Self-help

![Key points by chapter and the list of every action step](screenshots/self-help.png)

- Key points, action steps and questions to ask yourself, chapter by chapter
- The author's own recap, when the chapter has one
- Key points or action steps from the whole book in one list

### Stories (fantasy, novels)

![Catch me up, who's who, and what you see when you tap a name](screenshots/stories.png)

- **Catch me up:** who was in the last chapter and how it ended
- **Who's who so far:** each character, where you first met them and who they're often seen with
- **Places so far**
- These only use the pages up to where you are, so they don't spoil what's ahead

### Facts (history, science, study)

- Key points, terms explained, sentences with dates, and the people mentioned

### Every book

- Tap a point to open that part of the book, then go back to where you were
- A pop-up recap when you finish a chapter (you can turn it off)
- About the book and author, looked up over Wi-Fi. This shows the online description, which may hint at a story's plot.

## How to open it

![Hold the bottom right corner, pick what you want, tap outside to close](screenshots/how-to-open.png)

- Press and hold the **bottom right corner** of the page, or
- Open the top menu and go to **Tools > Book Nuggets**

It floats over your page. Tap outside it to close, and you're right where you left off.

### Jump to a point in the book

![Tap a point, open it in the book, go back anytime](screenshots/tap-to-open.png)

Tap a point to read it where the author wrote it. In stories, tap a name in **Who's who so far** or **Places so far**, then tap a line to go to it. If a point has a link in it, like "see here", it shows in bold as **[here]** and you can follow it. To return, hold the bottom right corner and tap **Back to where I was reading**.

## Install

**With the [App Store plugin](https://github.com/omer-faruq/appstore.koplugin):** search for `booknuggets` and tap Install.

**By hand:**

1. Download this repository as a ZIP and unzip it.
2. Rename the folder to `booknuggets.koplugin`.
3. Copy it into KOReader's `plugins` folder (on Kobo: `.adds/koreader/plugins`).
4. Restart KOReader.

## Update

With a book open and Wi-Fi on, go to **Tools > Book Nuggets > Check for updates**. It shows what's new and asks before installing. The App Store plugin can update it too.

## Good to know

- It finds sentences by clues such as "the key is", bold text, lists and numbered steps. It doesn't understand the book, so some picks will be off.
- It skips lines spoken by people in a story, which means it also skips famous quotes.
- Key points and characters work with EPUB-style books, not PDFs. The book lookup works with both.
- It's tuned for English, with basic support for Spanish.
- Used on a Kobo, and tested on KOReader v2025.10 and v2026.07.1 for Linux.

## Privacy

Your books stay on your device. Only the title and author are sent, to [Open Library](https://openlibrary.org) and Wikipedia, to look the book up. You can turn off the automatic lookup in the menu. Checking for updates downloads files from this GitHub page, and only happens when you tap it.

---

Made by [honeyokie](https://github.com/honeyokie).

Screenshots show *The Wonderful Wizard of Oz* by L. Frank Baum and a made-up practice book.
