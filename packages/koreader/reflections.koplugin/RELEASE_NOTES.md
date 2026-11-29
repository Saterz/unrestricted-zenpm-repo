# 1.5.3 · 2026-10-24

Reflections 1.5.3

Background generation is now a choice, not a switch. In Settings, AI, Generate in background now offers Off, Beginning of chapter, or End of chapter. End of chapter is the behavior you already had: questions generate the moment you finish a chapter.

Beginning of chapter generates a chapter's questions once you are a few pages into it, from the whole chapter, so the finished set is already waiting when you reach the end. A new Background start setting picks which page it fires on, from page 1 to page 30, default page 3. It fires once per chapter per book, and clearing cached reflections re arms it.

Reflect on current chapter is now Reflect on current position in chapter. It sends only the text up to where you are reading, and those sets are now always marked as position based, so a partway set can no longer be mistaken for a finished chapter set.

If you had background generation switched on before, you land on End of chapter automatically.

# 1.5.2 · 2026-10-23

Bug fixes

• Gemini at Medium or High Reasoning could spend its whole answer budget on thinking and return empty questions. The budget now grows with the Reasoning level, leaving room for the questions themselves.
• Session Highlights failed on books whose chapters are titled with plain numbers, such as 1, 2, 3. The session was mistaken for a page range, so Highlights searched pages 1 and 2 and reported no matches. Swap and New prompts on those session pages pointed at the same wrong range. All three now stay on the chapters you picked.
• Fixed a rare crash when swapping a question in a chapter with very little text to work from.
• The generation notice could linger after closing a book and suppress the cancel card in the next book. It now closes with the book.

Under the hood

• Shared helpers now handle chapter text cleanup, question counts, and cache reads, and the chapter browser and highlight scans do less repeated work. No behavior changes, just a leaner pass over the same code.

# 1.5.1 · 2026-10-20

**Reasoning models, fixed properly**

This release is all about making heavy reasoning models behave, prompted by GLM on NVIDIA returning empty responses at every Reasoning setting except Low.

**Bigger answer budgets.** Reasoning tokens and the visible answer share one budget, and at the old size a model could spend all of it thinking and return nothing. Budgets now scale with the Reasoning setting: 2,048 tokens at Low, and 8,192 at Medium, High, and Auto.

**GLM Medium means High now.** On NVIDIA, GLM models treat a literal Medium request as Max, and Max thinks with no ceiling; in testing it spent an entire 8,192 token budget on thought and still returned nothing. When the picker says Medium and the model is a GLM, the plugin now sends High, GLM's heaviest bounded level, which answers reliably. Other NVIDIA models are unaffected.

**Honest errors.** When a model does spend its whole budget thinking, the message now says exactly that and points you to the Reasoning setting, instead of a bare empty response.

**Correct names.** Failure and timeout messages now name the provider you are actually using. An NVIDIA failure no longer calls itself a Gemini failure.

**Still true for GLM:** Low is the fastest setting and the one to live on day to day. Medium and High now both land on GLM's High level and take longer, by design.

# 1.5.0 · 2026-10-20

**What's new in Reflections 1.5.0**

- **Choose your AI provider.** Reflections is no longer tied to Gemini. Pick from Gemini, OpenAI, Anthropic (Claude), DeepSeek, OpenRouter, NVIDIA NIM, xAI (Grok), Groq, Mistral, Together, Perplexity, or any custom OpenAI compatible endpoint, under Settings > AI. Every provider keeps its own key and model, and everything can also be preset in reflections.conf.lua before installing.

- **Questions in your language.** A Question language setting on the main Settings screen writes your questions in any of 17 languages.

- **Reasoning control.** A new Reasoning picker (Auto, Off, Low, Medium, High) caps how long heavy reasoning models may think before answering, so models like GLM on NVIDIA return questions instead of spending the whole wait thinking.

- **Longer waits, with a way out.** The generation timeout is now five minutes, and while a set generates, a floating card with a Cancel button stays on screen. Cancelling restores your previous questions.

- **No silent fallback.** The model you choose is the model that runs. If it is overloaded, the request retries and then shows you the error; nothing is quietly handed to a different model.

- **See who wrote your questions.** The Generated line on every questions page now names the provider, as in: Generated Oct 20, 2026, 4:35 PM (NVIDIA NIM).

- **Highlight questions ask why.** Highlight sets now ask about the reason each passage earned its mark, whether that is the wording, recognition, a loaded detail, or confusion, one question per passage, instead of repeating the general chapter questions.

- **One heads up: background generation is now off by default and opt in, and updating switches it off once on existing installs. Turn it back on under Settings > AI if you use it.**

# 1.4.0 · 2026-10-20

**What's new in 1.4.0**

- Highlights questions. Tap Highlights on any chapter or session page and get a set of questions grounded only in the passages you highlighted there. They live on their own page and never overwrite the normal set, and you never get more questions than you have passages.

- Tap a question to swap it. Don't love one question in a set? Tap it and it's replaced with a fresh one, written against the rest of the set so it lands somewhere new.

- Journaling Extras. A row at the bottom of every questions page with standbys for anything the questions missed: predictions with odds, who changed most, a confusion log, what stuck, one small detail, and a sentence for future you.

- Chapter dots and dates. The chapter list now marks chapters that have saved questions with a dot, and every questions page shows when its set was generated.

- Livelier question sets. The playful question rotates instead of always picking the same one, two-part questions close with a direct "why" or a judgment, sets spread across different moments of the book instead of mining the same scenes, and regenerated sets avoid reusing scenes from the old set. Questions also follow a new rule: they don't have to be deep, but each one has to open something.
