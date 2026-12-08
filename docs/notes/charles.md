# Charles

Read 2026-12-06 for psx-tomba plan 0064 (Charles co-op): MAIN decompiled with `decomp_pipeline.py`, `TOMBA2.DAT` and
`TOMBA2.IDX` read from the disc, and RAM and VRAM dumped live in A00 (town state), A02 (entries 0-8), A05 entry 0 and
A06 entry 17.

## What drives him

Nothing in the game controls Charles but scripts. He is an ordinary pool node (not Tomba's block G) with his own model
and the actor animation fields; the retail scenes that show him are the opening and NPC events (the coal-mining town's
house, the Kujara summit, the Donglin deep forest, the circus village, from the event lists in the prior art). There
is no follow AI and no player-input path for him: the only input read is Tomba's (below). At the town state none of
A02's entries 0-8 spawns him, though A02 loads his model (below): the node is event-gated.

## Model

- `TOMBA2.DAT` 0x863800..0x865E14 (9,748 bytes). Every one of the 48 `TOMBA2.IDX` sets lists it as optional entry
  11 of the 21 start/end pairs at +0x100, which `Asset_loadTexgroup` (0x80044F58) copies to `g_ModelEntries`
  (0x800FB170). Entries 0-2 are Tomba's normal models, 3-10 his suits, 11 Charles, 12 the mice.
- The file is byte-identical to the copy in A02's asset pack (DAT 0x14F314), which the area load puts at 0x801D7B14.
- Layout: u16 block count 18 at +2, then the 18 block offsets; each block is a part geometry block in Tomba's format
  (`tomba-model.md`); block 8 is empty. 240 primitives, all on texture page 0x17, CLUTs `0x7B5F`, `0x78DF`, `0x7CDF`,
  `0x7D1F`, `0x7D5F`, `0x7D9F` (x 496, rows 493, 483, 499-502).
- Tomba's normal model is 21 blocks / 17 parts with his own animation pointers (DAT 0x91CC): the two skeletons differ,
  so neither model can run the other's animations.

## Texture

Page 0x17 (VRAM 448, 256) is a character sheet that holds Tomba's and Charles's texels side by side: of the 4x4 texel
cells their polygons cover, 788 are Tomba's, 400 Charles's and 18 overlap (bounding boxes only). The page and the CLUT
rows 483-502 are byte-identical in A00, A02 and A06: Charles's texture is resident in every area measured.

## Loading a model entry

- `Asset_loadDescriptorChunk` (0x80045258, word index, slot) reads `g_ModelEntries[idx]..[idx+1]` synchronously from
  `TOMBA2.DAT` (base LBA `0x800BE100`) to the scene-data pointer `0x800ECF58[slot]`.
- The area load (`FieldTransition_areaLoadBd4`, 0x800452C0) reads Tomba's model, entry `0x800BF89E & 0xF`, into slot
  0x2F. Mid-area, Tomba's model change (`Tomba_modelChange`, 0x800624B4, from his mode tables 0x80058918 and
  0x80058F5C) streams entry `G+0x17E & 0xF` with the async read 0x80044CD4 to slot 0x2F (`0x800ED014`).
- `Tomba_suitWord` (0x80067EF4) maps the worn outfit to that nibble and never yields 11 or 12.
- A00, A01, A04, A05, A06 and A08 each have a load task that reads the entry its task byte +0x6E names into slot 0xF.

## Animation

The actor animation fields: +0x3C the ANMP, +0x7C the sequence table, +0x46 the current id. `Actor_animSelect`
(0x80041768, obj, id, blend) does nothing when the id is current, else `Actor_animSet` (0x80041718) writes +0x46,
clears +0x79 and attaches through `Animation::attach` (0x80077C40), or 0x80077CFC with blend frames.
`Actor_tableSet` (0x800416A8, obj, slot, table) with slot -1 points +0x7C at the resident human sequence table
0x80017FE8 (239 sequences) and +0x3C at scene slot 4 (`0x800ECF68`); otherwise +0x3C is `0x800ECF58[slot]` and
+0x7C the table given. Slot 4 is 0x801611CC with the same bytes in A00, A02, A03, A05 and A06: Charles's
animations are resident in every area measured, and only his model and record template are not.

Sequences of 0x80017FE8 that Charles plays: 0x58 (a 10-entry loop; his init and landing, the captive pose), 0x14
(one-shot; his freed jump's launch) and, from his A02 script, 0x02, 0xB9, 0xBC and 0xC3. His A01 script (0x80135C48,
handler `FUN_8011A27C`, template 0x801356AC) walks him with op 36 (0x80043108): op 29 `ffff` (the resident table),
op 30 sequence 8, op 36 with extended word 0x1000 (speed byte 0x10, 16 units a frame; the op's default is 10), then
op 30 sequence 2 with blend 4. So 8 is his walk and 2 his stand. Op 36 takes dist / speed frames, stepping +0x44 by
0x1000 / frames. `FUN_8007101C` is an easing point mover (a thirty-second of the distance, at least 6) whose caller
`FUN_8007156C` selects 0 as an animation ends; it is not a walk speed. Script op 29 (0x800416F0)
switches the table: his script selects A02's 0x80139240 before 0x29 and returns to the resident one with -1.

## His A02 actor

Handler `FUN_8011C52C` (A02). State 0 (on its second frame): `recordArrayInit(node, 15, 0x800ECFA4 slot,
0x801290E0)` (A02.BIN offset 0x20144; a failure marks the node gone), type 9, flags +0xB 0x40, collision box
+0x80..+0x86 = 0xAA, 0x154, 0x80, 0xF0; with sub-kind +3 = 0: Y 0xF858, facing 0x600, `ScriptInterp::init(node,
0x80139240, 0x8012A214)`, `Actor_tableSet(node, -1, 0)`, `Actor_animSet(node, 0x58, 0)`; +0x7B = 0x29. State 1:
render flag +1, `Cull::enqueueQueueA` (0x80077E7C), the sub-kind's step (`FUN_8011C2A0` the scripted freed jump,
`FUN_8011CA78` the talk path), `NodeXform::buildWithOffset` (0x800518FC), +0x29 and +0x2B cleared. State 3
despawns. `FUN_8011C2A0` ends with `ScriptInterp::step` and `animTick` (0x8004190C); its jump launches at
vy -0x2800 with gravity +0x380 a frame, velocities 8.8 added to the 16.16 position.

Other areas' scene nodes for him: A05 template 0x8013B634 (handler `FUN_80113348`) and A06 0x80141F80 (`FUN_80127C28`);
A00, A04 and A08 have none.

His A02 node is spawned by `FUN_8011C94C` (`Spawn_dispatch(3, 9, 0)`, kind +2 = 1, +3 the sub-kind, handler
`FUN_8011C52C`, +0x28 |= 0x80), whose one caller `FUN_80119E68` (A02) is the scene's character swap: it hands
`0x800BF844` (the actor the scene drives) to the new node at the old one's position. `FUN_80118C54` and
`FUN_801191B0` call it.

## Tomba is not an actor Charles can share

- Tomba is the 0x184-byte block G at 0x800E7E80, outside the object lists; his per-frame driver
  (`ActorTomba_frameTick`, 0x8005950C) and its mode tables address G and its globals directly (0x800E7FFE alone
  has 18 readers in 12 functions).
- Input arrives only through globals: `g_PadCurrent` (0x800ECF54) has 46 references in 24 functions and
  `g_PadPressed` (0x800E7E68) 54 in 26 (Ghidra's static references in MAIN), among them `ActorTomba_frameTick`
  itself.

## Second pad

`Engine_initSubsystems` (0x800520E0) registers two 34-byte pad buffers, `g_PadBuf1` 0x800BF4F8 and `g_PadBuf2`
0x800BF51A. `Pad_sample` (0x800524B4, port) reads only the first; its one caller is the frame's pad fence
(0x800788AC). Nothing reads `g_PadBuf2`. psxport delivers port 2 into it (`runtime/psx/input/pad_input.cpp`).

## Hits and falls

`Tomba_damage` (0x80022C0C) is Tomba's only vitality write; enemies' contact walks test against G. Movers and
colliders meet in the pair pass (`object-collision-pairs.md`); his byte 0 of 9 has bit 3 set, so the pass never moves
him. A fall is the floor attribute under the actor
(`hazard-falls.md`); ground follows the collision sectors (`collision-sectors.md`), which any grounded actor uses
through `Collision_snapObjectToTerrain` (0x8004766C).

## Open

- The scene state that reaches `FUN_80118C54`/`FUN_801191B0` and spawns his A02 node.
- Which resident sequences are his run and hurt.
