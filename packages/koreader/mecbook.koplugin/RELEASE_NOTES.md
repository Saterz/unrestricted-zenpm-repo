# v1.1.1 · 2026-12-29

## Português

Confira as [notas das versões anteriores](https://github.com/shiori-koreader/mecbook.koplugin/releases) se você está atualizando de uma versão mais antiga.

> [!NOTE]
> Projeto independente e não oficial, sem vínculo com o Ministério da Educação (MEC) nem com o MEC Livros. Cada pessoa usa a própria conta, por sua conta e risco, respeitando os termos de uso da plataforma. O MEC pode bloquear o acesso a qualquer momento.

### 🔧 Por baixo do capô
- A versão do plugin agora é declarada no `_meta.lua`. Não há mudanças no uso.

## E na [v1.1.0](https://github.com/shiori-koreader/mecbook.koplugin/releases/tag/v1.1.0)

### ✨ Novidades
- A tela "Sobre" mostra a versão do plugin.

### ⚙️ Mudanças
- A pasta dos livros emprestados fica oculta no gerenciador de arquivos do KOReader, e os arquivos não podem ser copiados nem movidos dela.
- Os livros são salvos como "<título> - <id>.epub".
- O texto do aviso de responsabilidade foi reescrito.

> [!TIP]
> Instale pela loja Storefront, ou baixe `mecbook.koplugin-v1.1.1.zip`, extraia em `koreader/plugins/` e reinicie o KOReader. Guia completo no [README](https://github.com/shiori-koreader/mecbook.koplugin#readme).

---

## English

Check out the [past release notes](https://github.com/shiori-koreader/mecbook.koplugin/releases) if you're upgrading from an earlier version.

> [!NOTE]
> Independent, unofficial project, with no connection to the Brazilian Ministry of Education (MEC) or to MEC Livros. Each user uses their own account at their own risk, following the platform's terms of use. MEC may block access at any time.

### 🔧 Under the hood
- The plugin version is now declared in `_meta.lua`. Nothing changes in how you use it.

## And in [v1.1.0](https://github.com/shiori-koreader/mecbook.koplugin/releases/tag/v1.1.0)

### ✨ New Features
- The About screen shows the plugin version.

### ⚙️ Changes
- The borrowed books folder is hidden in the KOReader file manager, and files cannot be copied or moved out of it.
- Books are saved as "<title> - <id>.epub".
- The disclaimer text was rewritten.

> [!TIP]
> Install from the Storefront plugin store, or download `mecbook.koplugin-v1.1.1.zip`, unzip it into `koreader/plugins/` and restart KOReader. Full guide in the [README](https://github.com/shiori-koreader/mecbook.koplugin/blob/master/README.en.md).

# v1.1.0 · 2026-11-16

## Português

Plugin do KOReader para ler livros emprestados no MEC Livros.

**Instalação:** pela loja Storefront, ou baixe o `.zip` abaixo e extraia em `koreader/plugins/`. Reinicie o KOReader. Guia completo: [README](https://github.com/shiori-koreader/mecbook.koplugin#readme).

## English

KOReader plugin to read books borrowed on MEC Livros.

**Install:** from the Storefront plugin store, or download the `.zip` below and unzip it into `koreader/plugins/`. Restart KOReader. Full guide: [README](https://github.com/shiori-koreader/mecbook.koplugin/blob/master/README.en.md).

---

## What's changed


**Full Changelog**: https://github.com/shiori-koreader/mecbook.koplugin/compare/v1.0.0...v1.1.0

# v1.0.0 · 2026-11-04

# MECBook v1.0.0

First stable release. Read books borrowed on [MEC Livros](https://meclivros.mec.gov.br) on a jailbroken Kindle with KOReader, treating each loan as a loan: the book is on the device only while the loan lasts, and your progress survives it. The interface is in Brazilian Portuguese.

> Not affiliated with, endorsed by or connected to the Brazilian Ministry of Education (MEC). Not a piracy tool and not meant for redistribution: it only accesses active loans of your own account. Use it with your own account, at your own risk. MEC may block access at any time.

## What it does

**Find and borrow**
- Search the catalogue; each result opens a detail screen with title, authors, publisher, year, pages, category, licensed or public-domain status, availability and the synopsis (with a full-synopsis view).
- Borrow and read in one step. One book at a time, 14 days, as the platform requires. The confirmation explains the limits: 4 loans per 30 days and 4 redemptions per title, renewals included.
- Smart handling of existing loans: a book you already borrowed on the website is just downloaded (no extra loan spent); a book already on the device just opens; if you hold a different book, you are told which one and until when.

**Loans are loans**
- The EPUB lives in a hidden folder inside the KOReader data directory, never in your library, with no export.
- Expiry is checked offline on start, on resume, before a book opens and with a local timer. An expired book never opens. A loan returned on the website is also removed on the next sync.
- Reading position, highlights and notes are archived when the book is removed and restored when you borrow it again.
- When you come back after a loan ended, the plugin says what happened and where you stopped, and offers to borrow again or search another book.
- Configurable expiry warnings (7, 3 or 1 days before, a custom number, or none), each showing the end date.
- Renewal (+14 days) when the platform allows it; return once you have read at least 90% (your real progress is reported to the platform first).

**Careful with the platform**
- No background polling; at most one loan check per hour, only when the plugin opens or the device wakes with Wi-Fi on.
- One refresh attempt on 401, backoff on server errors, and an HTTP 403 stops the plugin until it is opened again.
- Keys are never logged and the import file is blanked after use.

**Extras**
- Deterministic EPUB (same book, same bytes), so annotations and KOReader statistics stay attached.
- Three bindable actions: open MECBook, my loan, search.

## Install

- **Storefront**: search for MECBook in the Storefront plugin store.
- **Manual**: download `mecbook.koplugin-v1.0.0.zip` below and unzip it into `koreader/plugins/`, then restart KOReader.

Then add your access keys following the "Access keys" section of the [README](https://github.com/shiori-koreader/mecbook.koplugin#access-keys).

## Known limitations

- Renewal, the 90% return and the platform's 30-day loan limit message follow the platform's documented behaviour but have not been exercised end to end on a device.
- Public-domain books use the same loan flow as licensed ones and have not been verified end to end.
- The reading position is shown as a percentage, not a chapter name; there is no waitlist support.
- Changing the Kindle clock defeats the offline expiry check.
