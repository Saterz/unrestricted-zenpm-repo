<p align="center">
  <img src="docs/brand/banner.png" alt="Mystery Ink: a detective game for e-ink">
</p>

<p align="center">
  <strong>A detective game for e-ink. Search the rooms, question the people of the house, link what you found on the deduction board and make your accusation, all inside KOReader.</strong>
</p>

<p align="center">
  <a href="https://github.com/beater-studios/mystery_ink.koplugin/releases/latest"><img src="https://img.shields.io/github/v/release/beater-studios/mystery_ink.koplugin?style=flat-square&color=111111&label=release" alt="Latest release"></a>
  <a href="https://github.com/beater-studios/mystery_ink.koplugin/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/beater-studios/mystery_ink.koplugin/ci.yml?branch=main&style=flat-square&label=tests" alt="Tests"></a>
  <a href="https://koreader.rocks"><img src="https://img.shields.io/badge/KOReader-2026.07-111111?style=flat-square" alt="Built for KOReader 2026.07"></a>
  <img src="https://img.shields.io/badge/languages-EN%20%C2%B7%20ES%20%C2%B7%20PT-111111?style=flat-square" alt="The game is in English, Spanish and Portuguese">
  <a href="#art-and-license"><img src="https://img.shields.io/badge/license-GPL--3.0%20%C2%B7%20CC%20BY--SA%204.0-111111?style=flat-square" alt="License: GPL-3.0 for the code, CC BY-SA 4.0 for the content"></a>
</p>

<p align="center">
  <a href="#what-it-is">What it is</a> ·
  <a href="#the-first-case">The first case</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#how-to-play">How to play</a> ·
  <a href="#development">Development</a> ·
  <a href="README_pt.md">Leia em português</a>
</p>

## What it is

<table>
  <tr>
    <td width="25%" align="center"><img src="docs/screenshots/cover.png" alt="The cover of the case: the house, the report and the four people who were there"><br><sub><b>The case</b></sub></td>
    <td width="25%" align="center"><img src="docs/screenshots/scene_left.png" alt="The library, with the things found circled in ink and struck from the notepad"><br><sub><b>A room</b></sub></td>
    <td width="25%" align="center"><img src="docs/screenshots/loupe_left.png" alt="The loupe on the photo of the library, with the note of a detail on the notepad"><br><sub><b>The loupe</b></sub></td>
    <td width="25%" align="center"><img src="docs/screenshots/statement_open.png" alt="The statement of the butler, with two sentences underlined in ink"><br><sub><b>A statement</b></sub></td>
  </tr>
  <tr>
    <td width="25%" align="center"><img src="docs/screenshots/tone.png" alt="Choosing how to ask a question: calmly, directly or with a proof"><br><sub><b>How to ask</b></sub></td>
    <td width="25%" align="center"><img src="docs/screenshots/folder.png" alt="The case folder, with an evidence tag for each clue"><br><sub><b>The folder</b></sub></td>
    <td width="25%" align="center"><img src="docs/screenshots/board_deduction.png" alt="The deduction board, with clues and sentences pinned as cards and a first deduction"><br><sub><b>The board</b></sub></td>
    <td width="25%" align="center"><img src="docs/screenshots/puzzle.png" alt="A locked drawer with three numbered wheels"><br><sub><b>A puzzle</b></sub></td>
  </tr>
</table>

- **A case in chapters:** each one opens with a page that sets the scene and is played on a room, on the people in it, or on a puzzle. What you gather in one opens the next.
- **Rooms to search:** every room is a photograph seen from two sides, with a short list of things to find. The things on the list are where the case happens, not decoration.
- **The loupe:** a round glass that shows the photo twice as large, for the details that tell what happened: a stopped clock, a mark in the dust, a lock without a scratch.
- **Statements:** each person opens up to one way of asking and closes with another. You choose to ask calmly, directly, or with a proof in hand, and the photo on the record shows how they took it.
- **The case folder:** the clues, each on an evidence tag with its photo, what was noted and where it was.
- **The deduction board:** clues and the sentences that matter are pinned as cards. Link two that belong together and a deduction is pinned under them. The deductions answer the questions of the case.
- **Puzzles:** a torn letter to put together, a lock whose numbers are scattered around the house, a clock to set to the right time.
- **The accusation:** who, how and why, each answer held by one of your deductions. Three endings, and a summary of how you played.
- **Nothing locks the case:** a wrong tone, a wrong link or a wrong accusation costs nothing but the try, and the hint always says what is left: a thing to find, a detail to look at, a person to hear, a link to make.
- **Made for e-ink:** photographs in the 16 grays of the screen, nothing named by its color, pages drawn for a 6-inch reader and for larger ones, and a cover on the sleep screen while the game is open.

## The first case

**The Stopped Clock.** Vilar Manor, June 1936. Horácio Vilar is found dead in his library, which was locked. The grandfather clock stopped at 10:52. The doctor speaks of poison. Four people slept in the house: the butler, the maid, the nurse and the niece.

Six chapters, four rooms, four statements, three puzzles, twelve clues and eleven deductions.

## Installation

1. Download `mystery_ink.koplugin.zip` from the [latest release](https://github.com/beater-studios/mystery_ink.koplugin/releases/latest).
2. Extract it into `koreader/plugins/`, so that `koreader/plugins/mystery_ink.koplugin/main.lua` exists.
3. Restart KOReader. The game is in the Tools menu, as **Mystery Ink**.

Progress is kept in `koreader/settings/mystery_ink.lua`, and nothing leaves the device. To uninstall, remove the plugin folder and that file.

## How to play

- **The cover:** the game opens on the cover of the case. **Open the case** goes to the chapter the case is in, and reads **Continue** once something was done. With more than one chapter open, the arrows beside the chapter number go to an earlier one and back.
- **A room:** tap an object in the photo when you see something from the notepad list. It gets an ink mark and is struck from the list. Tap the small photo beside the notepad to see the other side of the room.
- **Loupe:** lays the loupe on the photo. Tap the photo to move it, and tap a detail of the list when it shows in the glass: the note about it is written on the notepad.
- **A statement:** tap a question and choose how to ask it: **Calmly**, **Directly** or **With the proof**, which shows a clue or a deduction and opens that question, once. In a full answer, the sentences that matter are underlined in ink and go to the board on their own.
- **Folder:** opens the case folder. **Statements** goes to the people who can be heard, and **Board** to the deduction board.
- **Board:** tap a card and then another to link them. When they belong together, a deduction is pinned below and counts towards a question of the case. A deduction is a card too.
- **Puzzles:** some details open one. With the loupe over a detail already noted, a tag on the notepad leads to it.
- **The accusation:** in the last chapter, tap the upper half of each sheet to pick the answer and the lower half to pick the deduction that holds it, then **Accuse**. The case closes when the three answers are right and each is held by a deduction that proves it. Otherwise it stays open, and **Revise the accusation** lets you change it and accuse again.
- **Hint:** in a room, circles the area of something still missing; under the loupe, takes it near a detail; on the board, picks a card with a link to make or says who is still to be heard.
- **Restart the case:** at the bottom of the cover, erases the whole case. It asks for a second tap.

When a room gave the case what it needed, a tag on the notepad leads to the next chapter. Progress is saved as you play.

## Compatibility

- Made for KOReader 2026.07 and for touchscreens, always in portrait. It was developed on a 10th generation basic Kindle (600x800), and its pages are checked in the emulator on screens from 600x800 to 2400x3200.
- Uses only what comes with KOReader, with nothing else to install.
- In English, Spanish and Portuguese, following the language of KOReader. Any other language gets the game in English.
- Looks the same with night mode on: the game is a folder of paper and photographs, so it is not inverted.

## Development

With [LuaJIT](https://luajit.org) and `zip` installed, from the repository root, this checks the data of the cases, runs the tests and builds the package:

```sh
sh tools/check.sh
```

How the game is built, how to add a case and the other checks are in [docs/design.md](docs/design.md). Where every image comes from, and how to build them again, is in [docs/art_sources.md](docs/art_sources.md). Contributions are accepted under the licenses of the project.

## Art and license

The project has two licenses.

- **Code:** [GPL-3.0](LICENSE), version 3 only. You may use, study, modify and redistribute it, keeping it open under the same license.
- **Content:** [CC BY-SA 4.0](LICENSE-CONTENT) for the cases, the texts and the art. You may share and adapt it, also commercially, with credit to Mystery Ink by Beater Studios and under the same license.

The rooms are photographs of the Thorne Miniature Rooms, from The Art Institute of Chicago, and the objects come from The Metropolitan Museum of Art, both released as CC0. The portraits are of invented people and were generated with an image model for this game. The fonts are Special Elite, Caveat and Playfair Display (renamed Mystery Ink Display), each under its own open license. The full credits and terms are in [NOTICE](NOTICE). These licenses grant no rights to the names "Mystery Ink" and "Beater Studios".

---

<p align="center">
  <sub>Made by <a href="https://beaterstudios.com/">Beater Studios</a></sub>
</p>
