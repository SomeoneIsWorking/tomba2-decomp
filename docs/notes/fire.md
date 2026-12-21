# Fire

Where Tomba! 2 draws fire, for psx-tomba plan 0077 (better fire, goal G007). Read on 2026-12-06 from `MAIN.EXE` and
`A01.BIN` with the decomp pipeline, and checked in the running port at area 1 (`warp 1/0`). Area 1 is the second
region of the map screen (area -> region byte `0x800A55C8` -> name `0x800A2B64`): 0 The Starting Beach, 1-3 and 9
Large Mine Underground, 4-5 Kujara Ranch, 6 Donglin Forest, 7 Circus Village, 8 Water Temple, 10-15 Evil Pig Battle.

## Effect nodes

Every flame is an effect node: the 0x34 nodes of 0x88 bytes at `0x800ED8D8` (pool 0 of `Spawn`), allocated by
`Spawn_spawnAndInitBody` `0x8003116C` (a0 kind, a1 an optional s16 x/y/z place at +2/+6/+0xA, a2 the OT bias), which hands
the node to `Effect_setKind` `0x80028E10`. The kind's high byte picks a table of {update, draw, data} triples: 0 MAIN's
`0x800A20B4`, 1..0x16 a per-overlay table (2 is A01's `0x8013882C`); the low byte is the row. The node takes the update
at +0x1C, the draw at +0x18, render-walk class 0x20 at +0x0B (the walk `0x8003C048` calls +0x18 for that class) and
tag `row | 0x80` at +3 (MAIN rows keep the bare row).

| field | what |
|---|---|
| +0x01 | drawn this frame (the update copies the parent's) |
| +0x04 | state: 0 set up, 1 burning, 2 dying, 3 freed by `Spawn_despawn` `0x8007A624` |
| +0x07 | sub-kind, set by the spawner |
| +0x10 | the parent object, whose +0x10 points back at the node |
| +0x2C, +0x2E, +0x30 | s16 world anchor x, y, z |
| +0x32 | s16 OT bias, -50 for flames |
| +0x34 | u16 width scale, u16 height scale (0x100 the frame as drawn) |
| +0x3C, +0x40 | frame-script cursor and the next cursor the draw leaves |
| +0x50 | frame table: one record list a frame |

## A01's flames (kinds 0x201-0x203)

- **Update** `Flame_tick` `0x8012E1B4`. State 0: script `0x8013881C` (bytes `00 01 02 03 04 05 06 87`: frames 0-6,
  then 7 with the hold bit, after which the update restarts the script), frame table `0x801387FC` (large) when
  sub-kind is 1 or 2, else `0x801387DC` (small), bias -50. State 1, every tick: the cursor steps, +1 copies the parent's
  drawn flag, and unless the tag is 0x83 the scale pair is re-rolled: width 0x100, height base + (rand & 0x2F), base
  0x100 for sub-kinds 0 and 3, 0x180 for 1, 0x200 otherwise. So a flame's frame changes every tick and its height
  flickers by up to 18 % a tick. State 2: the height drops by 0x20 a tick to 0x60, then state 3 frees it.
- **Draw** `0x800286CC` (psx-tomba `FxSpriteAnchored::AnimatedQuads`): the anchor through the scene camera (RTPS, DQA
  6, so MAC0 is the scale), the scale pair times MAC0 >> 8, then `PackedMesh_screenQuads` `0x8002847C` stamps the frame's
  records as screen quads around the anchor in the anchor's bucket, `(SZ3 >> 2) - 50` compressed.
- **Frames.** Each frame is one 36-byte record: one 64x64 texel cell of a 4x2 sheet on texture page (960, 0) (texpage
  word 0x002F, B+F), CLUT word 0x3F3F, every corner shaded 0x404040; corners x -32..32, y -48..23 (small) or x -47..47,
  y -101..23 (large). The sheet's cells: u 0, 64, 128, 192; v 48 and 112.
- **Spawners**, each a parent object's tick that hangs one flame on itself at its x, its y - 0x30, its z:
  `0x8011B100` (0x201, or 0x202 sub-kind 1 for tag 1; frees the flame by state 3 when the parent stops being drawn),
  `0x8011C19C` (the same, unconditionally), `0x8011DFEC` (0x201 at the parent's place), `0x80122A2C` (0x203 with the
  height from parent +0x6A), `0x80123A48` (0x201 into parent +0x14). The other calls of `0x8003116C` with a flame
  kind sit in `0x801222FC` (0x203), `0x801236CC` (0x202) and at `0x80123AB8` (0x202); `0x80120200` spawns 0x204.
- **The crawling fire slime** is the parent of the 0x203 flame (tag 0x83): its tick `0x801222FC` sets +0x6A to 0xA0 once,
  so its flame keeps scale 0x100 by 0xA0 (the update never re-rolls that tag), and moves it by its own +0x72 as it
  squashes. A flame wider than it is tall, as the cells are.
- **The pillar over the lava** is `0x801236CC` with its own tag 1 or 3: a 0x202 flame of sub-kind 2, the large cell at
  twice its height (tag 0 hangs a 0x201).
- **Not fire: the bubble**, kind 0x200, `0x8012E014`, spawned every 1-8 ticks by the area controller `0x80111410`
  (while `0x800BF873` and `0x800BF816` are clear) at x 0x4E0A + 0..0x3FF, y -6000, z 8000 + 0..0x7FF, rising 0x1A a tick
  with x/z drift of -16..+15 to y -0x1A0E, then popping. Drawn by `0x800288AC` (camera-facing: the update copies the
  negated camera angles), one 20x20 record at `0x80138160`: a 16x16 texel cell at u 0x78, v 0x58 of page 0x35 (320, 256),
  B+F, CLUT (352, 497), a grey sphere with a highlight. Script `0x801387C0` holds record 0 (scale 9) while it rises, then
  scales 7, 7, 9, 9, 11, 11 with CLUT rows +0, +0, +3, +3, +4 (rows 500 and 501 keep only the sphere's rim and an
  outline), so it swells and fades out over six ticks. Checked 2026-12-08 at the pipe area (`warp 1/13`, Tomba at
  x 21400), where its place lies under the area's pink surface.

## A01's flying pigs' flames

Not effect nodes: 0x108-byte objects whose +0x18 is their draw, `0x8012E868`. It projects the place (+0x2E, +0x32,
+0x36, s16) through the scene camera (DQA 6, bias 0), scales by the u16 pair at +0x60 and stamps the record list the
script byte at +0x64 (next at +0x68) picks in the frame table +0x6C. The records are the small flames' cells: page
(960, 0), CLUT 0x3F3F, 64x64, shaded 0x404040.

- **The flame a pig carries**: update `0x80133D74`, spawned by `0x8011638C`. Scale fixed at 0x30 by 0x80, table
  `0x80138B94`, script `0x80138BB4`; it follows the part matrix +0xD8 of its parent (+0x10).
- **Its breath**, a cone of puffs from the mouth: update `0x80133958` with tag (+3) 0, one spawned a tick by
  `0x80133CAC(tag, parent, place, velocity)` from the pig's ticks (`0x80117E54`, `0x80118EB4`, `0x80119300`, `0x80119B68`).
  Each lives five drawn ticks: +6 counts what is left, both scales grow by 0x19 a tick from 0, y drops by 8 times +6 a
  tick on top of the velocity. Table `0x80138B6C`, script `0x80138B8C` entered at a random byte.
- **Not fire: tag 1** of the same update, a round 32x32 puff in CLUT 0x383F (pink) sprayed every four ticks by
  `0x8011C998`, drawn by `0x8012E974` through the scaled-sprite writer (records `0x80137BEC`, bias -50).

## A06's blue fire

The only other overlay row whose draw is `0x800286CC` (every overlay's data scanned for `{update, 0x800286CC}` pairs
and for records on A01's sheet: none outside A01): A06's update `0x8013FBD0`. It hangs on its parent (+0x10): state 0
takes script `0x8014C818` (`00 00 01 01 ... 06 06 07 87`, each frame held two ticks, then restarted), frame table
`0x8014C7F8` (eight one-record frames), scale pair 0x300 by 0x500; each tick its parent is drawn it copies the
drawn flag, steps the cursor and sets width 0x300 + (rcos(+0x54) >> 5) and height 0x500 + (rsin(+0x54) >> 5) (`Trig_rcos`, `Trig_rsin`),
+0x54 advancing 0xCC; it goes to state 2 when the parent's state passes 1. The records:
64x64 cells of a 4x2 sheet on page 0x2E (896, 0), B+F, CLUT 0x3FBF (1008, 254), shaded 0x333333: blue flames. Seen
2026-12-08 at `warp 6/3` and `6/4` (one node each), drawn on a large blue face at the left of the screen.

## MAIN's fire burst (kind 6)

Row 6 of `0x800A20B4`: update `0x800330AC`, draw `0x800286CC`. Script `0x800A1EB8` (`00 00 00 01 01 01 02 02 02 03 03
03`, three ticks a frame, then the node frees itself), frames `0x800A1EA0`: six frames of 8-16 screen quads each,
expanding, in two texpage words (0x4035 and 0x4055 in the records' second word). One-shot. Its cells (page 0x35 at (320, 256)) are orange rays and pink
petals drawn additive, with green petals drawn subtractive (page 0x55) over them: a starburst, not a flame. No image
loads a0 = 6 before a call of `0x8003116C` or `0x80028E10`, so its kind is computed by its spawner, not yet found.

## In-betweens

The port's replay blends the node's anchor halves (+0x2C, +0x30: `DrawMotion` "effect nodes"); the flipbook frame and
the re-rolled height cannot be blended, so a 60 fps in-between shows the coming tick's frame and height (psx-tomba
issue 0046 saw the frame step).
