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

Other areas' scene nodes for him: A05 template 0x8013B634 (handler `FUN_80113D24`, whose state 0 calls the init
`FUN_80113348`) and A06 0x80141F80 (`FUN_80127C28`); A00, A04 and A08 have none.

## His A05 room

A05's room lists are spawned by its room owner `FUN_80112020` (MAIN's handler table 0x8009D314, entry 8) through
`FUN_80111B48`: list 0 on arrival, then on a room swap (`FUN_80026AD0`, the controller's +3 = `0x800BF817` + 1) the
list `0x8013BEF4[+3]`. A list is 16-byte records: type, class, flag, sub (+3), x, y, z, kind (+0xA), condition (+0xB),
handler; kind selects a gate on event state. Room 7's list (0x8013BEB4) holds his record: kind 0x13, handler
`FUN_80113D24`, taken while `0x800BF91C` is 0xFF and `0x800BF91D` is not (event progress bytes; script flag indices
-152 and -151). The room is entered through the door node whose key (+3) is 7, the 0x800739AC record at
(15095, -11254, 15055) in A05's placement table; a script enters it by writing the key to `0x800BF817` and 5 to
`0x800BF818`, and leaves by 6 while the phase is 2 (`FUN_80073328`).

## Every scene of his is in a room

The other areas' room owners spawn their lists the same way (16-byte records, kind gates on event bytes):

- A06 (`FUN_80115624`, table 0x80142810): room 8's list 0x80142770 holds his record (kind 8, handler `FUN_80127C28`),
  taken while 0x800BF91D is 0xFF and 0x800BF91E is not: the event after A05's.
- A01 (`FUN_80110D88`, table 0x80134FA4): room 2's list 0x80134EC4 holds two scene actors `FUN_801233A8` (kind 10).
  Sub-kind 1 is taken while scene flag 70 (0x800BF9FA) is 20; once Tomba's z (0x1F800164) passes 0x3D53 and
  `FUN_8005308C` lets an event start (Tomba's state G+4 is 1), it runs the scripts 0x801372AC and 0x8013735C, whose op
  0x3E (`0x8012364C`) spawns him. A01 entry 4 ("Trolley Entrance") is room 2's entry; Tomba arrives there held until
  the trolley's arrival scene, which needs scene flag 71 = 3 as the ride leaves it (scene-transitions.md, Room
  swaps). With flag 70 = 20 at the arrival the scene that follows is the hammer scene: script 0x801372AC is that
  scene, and its op 0x3E spawns `FUN_8011A27C` near its end, after the "Mole will be so happy" line (op 0x3E then
  clears 0x800BF9EB and waits for it to reach 2).
- His A01 model. `FUN_8011A27C` state 0 builds his 15 records from slot 0xF (`0x800ECF94`, template 0x801356AC).
  Slot 0xF holds his model only after A01's room-entry hook: `FUN_8006C77C` calls the per-area table 0x800A4AF8
  (A01: `FUN_8010AD08`) when machine 3 starts at sub-state 0, and for room key 2 it spawns the load task
  `FUN_8010BAA4`, which reads word 0x16 (entry 11, Charles) into slot 0xF; keys 0 and 5 read words 0x1A and 0x18. An
  in-room arrival (`FUN_80109F7C`, key 2) enters machine 3 at sub-state 1, so the hook does not run and slot 0xF keeps
  the area's own model (`0041FB01...`). Measured: after a swap into key 2 slot 0xF starts `00001200` (18 blocks);
  after the trolley arrival it does not, and his records then point at garbage.
- A02's swap actors (below) are in room 7's list 0x80128B78 (table 0x80128C48).

## His A02 scene

The A02 actor `0x80119880` (room 7 records 0x80128BA8 and 0x80128BB8, sub-kinds 2 and 3) starts on Tomba's talk
(`FUN_8011A10C`) or on scene flag 74 being 1; it walks (`FUN_80118B50`) and in its substate 3 calls `FUN_80118C54`, which, while bit 7 of scene flag 74 (`0x800BF9FE`) is clear, swaps the
scene's actor for a Charles node through `FUN_80119E68`(…, 0) and `FUN_8011C94C`. A01 spawns him only from script op
0x3E calling `0x8012364C` (script near 0x80137330).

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

## Walls without sectors

Areas 2, 3, 7 and 20 run Tomba with their overlay's own tick (`0x8010F63C`, `0x80109024`, `0x80112220`,
`0x8010F654`, chosen by the area in MAIN's frame tick). Its walk modes push his position out of the overlay's wall
faces after each step: A02 `FUN_801258A4`, A07 `FUN_8012EE08` and A0K `FUN_8011778C` (position, probe), the probe
(0, G+0x62, 0) at 0x1F8000C0; a 64-column grid of 512-unit cells lists 0x30-byte faces, those with bit 0x8000 of +4
walls, and the table set follows the room (0x800BF816/817). A03's tick drives the trolley Tomba rides and has none.

## Tomba's grab, junction turns and swim, for a second actor

- **Grab.** `ActorTomba_type7Interact` (`0x800235A0`, a0 actor, a1 enemy) = the body contact classify
  `FUN_8001F40C` (actor, enemy, 1) then `FUN_8001FF7C` (actor, enemy, side, 1 or 4 when actor+0x164 is 0xC), both
  `a0`-relative. Only the resident-walk areas call it: A00's collider walk `FUN_801130C4` for kind 7, A04's
  `FUN_8010F1CC` for kind 0x27. With +0x144 = 1, enemy +0 free of 0x18, side < 2 and actor+0x61 bit 0 clear,
  `FUN_8001FF7C` calls `Tomba_biteStart` (enemy, 1, 3, 0x1E); the damage branch runs only with actor+0x16E nonzero.
- **`Tomba_biteStart`** (`0x8001FDB4`, a0 enemy, a1 hold, a2 mode, a3 pose; frame 0x30) addresses G
  (`lui 0x800E; addiu 0x7E80`). Grab: G+0x78 = hold & 0xF, +0x144 = 2, +4 = 1, +0x58 = 0, +5 = mode, +6 = 0,
  `FUN_80054D14`(G, pose, 0 if +0x46 is 0xE5 else 4), `FUN_80053D0C`(G); enemy +0 = 2, +4 = 2, +5 = 1, +6 = 0;
  G+0x10 = enemy; `FUN_800312D4`(7, G+0x2C, -0x14). Bounce (G+0x46 = 0xE5, hold >= 0, mode != 0x10): enemy +0 = 2,
  +4 = 2, +5 = 2, +6 = 0, +0x2B = (`0x1F80009C` + 0x800) >> 4; G+5 = 2, +6 = 1, +7 = 0, +0x145 = 1, +0x144 = 0,
  +0x29 = 0; `FUN_80053D0C`; sound 0x1D; +0x58 = 0; `FUN_80054D14`(G, 0x13, 2); `FUN_800538E0`(G, G+0x2C, 0) unless
  +0x181 (then cleared); `FUN_80031470`(1, {x, y + G+0x62, z}, 0, G+0x56); sound (0xD, -6, 0); returns 1.
  Modes 3 and 0x10 (hold, carry, `FUN_800537B8` throw) are `a0`-relative.
- **Modes 10 and 11** are the junction turns (`collision-sectors.md`), not climbs. The climbs on vines, poles and
  ropes take their climbable (G+0x158) in each overlay's collider walk, e.g. A00 `FUN_8011334C`, `FUN_8010C290`.
- **Swim.** Mode 0x1D is each swim area's overlay routine (A00 `FUN_8010A7F8`, A06 `FUN_80112838`, A08 `FUN_801100F4`,
  A0E `FUN_8010AB24`); it reads only its actor, the pad words and scratch temporaries, and bobs at the surface
  `0x1F80019E` (`FUN_8010A33C` in A00). The swim starts: A00 `0x801140D0`, A06 `0x80110DD0` (with 0x800BFE56 bit
  0x40), A08 `0x8010F110`, A0E `0x8010A3DC`.

## Open

- Which resident sequences are his run and hurt.
- How an enemy's contact sends Tomba into his hit knockback (G+4 = 2, G+5 = 1, `FUN_80066878`): no shared caller was
  found that an enemy would run against another actor.
