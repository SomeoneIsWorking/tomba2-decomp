# Sector visibility gates

`0x800E7EAA` (`g_TombaSector`, Tomba's node + 0x2A) is the collision sector Tomba stands in. `FUN_800783DC`
seeds it from the area entry's sector word (low 7 bits) or from the saved sector `0x800BFE38`, and
`FUN_800440B4` updates it as Tomba moves.

Many A00 behaviours decide an object's visibility from that sector rather than from the view: outside a fixed
sector range they return "hidden" without running a cull, because from those sectors the 4:3 camera never
frames the object. About thirty sites in the seaside field's code read the byte.

## `FUN_80130AC4` (`Assembly_viewGate`)

The visibility gate of the multi-part assembly `FUN_8012EB54` (the stones on the cliffs past the rope bridge,
placement records 13-24). Returns 1 to show the node this frame. Frame 0x30, `s0` at +0x28, `ra` at +0x2C;
each tested part's offset from part 0 (`node[0xC0 + 4i] + 0x2C/0x30/0x34` less part 0's) is stored as three
halfwords at sp + 0x10 + 8k before the tests run.

- `node[0x60]` bit 0 clear: sectors 19-23 show it; sectors 14-18 and 24-27 show it when
  `FUN_80077A4C(node, offset of part 2)` keeps it; any other sector hides it.
- bit 0 set: sector 12 and above hides it. Bit 1 set: shown when `FUN_80077A4C` keeps part 1, 2 or 3 (in that
  order, first keep wins). Bit 1 clear: sector 1 hides it unless `0x800BF89C` is 2; otherwise shown when part 1
  or 2 is kept.

## `FUN_80129C00` (windmill crank)

`node[3]` 0: sector 31 with Tomba x below 8710, or sectors 26-30 with `0x800E7FC7` set, show it; otherwise
`FUN_8007778C` (the object cull) decides. `node[3]` 1: sectors 23-27 with `0x800E7FC7` set show it; otherwise
it stays hidden. Showing advances part 0's spin (+16 at `rec + 0xC`).

## `FUN_801341E8` (rope bridge renderer)

`FUN_8003BCF4`'s mode-0 arm for the rope bridge (type 1, behaviour `FUN_80134FD8`). It draws the bridge mesh through
`FUN_8003CCA4` unless Tomba is in sector 1 with x (`0x1F800160`) below 0x2A95; then it draws the four ropes, each
from a deck corner (part 0 or the last part, x ± 0xEB) to a fixed anchor at y/z (0xF894, 0x1130) or (0xF736, 0x16AC),
through `FUN_80134064`.

`FUN_80134064(node, length)` draws one rope under the rotation about X (`ratan2` of the rise) and the deck end the
caller loaded: a strip along local -y of `length / 0x78` POLY_FT4 quads of 0x78 units and one of the remainder, each
with the whole art, half its width (`node + 0x6C`) either side of the axis in x, through `FUN_8003B320` with bucket bias
-8. The art is on the node: tpage `+0x60`, CLUT `+0x62`, the four corner UVs `+0x64`..`+0x6A`; the packet is raw
(GP0 0x2D, colour 0x80).

## `FUN_8013FAE0` (`Ground_cellVisible`)

The ground grid's own visibility test, called by `Ground_gatherCells` `0x8013F4DC` for each cell its view triangle
covers. `g_GroundCellBits` `0x8014C804` points at one byte per cell, rows of 0x34 cells by z; bits 4-7 say which view
groups draw the cell. It returns the cell's byte masked with `g_GroundViewGroup` `0x8014C800` shifted left 4, so a
cell draws only when the current view group's bit is set. From the cliff top in sector 27, the town's cells carry no
bit of the cliff's group, so the town ground stays undrawn however long the triangle is.

The gather's triangle is cast at the camera's yaw ± `0x800A3F94` (0x1C7, about 40 degrees), wider than the 4:3 frame's
atan(160 / 350), about 24.6 degrees; the bits are what fit the ground to the frame. In A00's seaside field (view group 2,
camera at cell 21.7, 12.6 looking down z), cells (18,5), (18,6) and (19,6), about 30 degrees right of the view axis,
carry no bit of the group though the triangle covers them.
