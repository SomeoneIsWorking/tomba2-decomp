# A02's sand pit

The sorting room's pit that the barrow fills, `SandPit_tick` (0x80118590, behaviour of the pit's object). Disassembled
from a live A02 image on 2026-12-22.

- **Count.** `0x800BF9C7` (saved): bits 0..6 the loads poured, bit 7 the pit's first-look message shown, set by the
  message's own steps before any load and set again when the third load fills it.
- **Pour.** The barrow sets the pit's +0x2B to 1 for one step. State 1 (+0x04) then shows the message
  `0x80129D54[loads]` (48, 49, 50), adds one load and moves the surface +0x32 to `0x80129D4C[loads]`.
- **Filled.** When the new count is 3 it plays 0x80040C00(12), sets bit 7, state 2 and +0x05 to 0x80. State 2 only
  draws. A room entered with `0x800BF8C0` at 0xFF starts in state 2.
