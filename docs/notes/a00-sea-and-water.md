# A00's sea and water

What the seaside field (A00, the Starting Beach and the Town of the Fishermen) draws as water, read live on
2026-12-01 from the opening (the fisherman's shore shot) and the town.

## Where the sea is drawn

- **The backdrop band.** The tile grid (`field-tile-grid.md`, node 0x800ED018) draws the whole panorama: a 36x72-tile
  map (tpage 0x000E, CLUT base (1008,250)) whose rows 0-6 are sky with clouds, rows 7-10 the horizon band of sea in
  palette 5 (CLUT row 255) and rows 11-71 open sea, every tile but the band in palette 0. Its scroll inputs
  0x1F8000F2 (X) and 0x1F8000F0 (Y) are camera angles (4096 a turn): one turn scrolls 2304 px across and 2280 px
  down. A perspective at H = 350 turns 2199 px, so the backdrop is a panorama at infinity, but its painted horizon
  is not the camera's level line: at the town's windmill the level line is row 24.5 and the painted horizon row 51.
- **The shore sea.** Near the shore, the sea is ground geometry: records of the ground lists that entityLoop
  `0x801401B8` draws (`OverlayGroundGt3Gt4`), world-space vertices under the camera matrix at 0x1F8000F8. It is two
  layers:
  - the seabed, opaque gouraud GT3/GT4 (op 0x34/0x3C) at world Y = 640, tpage word 0x000E (page (896,0), 4bpp), CLUT
    0x3A7F (1008,233), u 176-222 v 208-255: dark teal stones;
  - the water surface, semi-transparent GT3/GT4 (op 0x36/0x3E), B+F (tpage word 0x002F: page (960,0), 4bpp, semi
    mode 1) at world Y = -128, CLUT 0x3AFF (1008,235), u 0-62 v 72-135: a 64x64 tileable caustic pattern, vertex
    colours 0x00 to 0x80 per corner.
  World Y points down, so the surface lies 768 units above the seabed. Each record maps one whole texture tile (62x63
  texels) onto its own quad, about 470 to 700 units a side; the UVs follow no world lattice. Records sit in the area data
  (0x801A0000-0x801F0000 in the opening's RAM).
  The surface's corner colours are 0x80 inside a patch and 0 on its outer corners, so the water fades out into the
  backdrop where its records end; the seabed's are mostly 0x40-0x50, 0x10 at the rims. In the town state 99 surface
  records (78 GT4, 21 GT3) span x 25..21292, z 1833..12541; the patch at x 0..3200, z 1800..7000 is the opening shore's.
- **Ground map.** `g_GroundMap` `*0x800ECF78`: s16 columns, s16 rows, then one s16 slot index per 0x280-unit cell,
  cell (column, row) at `map + 4 + 2 * (column * rows + row)`, -1 for none (A00: 34 x 20). The grid gather
  (`0x8013F4DC`) lists the slots of the cells it draws; the list's table (`list + 12`) is the map itself.
- **Ground list slots.** entityLoop reads a 16-bit index list into a table; `table + index * 4` is the slot itself: a
  counts word (GT3 count in bits 0-7, GT4 count in bits 16-23) followed by the GT3 records, then the GT4 records.
  GT3, 36 bytes: +0 rgb0 | code, +4 rgb1/rgb2 packed (rgb1 = w & 0xF0F0F0, rgb2 = (w << 4) & 0xF0F0F0), +8 uv0 | clut,
  +12 uv1 | tpage, +16 xy0, +20 z0 | z1, +24 xy1, +28 xy2, +32 z2 | uv2.
  GT4, 44 bytes: +0 rgb0/rgb1 packed, +4 rgb2/rgb3 packed, +8 uv0 | clut, +12 uv1 | tpage, +16 uv2 | uv3, +20 xy0,
  +24 z0 | z1, +28 xy1, +32 xy2, +36 z2 | z3, +40 xy3.
- **Pools.** The pool under the waterfall in the town is the same water surface (CLUT 0x3AFF, u 0-62 v 72-135, B+F)
  over its own floor, from the same entityLoop.
- **Waterfall foam.** Page (960,0), CLUT (1008,210), u 128-190 v 72-135, B+F.

## Animation

The water does not scroll: A00's palette cycle `FUN_80115B88` (descriptors at 0x80147D84) reloads CLUT rows. Over 21
frames of the opening the CLUT rows at x 1008 that changed were 210, 221-222, 226-229 and 231-235 (the foam 210, the
seabed 233, the water surface 235) and 253-255 (palettes 3-5 over the backdrop's CLUT base; its map draws palette 5).

## Where Tomba can be in the water

A00's water floors (`hazard-falls.md`) are the waterfall cave's pools, not the sea: sector 22 (x 14272..15039,
z 7296..11135) and sector 34 (x 16192..19967, z 7168..10943), floor y -128 (and sector 17's 0xC101 lines at y -640).
In sectors 0x1D and 0x1F `TombaTick_hazardFloor` makes y -2020 a water surface with no water line. No sector covers
the open sea: the start beach is sector 1, a straight run x 3200..14399 at z 3968, whose neighbour bytes are 0/0, so
its x 3200 end holds Tomba (`Collision_sectorRunEnd`). Sectors, runs, cells, lines, the camera and how swimming
follows runs: `collision-sectors.md`.

## Free RAM

0x8014E944-0x80157000 is not read or written while A00 is resident: no static reference from MAIN or A00 and no store
in a store watch across six A00 entries (2026-12-02).
