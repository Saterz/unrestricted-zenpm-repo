# v1.0.0 · 2026-07-15

- initial release 
    Shows a short meaning above difficult English words while reading, taken from
    whatever StarDict dictionaries the reader already has, so the hints come out in
    their language with nothing to download.
    
    How it works, and why it works that way:
    
    * Rarity decides which words get a hint, from a 1.7 MB pack built from three
    sources doing the one job each is good at -- wordfreq for how common a word
    is, ECDICT for base forms ("murdered" -> "murder", the biggest single cause
    of missed hints, since most dictionaries only carry lemmas), CEFR-J for
    learning stage. ECDICT's own frequencies are not used: they rank "was" 41040th.
    
    * Meanings are extracted from free-text dictionary entries, whose format no
    standard governs. Each dictionary's part-of-speech labels are learned from the
    dictionary itself rather than hardcoded, so "Subst." and "n.m." are handled
    without knowing German or French.
    
    * The word walk costs ~140ms a page and an sdcv call ~150ms whatever it is
    asked, because the cost is starting the process. So words are cached once
    ever, and pages are worked out before the reader turns to them; a page turn is
    left with only the box lookup, which is milliseconds.
    
    * Names are filtered by capitalisation over the whole book, without which a
    character called Trig is hinted from the rare adjective "trig".
