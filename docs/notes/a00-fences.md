# A00's fences

Read live in A00 (entry 0, the village's hill) on 2026-12-02.

- **Records.** A00's wooden rail fences are ground GT4 records (`a00-sea-and-water.md`, Ground list slots) that
  `OverlayGroundGt3Gt4_entityLoop` (0x801401B8) draws: one textured quad per fence panel in world space, about 290
  units long and 180 high.
- **Two faces.** The GT4 leaf culls by NCLIP, so each panel is two records with the same four corners in opposite
  order, one after the other in the slot: the first with colours 0x84/0x74, the second 0x48/0x47. Only the one facing
  the eye draws.
- **Art.** 4bpp page 9 (tpage word 0x0009 in the record), CLUT 0x2FF2 = (800,191), texels u 216-254, v 232-255: two
  posts and two rails, CLUT entry 0 clear between them. The corners map the whole rectangle: (216,232), (216,255),
  (254,232), (254,255).
- **Not the only pairs.** Other back-to-back pairs in the same ground data carry other cutout art: a foliage card
  (CLUT 0x2F72, page 0xB, u 72-141 v 96-159), a pole with rungs and an oar (CLUT 0x3EF3 and 0x3D73, page 0xB) and a
  rope ladder (CLUT 0x3032, page 0xC). The pairing alone does not mark a fence; the art does.
- **Rope ladder pieces.** 63 texels wide (u 192-254) for each piece; the top piece narrows with the rope, its UVs
  (233,40), (254,103), (216,40), (192,102), so an art's corners need not be its bounding box's.
