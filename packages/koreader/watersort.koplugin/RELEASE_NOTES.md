# watersort-v1.1 · 2026-10-23

## 💧 Water Sort Puzzle for KOReader — v1.1.0

Version **1.1.0** introduces automatic deadlock detection, a recovery popup dialog, a per-level undo limit, and a **+1 Empty Bottle** lifeline to make gameplay more strategic and prevent getting stuck.

---

### 🚀 What's New in v1.1.0

* **🛑 Smart Deadlock Detection & Recovery Popup:**
  * After every pour, the game checks if any productive moves remain.
  * Detects both **strict deadlocks** (zero legal pours left) and **loop deadlocks** (when no empty bottles remain and the only legal pours are endless back-and-forth partial transfers that can never uncover a new pattern).
  * Catching loop deadlocks immediately prevents you from accidentally burning your Undo chances on pointless back-and-forth moves.
  * Displays an interactive **Deadlock!** popup offering three recovery choices:
    1. **Undo Move (`X/5 left`)**
    2. **+1 Empty Bottle (`X/1 left`)**
    3. **Restart Level**

* **🧪 +1 Empty Bottle Lifeline (Max 1 per Level):**
  * Stuck on a tough permutation? Tap **`+Bottle (1)`** on the bottom bar (or inside the Deadlock popup) to add a brand-new empty helper bottle to the board.
  * The bottle grid dynamically reflows to fit the extra bottle.

* **↩️ Strategic Undo Limit (Max 5 per Level):**
  * Undos are now capped at **5 chances per level** (`Undo (5)`).
  * Restarting a level or advancing to the next level automatically restores all **5 Undos** and **1 Extra Bottle**.

* **💾 Lifeline Persistence & Updated Status Bar:**
  * The title bar subtitle now displays your live stats at a glance: `Moves: X | Undos: Y/5 | +Bottle: Z/1`.
  * Remaining undos and extra bottle counts are saved automatically in `G_reader_settings` alongside your bottle state.

# koreader-plugin · 2026-10-23

## 💧 Water Sort Puzzle for KOReader — v1.0.0

The classic **Water Sort Puzzle** game, built natively for monochrome e-ink displays on **KOReader** (Kindle, Kobo, PocketBook, Boox, and Android). 

Instead of relying on indistinguishable grayscale shades, this plugin renders **10 distinct geometric patterns** paired with high-contrast numeric badges (`1`–`9`, `0`) directly through KOReader's `Blitbuffer` engine.

---

### ✨ Features in v1.0.0

* **🎨 10 E-Ink Optimized Patterns:** Procedurally drawn textures (Solid, Horizontal/Vertical Stripes, Polka Dots, Checkerboard, Forward/Back Slashes, Crosshatch Grid, Brick Wall, and Concentric Rings) with centered badge labels for instant recognition under any lighting condition.
* **♾️ Unlimited Procedural Levels:** Powered by a deterministic Linear Congruential Generator (LCG) and Fisher-Yates shuffle. Every level number generates the exact same puzzle across all devices without requiring external level files.
* **📈 Progressive Difficulty Scaling:** Starts with 4 patterns (6 bottles) on Level 1 and scales up to 10 patterns (12 bottles) from Level 56+ with over $3.55 \times 10^{27}$ unique permutations.
* **⚡ Smart E-Ink Refresh Management:** Uses fast partial `"ui"` refreshes when selecting and pouring bottles for snappy touch response, and triggers a `"full"` refresh on level transitions and exit to eliminate e-ink ghosting.
* **💾 Automatic State Persistence:** Every move is automatically saved via `G_reader_settings`. Close the game to read your book and resume right where you left off.
* **🛠️ Full Controls:**
  * **Undo:** Unlimited multi-step undo history for the current level.
  * **Restart:** Reset the current level back to its initial state.
  * **Level…:** Jump directly to any level number (`1` to unlimited).
  * **Skip »:** Advance immediately to the next level.
* **📐 Responsive DPI Scaling:** Dynamically adapts bottle dimensions, borders, and fonts across 167 PPI and 300 PPI e-readers in both 1-row and 2-row layouts.

---

### 📦 Installation

1. Download **`watersort.koplugin.zip`** from the **Assets** section below.
2. Extract the archive so that you have the `watersort.koplugin` folder.
3. Copy `watersort.koplugin` into your device's KOReader plugins directory:
   ```text
   koreader/plugins/watersort.koplugin/
   ├── _meta.lua
   └── main.lua
