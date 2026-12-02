# Gem records

The floating gems of a field are not actors: one node with behaviour `beh_record_list_scanner` (0x8004CE14) owns a table
of records and draws every shown record as a billboard. Read live in A00 (node 0x800EDE28) on 2026-12-02.

## The node

- On its first step it takes its record table from `0x800A3F00[node+3]` into node+0x6C, clears node+0x74 and calls
  0x8004B354. Each later step rebuilds node+0x70, a bit per record: a record whose flag (record +0xA, through
  `Bit_test7EC`, or `Bit_test868` when record +2 has bit 0x80) is clear and whose node+0x74 bit is clear is shown
  when 0x80077ACC finds its position in view. A record whose +0 byte is 0xFF ends the table; its index goes to
  node+0x6A (the count) and node+0x0B becomes 0x1F, the render type that `Render_objListWalk3` sends to
  `RecordList_draw`.
- Record, 16 bytes: +1 0x05, +2 flags (0x80: flag in the second bank), +3 kind, +4/+6/+8 s16 world x, y, z,
  +0xA s16 flag index, +0xC s16 area word.

## Drawing

`RecordList_draw` (0x8004CC88) runs for each shown record: it copies the record's kind to node+3 and its position
to node+0x2C/0x30/0x34 (s16 << 16), calls `BillboardKind_apply` (0x8004A828), then:

- kinds 0, 1 and 4-10: `Render_billboardCompose1`. Kinds 4-10 first advance the sprite animation pointer node+0x38
  by `((clock % 20) & ~1) * 2`, where the clock is the u16 at 0x1F80017C: the gem turns through its frames with the
  frame clock, not with its own animation;
- every other kind: 0x8004B374 (a0 = node, a1 = 0), then `Render_billboardCompose2`.

`BillboardKind_apply` reads the kind's 8-byte entry at 0x800A29CC: +0 s16 animation, +2 u16 (bit 15 sets node+0xD
bit 0; a low part of 1 takes the animation set from `0x800A58FC[mode byte 0x800BF870]` and clears node+0x5C, any
other value is stored in node+0x5C and uses the set at 0x80017334), +4 and +5 u8 the box (node+0x80/0x84, doubled at
node+0x82/0x86), +6 u16 into node+0x68. `Render_billboardEmit` writes a non-zero node+0x5C over each packet's CLUT.

| kind | animation | +2 (CLUT) | box |
|---|---|---|---|
| 0, 1 | 0 | 0x3EDF, 0x3F1F | 36x30 |
| 4-10 | 1 | 0x2B1F, 0x2A5F, 0x2B9F, 0x2A9F, 0x2B5F, 0x2A1F, 0x2ADF | 48x48 |

Kinds 4-10 are one gem in seven colours: the animation's frames are a 20-facet cut drawn in six turns, 32x32 texels
on texture page 0x65 (4bpp, page (320,0)) at u 144-239, v 0-63, each colour a CLUT row of 16 shades. The same page
holds a round brilliant cut in six turns at u 0-143.

`Render_billboardEmit` builds each sprite's corners with 0x8003B220 from the animation particle: +0xE/+0xF s8 the
offset, +0xA/+0xB u8 the width and height, all times 5 view units, at z 0, under the composed matrix whose rotation
is only RotZ(node+0x5A) and whose translation is the camera times the record's position.

## Spawned gems

A gem that pops out of a chest or a drum post is an item actor, not a record: behaviour `0x8004C238` runs
`BillboardKind_apply` on itself in its first state with its kind at node+3, so a gem actor carries kind 4-10 and that
kind's CLUT at node+0x5C. Its render type 0x11 sends it to `Render_billboardCompose2` from both object walks
(`0x8003BCF4`, `0x8003BF00`). Read live in A00 on 2026-12-02 (node 0x800EE268, kind 4, CLUT 0x2B1F).
