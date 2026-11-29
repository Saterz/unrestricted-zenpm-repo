# betav1 · 2026-10-31

### Changes
- Fixed compatibility with newest koreader version therefore no need to patch anymore

**Install as per normal installation instructions**

# beta · 2026-10-31

### Beta v0.1.0

**Changes:**
- Comes with a release to easy download and add to your Koreader

**Need to Do**
_Due to a new KOReader update you need to do the following_
Open KOReader's button widget file using `vi`:

```bash
vi /mnt/us/koreader/frontend/ui/widget/button.lua
```

### Navigating to Line 406 in `vi`
1. Once the file is open, ensure you are in Normal mode by pressing `Esc`.
2. Type `:` followed by the line number and `nu` to enable line numbers (optional):
   ```text
   :set number
   ```
3. Type `:` followed by `406` and press **Enter** to jump directly to line 406 (or search for `function Button:_doFeedbackHighlight()` using `/Button:_doFeedbackHighlight`).

### Adding the Guard Line
1. Press `i` to enter Insert mode.
2. Add a check at the top of the function to return early if `self.background` is `nil`:

```lua
function Button:_doFeedbackHighlight()
    if not self.background then return end -- ADD THIS GUARD LINE
    -- existing highlight code below ...
end
```

### Saving and Exiting
1. Press `Esc` to return to Normal mode.
2. Type `:wq` and press **Enter** to save your changes and exit the editor.⏎
