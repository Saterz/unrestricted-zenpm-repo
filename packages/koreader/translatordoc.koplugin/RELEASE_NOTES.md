# 2.0.0 · 2026-11-11

Bug fix

# 1.2.0 · 2026-09-06

### Updates

* **HTML/EPUB spacing bug fix:** Fixed words stuck together near inline tags (`<a>`, `<b>`, `<i>`, `<strong>`). The issue was caused by the translation API removing leading and trailing whitespace from each separately translated fragment. Now, `translateFragment` isolates this whitespace before translating and re-attaches it afterwards, preserving the original spacing.
* **Real progress during translation:** The static message *"Translating... please wait"* has been replaced with actual progress indicators:
  * **EPUB:** *"Translating chapter X of Y..."*
  * **HTML:** Real-time percentage based on the text fragments already translated.
  * **TXT:** *"Translating part X of Y..."*
