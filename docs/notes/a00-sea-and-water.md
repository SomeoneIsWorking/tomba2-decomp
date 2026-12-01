# A00's sea and water

What the seaside field (A00, the Starting Beach and the Town of the Fishermen) draws as water, read live on
2026-12-01 from the opening (the fisherman's shore shot) and the town.

## Where the sea is drawn

- **The backdrop band.** The tile grid (`field-tile-grid.md`, node 0x800ED018) draws the far sea as 16x16 tiles in
  palettes 3-5, under a sky in palette 0. Its scroll inputs 0x1F8000F2 (X) and 0x1F8000F0 (Y) are camera angles
  (4096 a turn): one turn scrolls 2304 px across and 2280 px down. A perspective at H = 350 turns 2199 px, so the
  backdrop is a panorama at infinity: its horizon is the camera's level line.
- **The shore sea.** Near the shore, the sea is ground geometry: records of the ground lists that entityLoop
  `0x801401B8` draws (`OverlayGroundGt3Gt4`), world-space vertices under the camera matrix at 0x1F8000F8. It is two
  layers:
  - the seabed, opaque gouraud GT3/GT4 (op 0x34/0x3C) at world Y = 640, tpage word 0x000E (page (896,0), 4bpp), CLUT
    0x3A7F (1008,233), u 176-222 v 208-255: dark teal stones;
  - the water surface, semi-transparent GT3/GT4 (op 0x36/0x3E), B+F (tpage word 0x002F: page (960,0), 4bpp, semi
    mode 1) at world Y = -128, CLUT 0x3AFF (1008,235), u 0-62 v 72-135: a 64x64 tileable caustic pattern, vertex
    colours 0x00 to 0x80 per corner.
  World Y points down, so the surface lies 768 units above the seabed. Records sit in the area data
  (0x801A0000-0x801F0000 in the opening's RAM).
- **Pools.** The pool under the waterfall in the town is the same water surface (CLUT 0x3AFF, u 0-62 v 72-135, B+F)
  over its own floor, from the same entityLoop.
- **Waterfall foam.** Page (960,0), CLUT (1008,210), u 128-190 v 72-135, B+F.

## Animation

The water does not scroll: A00's palette cycle `FUN_80115B88` (descriptors at 0x80147D84) reloads CLUT rows. Over 21
frames of the opening the CLUT rows at x 1008 that changed were 210, 221-222, 226-229 and 231-235 (the foam 210, the
seabed 233, the water surface 235) and 253-255 (the backdrop sea's palettes 3-5).
