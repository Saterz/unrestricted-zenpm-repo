# v1.2 · 2026-08-30

What's Changed

- Automatically enables Stable Page Numbers when p(XXX) is detected in the book filename.
- Automatically uses Characters per page for the stable page calculation.
- Automatically calculates the required Characters per page value based on the target physical page count.
- Performs multiple refinement passes to improve the final page count.
- Saves the calculated page settings for the individual book.
- Added manual execution via More tools → Page Calculator Auto.
- No other KOReader plugin is required.

# v1.1 · 2026-08-20

##  What's New

### Automatic Stable Page Numbers

Stable Page Numbers are now enabled automatically when PageCalc Auto detects a `p(XXX)` page target in the book filename.

You no longer need to manually enable:

**Navigation → Settings → Stable page numbers → Use stable page numbers**

### Improvements

- Automatically enables Stable Page Numbers when a `p(XXX)` target is detected.
- Keeps the existing automatic page calculation and adjustment logic unchanged.
- Only affects books processed by PageCalc Auto.
- No manual configuration required.

###  Example

A book named:

`The Hobbit p(310).epub`

will automatically:

1. Detect the `p(310)` target.
2. Calculate the required Characters per Page.
3. Build the synthetic page map.
4. Enable Stable Page Numbers.
5. Adjust the page count to match the target.

# v1.0 · 2026-08-14
