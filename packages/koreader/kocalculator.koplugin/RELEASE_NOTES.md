# v1.0.0 · 2026-07-19

## KOCalculator v1.0.0

First release of KOCalculator — a calculator plugin for KOReader with Standard and Scientific modes, cursor navigation, configurable sizing, and calculation history.

### Features
- **Standard mode**: Basic arithmetic (+, −, ×, ÷), parentheses, percentage, square root, x², ±, 1/x
- **Scientific mode**: All Standard + sin, cos, tan, log, ln, π, e
- **Cursor navigation**: ◀ ▶ buttons to move cursor within expressions (UTF-8 safe)
- **Proportional sizing**: Small (40%) / Medium (60%) / Large (80%) / Extra Large (90%) — buttons, fonts, and title scale proportionally
- **Full-screen mode**: ⚢ toggle between popup and full-screen (95% width)
- **2-line title display**: Expression on line 1, result on line 2
- **Dynamic display length**: Auto-calculated from dialog width and font size — no title overflow at any size
- **Settings panel (⚙)**: Size, mode, history, clear history, about — all accessible from inside the calculator
- **History**: Stores last 50 calculations, tap to recall, persistent across restarts
- **Input cap**: 200 character limit prevents runaway expressions
- **10-digit precision**: Matches standard scientific calculator accuracy
- **Expression engine**: Implicit multiplication, percentage, constants, auto-scientific notation

### Install
Clone or download into your KOReader plugins directory:
```sh
cd ~/.config/koreader/plugins/        # Desktop (AppImage)
git clone https://github.com/right9code/kocalculator.koplugin.git
```
Restart KOReader. Calculator appears under **Tools → KOCalculator**.
