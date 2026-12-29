# v1.3.0-beta1 · 2026-12-26

**Beta.** Everything in [1.2.5](https://github.com/tymurb-pm/pacer.koplugin/releases/tag/v1.2.5), plus listening: a voice reads the book aloud, offline, while Pacer shows each word in the Focus spot as it is spoken.

**Not yet confirmed on a real device.** Listening has passed automated tests only. Bluetooth sound on the Kobo Libra 2 is the main open question. Please [report how it goes](https://github.com/tymurb-pm/pacer.koplugin/issues), including your device and headphones.

**You need**
- The free plugin [Audiobook Read-Along](https://github.com/stradichenko/audiobook.koplugin/releases) by stradichenko. It is not included here. Built against version 0.6.28.
- Bluetooth headphones or a speaker, if your device has no speaker of its own.

**Install with [Storefront](https://github.com/ultimatejimmy/storefront.koplugin):** find Pacer, open **Versions**, turn on **Allow pre-release updates** and install 1.3.0-beta1. Then do step 2 below.

**Install by hand**
1. Download `pacer.koplugin.zip` below and unzip it into KOReader's `plugins` folder, replacing the regular Pacer.
2. Install Audiobook Read-Along in the same folder (about 120 MB to download).
3. Restart KOReader.

**Use:** open Pacer in a book, tap the word to start from and choose **Listen**. For Bluetooth headphones, connect them once beforehand under **Voice and headphones > Bluetooth settings** in the Pacer menu. Tap to pause, swipe up or down for voice speed, left or right for sentences.

**Also in this beta**
- Kobo: Pacer turns Bluetooth on when you start listening, and off when you close the book or the device sleeps. On the Libra 2 it also starts the Bluetooth chip.
- [Zen OS](https://github.com/xZenLabs/zen-os): **Speed read** and **Pacer settings** are added to the Launcher once, and a new setting shows Pacer when you select a word.

**Credits:** the voice, Bluetooth audio and page turning while listening come from [Audiobook Read-Along](https://github.com/stradichenko/audiobook.koplugin) by stradichenko. Thank you! It is a separate project; please report problems with Pacer here, not there.
