# Water surfaces

Where Tomba! 2 draws water, for psx-tomba plan 0075 (better water). Read on 2026-12-06 from RAM dumps taken at
entry 0 of every area (`door <area> 0` from a Continue), each area's ground map `g_GroundMap` (`*0x800ECF78`, layout in
`a00-sea-and-water.md`) walked slot by slot, its records grouped by CLUT and texpage, against the CLUT rows the area's
palette cycle routines upload (psx-tomba `game/render/palette_cycles.cpp`, `ScriptedPaletteCycles` and the stepped
rows). A00 is confirmed in picture (`a00-sea-and-water.md`); the other areas' rows are the candidates the dumps show,
to be confirmed in picture as each is taken on.

## Owner, state and slots

- **Owner.** Every surface below is ground records drawn by the ground emitter: entityLoop `0x801401B8` with A00's
  leaves `0x8013FB88` (GT3) and `0x8013FE58` (GT4), or an area's copy of the leaves under its scenery walker (A02
  `0x801246A4`/`0x8012496C`, A07 `0x8012C7E0`/`0x8012CAA8`, A0L `0x8010AA4C`/`0x8010AD40`). One packet a record.
  A0D and A0E draw their lakes from their own leaves (A0D `0x801131B0`, A0E `0x80113DE0`/`0x80113AEC`), found by
  attributing each ordering-table packet to the function that stored it (`otattr packets`) at entry 0. A08's water
  is not ground records: its scenery walker `0x8012A7CC` loads the scene camera block `0x1F8000F8` into GTE CR0-7, as
  entityLoop does, and lists field objects through A00's object pair copy `0x80140FBC` (GT3) / `0x801411D8` (GT4),
  whose records share the ground layout (CLUT at +10, page at +14).
- **Surface.** World-space corners in the record (GT3 36 bytes, GT4 44); each record maps one whole texture tile, so
  the texture follows no world lattice. The vertex colours fade a patch's outer corners to 0 into what is behind.
- **Flow phase.** None in geometry, and no ground water record scrolls. A08's field-object pair scrolls the UVs of
  records with flag bit 2 by the halfword at `0x80145A6E`, built from the bytes `0x80145A6C`/`D`, each stepping 0x40 and
  wrapping at 0xC0: a 3x3 flipbook of 64-texel tiles (the GT3 adds it to uv0 twice and never to uv2). The motion is the area's palette cycle reloading
  the surface's CLUT row (A00 `FUN_80115B88`, descriptors 0x80147D84; one countdown and script position a row).
- **Ordering-table slot.** The record's own depth bucket, `ground_otz_index` of its SZ: the record's flag (byte 3 of
  `+4` in both) mode 1 the farthest corner, mode 2 the nearest in A00
  (`OverlayGroundGt3Gt4::kA00`) and the farthest in the walkers' copies, otherwise AVSZ3/AVSZ4. A00's surface records
  carry flags 0, 2, 4 and 6.
- **Objects in it.** Tomba's water floors are collision sectors, not the drawn records (`hazard-falls.md`):
  `Tomba_waterFall` (`0x8006762C`) plays the area's splash in areas 0, 6, 8, 13 and 14; A08's falls are actors of kind
  0x5A (`Waterfall_tombaContact` `0x8010D334`). Each area's splash is a pair of effect nodes (pool 0 at `0x800ED8D8`,
  0x34 of 0x88 bytes, +1 drawn, +3 the tag: an overlay row | 0x80, a MAIN row bare, +0x2C/+0x30 world x/z): A00
  `0x8010CAEC` 0x10D/0x107, A06 `0x801147CC` 0x704/0x709, A08 `0x8011370C` 0x909/0x90A, A0D `0x8010ACC0` MAIN 8,
  A0E `0x8010B4F4` 0xF06/0xF0C (the overlay table index is the area + 1). Tomba's entry: G block `0x800E7E80` +4 group
  2 substate 3 (thrown back, the A00 sea without the suit) or 4 (`Tomba_waterFall`); swimming is group 1 mode 0x1D or
  0x32.

## By area

Each row: CLUT word (its VRAM row), texpage word, blend, records in the map, world Y.

| area | CLUT (row) | texpage | blend | records | Y | what |
|---|---|---|---|---|---|---|
| A00 | 0x3AFF (1008,235) | 0x002F | B+F | 116 | -157..-83 | the sea's shore water and the pools under the waterfall (confirmed) |
| A00 | 0x38FF (1008,227) | 0x002F | B+F | 31 | -923..-757 | the town's upper pool and stream (rows animated) |
| A00 | 0x3ABF (1008,234) | 0x002F | B+F | 26 | -7211..-4598 | the waterfall itself, vertical (u 192-254); confirmed in picture from entries 2 and 11 |
| A00 | 0x34BF (1008,210) | 0x002F | B+F | 25 | -661..-593 | the waterfall's foam; confirmed in picture from entry 2 |
| A06 | 0x3DB3 (816,246) | 0x002C | B+F | 37 | -1280, flat | lake surface over the same art drawn opaque (194 records, Y -1286..) |
| A08 | 0x7DEF (752,503), 0x7E6F (752,505) | 0x0039 | B+F | 17, 14 | -5056..-4255 | water over the opaque rows 504/505 (60 records); A08's cycle has 25 descriptors |
| A08 | 0x367F (1008,217) | 0x002F | B+F | 22 | -6656..-5632 | falls' spray (row not animated); at entry 0 drawn by `0x8011731C` (49 packets) and the GT4 leaf `0x801411D8`, not a surface |
| A0D | 0x3EB3 (816,250) | 0x000A | opaque | 252 | -1024, flat | a lake drawn opaque, its row cycled by `FUN_8010B288`; at entry 0, 74 packets from A0D's own GT4 leaf `0x801131B0`, in the lower half of the picture where the lake shows |
| A0E | 0x3D32 (800,244) | 0x000A | opaque | 113 | -2752, flat | a lake drawn opaque, its row cycled by `FUN_8010BEB0`; at entry 0, 42 packets from A0E's own leaves (`0x80113DE0` GT4, `0x80113AEC` GT3), at the foot of the picture |
| A0L | 0x3DFF (1008,247) | 0x002F | B+F | 19 | -901 | pool at x 5827..10102, z 10762..16558 (A0L has no palette cycle); A0L is the ending, entries 4 and 5 near it. Row 490 (0x7AA7, page 0x003A), once listed here, is the vertical rock walls around it (2026-12-08 RAM dump) |

The splash areas (0, 6, 8, 13, 14) are exactly the areas with a flat animated or B+F surface above. Areas 5 and 9
dumped the same groups (mode 0 blends on page (640,0), rows 204-234), so one of the two entries left the other's map
resident; they are not counted. A04 has a narrow B+F strip (0x3DBF, x 5054..5601 along z 10176..15679), a stream
candidate.
