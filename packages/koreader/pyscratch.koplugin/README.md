# pyscratch.koplugin

A Python scratchpad for [KOReader](https://github.com/koreader/koreader). You write a few lines of Python on your
e-reader, tap **Run**, and see the output. It works as a programmable calculator, or for quick
scripts.

<p>
<img src="screenshots/editor.png" width="32%" alt="Editor with the Python keyboard">
<img src="screenshots/output.png" width="32%" alt="Output of a run">
<img src="screenshots/python-words.png" width="32%" alt="Keyboard page with Python words">
</p>

## Features

- **Calculator-style output.** A line that is only a value (`2**10`, `pi * r**2`, `x`) is printed
  with its line number, as `[6] 78.539…`. You don't need `print()` for quick sums.
- **Preloaded maths.** Everything from `math` (`sqrt`, `sin`, `pi`, `log`, `factorial`…), plus
  `Fraction`, `Decimal`, `mean`, `median`, `stdev`, and the `cmath`, `random`, `statistics`,
  `itertools` and `functools` modules.
- **A keyboard made for code.** Digits, brackets, `= + - * /` and `:` are on the main page. Swipe
  up on a key for the character in its corner. **#+=** shows the rest of the symbols and
  operators (`== != <= >= += ** // -> f" '''`). **⇧** on that page shows whole Python words
  (`def`, `return`, `for`, `range(`, `print(`, `True`…). Hold a letter for accented letters. You
  can switch to KOReader's standard keyboard in the menu.
- **Auto-indent.** Enter keeps the indentation and adds a level after a line ending in `:`. It
  removes a level after `return`, `pass`, `break`, `continue` and `raise`. Backspace in leading
  spaces removes a whole level, and **⇤ / ⇥** dedent or indent the current line.
- **Errors you can act on.** Tracebacks only show your own code. **Go to line N** puts the cursor
  on the line that failed.
- **Safe to experiment.** There is a time limit (60 s by default) and you can tap "Running…" to
  stop a script early. Output is capped so `while True: print()` can't flood the device.
  `input()` raises a clear error instead of hanging.
- **Several scripts.** Your scripts are plain `.py` files in a folder you choose. You can create,
  open, save as and delete them from the menu, and they are saved automatically as you type.
- Font size, time limit, keyboard and Python path are set in the menu (☰ at the top left).

## Requirements

- KOReader. Developed and tested with **v2026.07.1**.
- **Python 3** on the device. KOReader doesn't include one. The plugin looks for Python in this
  order:
  1. the path set in the menu (**Python: …**),
  2. `python3` on KOReader's `PATH`,
  3. a few known install locations: `/mnt/onboard/.adds/python/bin/python3`,
     `/usr/local/niluje/python3/bin/python3` (Kobo) and `/mnt/us/python3/bin/python3` (Kindle).

  If it finds nothing, **Run** offers to let you enter the path.

  On desktop Linux, Python is usually already installed. On Kobo and Kindle you need a build for
  the device's CPU (usually 32-bit ARM, `armv7`). One option is a
  [python-build-standalone](https://github.com/astral-sh/python-build-standalone) release for
  `armv7-unknown-linux-gnueabihf`. Older firmware has a glibc that is too old for it, so you may
  also need a newer glibc next to it.

## Install

1. Download this repository (Code → Download ZIP) and unpack it.
2. Copy the folder to `koreader/plugins/` on the device, named `pyscratch.koplugin`. On a Kobo
   this is `.adds/koreader/plugins/pyscratch.koplugin`.
3. Restart KOReader.
4. Open it from **Tools (🛠) → Python scratchpad**. You can also bind it to a gesture: it is listed
   as "Python scratchpad" in the gesture manager.

Scripts are kept in `koreader/pyscratch/` by default. You can choose another folder under
**☰ → Scripts folder…**.

## How it runs your code

**Run** saves the script and starts `python3 runner.py <script>` with `timeout`, in the script's
folder, with stdin closed. `runner.py` runs the script one top-level statement at a time, so it can
print the value of bare expressions. It also trims its own frames from tracebacks and caps output
at 50,000 characters. The script runs as the same user as KOReader (root on Kobo), so it can do
anything a shell script can.

## Limitations

- `input()` can't read from the keyboard. Put the values in the script instead.
- Output is shown after the script finishes, not while it runs.
- Nothing is kept between runs: every Run starts a fresh Python.
- There are no plots: matplotlib and numpy need native builds for the device.

## License

AGPL-3.0, the same licence as KOReader. See [LICENSE](LICENSE).
