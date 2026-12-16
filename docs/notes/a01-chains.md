# A01's chains

Read live in A01 on 2026-12-16.

- **Drawer.** `Chain_draw` (0x80129114) calls `Chain_drawPieces` (0x80128B08), which draws a chain as one GT4 per
  0x50 units of its length, in the chain's own frame (x ±half its width, z 0, y down the chain), through
  `QuadRtptSubmit_a01` (0x80133F38), A01's copy of MAIN's quad submit FUN_8003B320.
- **Hook.** The last piece spans 0x32, not 0x50, in every mode but 2.
- **Light.** Mode 2 submits code 0x3D (raw texture). The others submit 0x3C, gouraud-lit per corner by
  `Chain_lightCorners` (0x80128864).
- **Art.** Page 0xF, CLUT 0x3FBF (beige) or 0x3F7F (teal), u 0..0x10, v 0xE4..0xF4. Each piece shows one face-on link
  between the halves of two side-on links. Row v 0xF2 is the face-on link's rim, bright at u 1 and dark at u 4.
