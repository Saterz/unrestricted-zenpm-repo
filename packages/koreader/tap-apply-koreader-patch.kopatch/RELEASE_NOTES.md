# v2.0 · 2026-12-06

I recently noticed that quickly changing a value with repeated taps could also close the dialog without applying the changes (koreader's fault). I fixed this by optimizing the numeric pickers so they no longer rebuild the entire dialog after every arrow press, while keeping the Apply button updated. I also added a safeguard to preserve the latest adjustment if the dialog closes unexpectedly.

# v1.0 · 2026-11-28
