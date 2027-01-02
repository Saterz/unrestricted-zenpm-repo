# v0.6.1 · 2027-01-02

This minor update addresses issues introduced in v0.6.0 and improves overall stability.

### What's changed

- Fixed inconsistencies in Dynamic Mode's dot movement, spacing, and reappearance.
- Adjusted dot sizes across both Dynamic and Simple modes for improved visibility.
- Added a Wi-Fi activation prompt when switching to phone-based motion sensing.
- Removed simulated movement due to reported KOReader crashes.

### Installation and updates

Install or update through KOReader Storefront, or download the attached ZIP and extract the plugin folder into `.adds/koreader/plugins/`.

Existing preferences are preserved. I recommend updating from v0.6.0.

### Development disclosure

I developed this plugin with AI assistance and personally tested and verified this release on Kobo hardware.

# v0.6.0 · 2027-01-01

## Deprecated release

This version has been superseded by v0.6.1. Due to issues with Dynamic Mode behavior and potential KOReader crashes when using simulated movement, I have removed the installation ZIP.

_I recommend installing v0.6.1 or later. This release remains available for historical reference._

In this release, I focused on improving motion visualization, reducing unnecessary display updates, and optimizing battery efficiency while maintaining the simplicity of Motion Cues.

### What's new

- Introduced Dynamic Mode as the default cue pattern, with dots that move, resize, appear, and disappear in response to motion.
- Dynamic Mode staggers dots during horizontal movement and aligns them during vertical movement.
- Retained the original cue pattern as Simple Mode.
- Added a Keep in Margins setting for both modes, allowing dots to move beyond book margins for greater visual freedom.
- Optimized sensor polling during stationary periods to reduce unnecessary processing.
- Improved targeted display refreshes to minimize unnecessary screen updates and power consumption.
- Added the version number to the settings window.

### Installation and updates

Install or update through KOReader Storefront, or download the attached ZIP and extract the plugin folder into `.adds/koreader/plugins/`.

Existing preferences are preserved when upgrading from v0.5.0.

### Development disclosure

I developed this plugin with AI assistance and personally tested and verified this release on Kobo hardware.

# v0.5.0 · 2026-12-31

## Motion Cues v0.5.0

In this release, I focused on simplifying the settings interface, improving navigation, and making Motion Cues easier to access while reading.

### What's new

- Redesigned quick-settings window with integrated advanced settings.
- Adjustable sliders for refresh rate, dot size, and sensitivity.
- Changed the default refresh rate to 4 Hz to balance responsiveness and battery consumption.
- Added customizable KOReader gestures to toggle Motion Cues and open quick settings.
- Integrated all settings in one window.
- Improved navigation with prominent back and close buttons.

### Installation and updates

Install or update through KOReader Storefront, or download the attached ZIP and extract the plugin folder into `.adds/koreader/plugins/`.

Existing preferences are preserved when upgrading from v0.4.0.

### Development disclosure

I developed this plugin with AI assistance and personally tested and verified this release on Kobo hardware.

# v0.4.0 · 2026-12-31

## Motion Cues v0.4.0

Initial public release of Motion Cues, an experimental KOReader plugin designed to help reduce motion sickness while reading in moving vehicles.

### Features
- Native accelerometer support for Kobo Libra Colour.
- Phone-based motion detection via phyphox for Kobo Clara Colour.
- Adjustable refresh rates from 2–20 Hz.
- Customizable dot size, quantity and sensitivity.
- Automatic calibration with completion notifications.
- Persistent settings across books and KOReader restarts.
- Built-in phone setup instructions and phyphox download QR code.
- Simulated movement mode for testing.

### Installation
Install through KOReader Storefront once indexed, or download the attached ZIP and extract the plugin folder into `.adds/koreader/plugins/`.

### Note
- This is an experimental release. Motion sickness effectiveness and hardware performance have not been fully validated.
- Only tested with Kobo devices, YMMV with other devices. Only Kobo support is planned.
- Created with the assistance of AI.
