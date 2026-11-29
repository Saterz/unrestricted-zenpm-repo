# AutoTurnPlus

AutoTurnPlus is an enhanced fork of the official AutoTurn plugin for KOReader.

It extends the original automatic page-turning functionality with adaptive timing, a visual countdown and additional configuration options.

# Features

* Automatic page turning
* Default page-turn time can be configured
* Automatic adjustment of the page-turn time based on manual page turns
* Visual progress bar while reading
* Progress bar can be displayed on the left or right side
* Progress bar uses the available reading area between the status bars
* Black-to-white visual countdown
* Configurable action to extend the remaining reading time
* The time-extension action can be assigned to a custom KOReader gesture
* Configurable amount of additional time
* Separate settings from KOReader’s original AutoTurn plugin

# Installation

Copy the plugin directory to:

koreader/plugins/autoturnplus.koplugin/

The directory should contain at least:

* main.lua
* _meta.lua

Restart KOReader after installation.

# Gesture configuration

AutoTurnPlus provides the action:

AutoTurnPlus: extend time

This action can be assigned to a gesture using KOReader’s gesture configuration.

The amount of additional time can be configured in the AutoTurnPlus settings.

# About

AutoTurnPlus is based on the official AutoTurn plugin included with KOReader and adds additional functionality while remaining separate from the original plugin.

KOReader is an open-source document viewer primarily designed for E-Ink devices.

# License

This project is a fork/derivative of code from the KOReader project and should retain the applicable original KOReader copyright and license notices.
