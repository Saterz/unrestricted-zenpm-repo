# v0.5.0 · 2026-08-24

Completes the v0.5 schema-driven keyboard roadmap.

Highlights:
- Printable keys are passed to the active Rime schema without Lua-side case conversion or a hard-coded alphabet.
- Shift, punctuation, unhandled-key fallback, and rebuilt keyboard callbacks behave consistently.
- The native wrapper uses ABI v3 with a generic key-processing channel.

Assets:
- kindlepw2: ARMv7 EABI5 softfp build for the legacy Kindle target; verified on Kindle Paperwhite 3.
- kindlehf: ARMv7 EABI5 hard-float build for Kindle firmware 5.16.3 and later; developer build and ELF validation completed, but not yet tested on a physical kindlehf device.

Each archive has a matching SHA-256 checksum file.
