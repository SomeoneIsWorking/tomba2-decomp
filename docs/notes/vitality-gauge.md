# Vitality gauge

The HUD's vitality gauge is `FUN_80025934` (block, show flag, flag colour), called by the HUD draw `FUN_80025D98`.
Vitality is the halfword `0x800E7FEE` and its maximum the byte `0x800BF87D` (`hazard-falls.md`). The foot gauge
`FUN_80025744`, drawn at (32, 200) while `0x800ED065` is set, is a different element. Read from the decompiled
bodies and the packets of one frame in the beach town (area 0), 16:9.

## How it is drawn

All parts go through the sprite-part emitter `FUN_8007E1B8` (place, definition, definition base, attributes): one
FT4 per 16-byte part, raw-textured, page 6 (4bpp at (384, 0)), linked into ordering-table bucket `attributes[1]` = 8.
Attribute bit 0x8000 sets semi-transparency (code 0x2E); the low nibble of `attributes[0]` picks the mirroring
(0 none, 1 u, 2 v, 3 both). A u-mirrored part swaps its left and right corners and takes u - 1 at each.

1. Segments: for i below vitality, part i of the layout `0x8009D30C[block+10]` (4 bytes a part: definition index,
   x, y, attributes) through definition `0x80017334[index]`; for i from vitality to the maximum,
   `0x80017334[index + 1]`, the same shape in the empty CLUT. Full segments use CLUT 0xB2DF, empty 0xB31F. Two
   16x16 shapes on the page, the diagonal sector at (0x28, 0x10) and the side sector at (0x38, 0x10), cover the
   eight 45-degree sectors by mirroring.
2. Digit: `FUN_8007E6DC` draws sprite `0x80017334[vitality + 0x11]` at (32, 32), a 16x16 cell with digit n at u 16n
   on page 6, CLUT 0xB3DF, after its own DR_TPAGE 0xE1000006.
3. Ring and disc: definitions `0x80017334[4]` then `[3]` at (32, 32), semi-transparent (B/2 + F/2), each a left half
   and its u-mirrored right half. Disc 16x24 at (16, 21), ring 24x48 at (8, 8).

The halves of the disc and the ring both cover column 31, the art's centre: the left half spans [x, x + w) and
the mirrored half starts on its last column. That column is blended twice, so it shows as a darker seam on the
console too.

## The art

Centre (31.5, 32). Ring r 9.4 to 23.5: (0, 0, 248) above row 39, (0, 0, 192) to row 42, (0, 0, 136) below. Disc
r up to 9.3: (0, 232, 8) above row 36, (0, 176, 8) to 37, (0, 128, 8) below. Segments r 11 to 22; a full one runs
from (240, 192, 232) inside through (248, 152, 248), (240, 112, 184), (240, 72, 120) and (240, 32, 56) to
(240, 0, 0) beyond r 20.3; an empty one is (0, 0, 8). Each sector leaves about 3 degrees at the vertical, 5 at a
diagonal and 4 at the horizontal: the upper-right diagonal sector's ink spans -87 to -50 degrees, the side sector's
-40 to -4.

The digits' CLUT 0xB3DF holds four families: red 13-14 on rim 12 (0), gold 2-4 on rim 5 (1, 4, 6, 9), cyan 6-7 on
rim 8 (2, 5, 7) and pink 9-11 on rim 12 (3, 8), with index 1 as a white highlight. Ink boxes within each cell,
inclusive: 0 (2-13, 1-14), 1 (5-9, 0-14), 2 (2-12, 0-13), 3 (1-12, 0-14), 4 (1-14, 0-14), 5 (3-12, 0-14),
6 (2-12, 0-14), 7 (3-14, 1-14), 8 (2-12, 0-14), 9 (2-12, 0-14).
