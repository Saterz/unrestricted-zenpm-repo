# Android App Launcher for KOReader

<img src="docs/assets/how-it-works.png" alt="How Android App Launcher works" width="300">


Launch Android applications directly from KOReader's menu or with
gesture actions. The plugin starts each application's normal launcher activity;
it does not implement Android's **open with** flow or share the current book.

## Showcase

https://github.com/user-attachments/assets/6afa35fa-2cb1-4ebd-9e65-c98ec3015017

## Features

- Eight persistent application slots.
- Installed-app picker with application names and package IDs.
- Manual package-ID fallback for applications hidden by Android visibility
  restrictions.
- Direct **Launch “App name”** commands in KOReader's menu.
- Stable, clearly named actions for KOReader's gesture manager.

## Installation

1. Download `androidapplauncher.koplugin-<version>.zip` from the
   [latest release](../../releases/latest).
2. Extract the archive.
3. Copy `androidapplauncher.koplugin` to KOReader's `koreader/plugins/`
   directory.
4. Restart KOReader.

## Usage

Open **Application launcher → Configure slots**, select one of the eight slots,
and choose an installed application or enter its Android package ID manually.
The configured application can then be launched from the plugin menu.

To assign it to a gesture, open KOReader's gesture manager and select the
corresponding **Launch “App name”** action. Reconfiguring a slot keeps its
existing gesture binding; clearing it removes the action.

## How it works

The plugin asks Android for launcher applications and starts the selected
package through its normal launcher intent. No document, URI, or file is sent
to the target application.

## Compatibility

Android builds of KOReader only. No root access, companion APK, or modified
KOReader APK is required.

## License

Released under the [MIT License](LICENSE).
