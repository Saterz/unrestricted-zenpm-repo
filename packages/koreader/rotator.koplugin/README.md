# Rotator for KOReader

A KOReader plugin for controlling Android's system-wide screen rotation.

## Features

- Turn Android autorotate on or off.
- Lock the display in its current orientation.
- Cycle to the next orientation.
- Rotate 90, 180, or 270 degrees relative to the current orientation.
- Automatically lock the display after a cycle or relative rotation.
- Show a brief lock or unlock indicator in the top-right corner.
- Assign every operation through KOReader's gesture and action system.
- Access all controls from **Tools → Rotator**.

Available actions:

- Toggle Android auto-rotate
- Unlock Android rotation
- Cycle Android rotation
- Rotate 90 degrees
- Rotate 180 degrees
- Rotate 270 degrees

## Installation

Copy `rotator.koplugin` into:

```text
koreader/plugins/
```

Restart KOReader after copying the plugin.

## Usage

### Tools menu

Open **Tools → Rotator**, then choose an operation:

- **Autorotate: On/Off** toggles Android autorotate. Turning it off locks the
  current orientation.
- **Cycle rotation** rotates to the next orientation and locks it.
- **Rotate 90/180/270 degrees** rotates by that amount relative to the current
  orientation and locks it.

### Dispatcher

Rotator registers each operation with KOReader's Dispatcher. You can assign
them anywhere KOReader offers an action picker, including Gesture Manager,
hardware buttons, profiles, and Action Finder.

Open the relevant action picker and select one of the Rotator actions:

- **Toggle Android auto-rotate**
- **Unlock Android rotation**
- **Cycle Android rotation**
- **Rotate 90 degrees**
- **Rotate 180 degrees**
- **Rotate 270 degrees**

## Required permission

The first time Rotator is used, Android opens a system permission screen for
KOReader. Enable **Modify system settings** (the exact label may vary by device),
then return to KOReader. This one-time permission allows Rotator to read and
change Android's autorotate and saved orientation settings.

Rotator does not require ADB or root access during normal use.

Rotator is Android-only. It has been verified to work on Boox devices and
Samsung One UI; behavior may vary on other Android systems.
