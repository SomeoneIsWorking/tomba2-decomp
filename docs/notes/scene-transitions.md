# Scene transitions: the field's sub-scene machine and its variants

The field leaves an area through `fieldRun` case 6 (GAME `0x80106B98`): with the pending byte `0x800BF839` other
than 3 it sets sm[0x4A] = 5 and sm[0x4C] = the transition type, the byte `0x1F800236`. `FUN_80108A60` dispatches
sm[0x4C]: 0 and 9 return to the field at once, 1-4 `FUN_80107AFC` (the door corridor), 5 and 6 `FUN_80107D3C`,
7 `FUN_80107E20`, 8 `FUN_80107F3C`. Each ends by setting sm 2/1/1/0, and the area machine reloads the area in
`0x800BF870`.

## Who writes the type

Every store to `0x1F800236` in MAIN.EXE and the 28 overlays (`sb rt, 0x236(rs)` after `lui rs, 0x1F80`):
- 0: field and stage resets (MAIN `0x80026600`, `0x80050A48`, ...; GAME `0x801063AC`, `0x80106F88`, `0x80108770`);
- 1-4: doors and area exits in the overlays (A00 `0x8010EA6C`, A04 `0x8011E474` = 4, A04 `0x80120B38` = 3, ...);
- 5: Tomba's state `FUN_8005FB54` case 8, when its countdown at +0x40 ends;
- 6: `FUN_800527C8` substate 3, after it raised the pending byte in substate 1;
- 7: area objects that walk the camera to them first, then request the area in their byte +0xBF (A00
  `FUN_8013BAB0`: `0x800BF83A` = +0xBF << 4); also A01, A04, A06, A08 and A09;
- 8: the boss arenas' clear step (A0A-A0F). A0A `FUN_80116998` case 5 sets the pending byte 1, the destination
  per arena (area 10 → 6/7, 11 → 8/12, 12 → 1/5, 13 → 4/4, 14 → 0/11), area-variant bits in `0x800BFE56`
  (10: areas 1 and 2, 11: 4 and 5, 12: 6, 13: 7, 14: 8), the type 8 and `0x1F800240` (s16) = the arena's area.

## Area variants

`0x800BFE56` (u16, `g_GblAreaId + 0x5E6`) holds one bit per area; the arena clear steps above are its only
writers in the overlays. A field load (`FieldTransition_areaLoadBd4` → `Asset_loadTexgroup`, sm[0x6D] = 2) reads
area `a`'s descriptor `D_800EF478` from file `0x800BE0F0 + a + 4`, or `+ a + 0x1A` when bit `a` is set; the
descriptor's class map (`class << 24 | offset`, loop at `0x80045488`) fills `0x800ECF58[class]`. `Pool` start
tables (`0x800A4F50`/`0x800A4F68`) and A06's scripted actor branch on the same bit.

Area 6 entry 7 is area 10's clear destination. Its entry record raises event 9 (`0x800BF817`), whose actor
(A06 `func_801164CC`, subtype 9, list `0x801441D4`) draws class 12 item 0x63. Area 6's plain variant maps class 12
to a pack of 0x61 items; only the variant bit 6, set by area 12's clear, maps one that holds item 0x63. Arriving
at 6/7 with bit 6 clear draws the plain pack's offset table as a model (GT4 packets with code words 0x00/0xFF, VRAM
copies on the GPU): area 10's clear relies on area 12 being cleared first.

## The variants

- `FUN_80107D3C` (5, 6): 0 load (`FUN_80044BD4(0x800452C0, area, 0, 1)`), 1 `FUN_8003FB84` (`0x1F80008C` = 0xFF),
  2 done once the load flag `0x1F80019B` is set, else `FUN_8003EA88` (255 coloured strips, the wait picture).
- `FUN_80107E20` (7): 0 song stop `FUN_80074BF8(9)`, `FUN_8003E264` and the load, 1 `FUN_8003E264`, 2
  `FUN_8003E894` then done once loaded.
- `FUN_80107F3C` (8): 0 `FUN_80074BF8(9)`, `FUN_8003E264`, `FUN_80044BD4(0x80044F58, (s16 0x1F800240 + 0x1A) &
  0xFF, 0, 1)` (the arena's card picture, texture group area + 0x1A); 1 and 5 `FUN_8003E264`; 2 `FUN_8003E894` until
  loaded, then the song stop, `FUN_8001D71C(9)` and `FUN_8003FB94`; 3 `FUN_8003EBE0` until it returns true, then
  `FUN_8001CF2C`; 4 `FUN_80074BF8(8)`, `FUN_8003E264` and the destination load; 6 `FUN_8003E894` until loaded.

`FUN_80044BD4(entry, a, b, flag)` seeds sm[0x6E] = a and sm[0x6D] = b, clears the load flag and spawns `entry` on
task slot 1; flag 1 returns without waiting and without the RNG stamp. `FUN_80044F58` reads its set and mode from
sm[0x6E]/sm[0x6D], not from its argument registers; in mode 0 it ends by setting the load flag and closing its task.

- `FUN_80107AFC` (1-4, the door corridor): 0 `FUN_801079AC` builds the scene and the load is requested, 1 in from black
  (31 frames), 2 waits for the load flag, 3 out to white (31 frames), 4 done. So the walk lasts as long as the read.
  Types 1 and 2 spawn effect 0x19 (update `FUN_8002C920`, draw `FUN_8002CD18`), 3 and 4 spawn 0x23 (`FUN_80033278`,
  `FUN_8002D65C`), a climb whose camera `FUN_8006EF38` orbits. Effect 0x19 spawns a pair of torches (0x1A) every 32
  frames and lets its light (+0x5C, z) hang ahead while the load flag is clear; once it is set no torch follows and the
  light closes in by 0x42 a frame.

## The effects

- `FUN_8003E264`: five 64-wide sprites, 15-bit pages of the displayed buffer (`0x1F800135` picks it), redrawn
  over the frame: the last picture held.
- `FUN_8003E894`: the held picture drawn through `FUN_8003E448` as a swirl, its angle `0x800A3B18` += 0x249.
- `FUN_8003FB94`: `0x1F80008C`/`0x90`/`0x94`/`0x98` = 0 and `0x800A3B0C` = 2.
- `FUN_8003E030`: while `0x800A3B0C` is 2, the held picture wobbles by `0x1F800094`.
- `FUN_8003EBE0`, the boss-clear card: `0x1F800090` counts its frames (u32); `0x1F80008C` = count - 0x1E clamped
  to [0, 0xFF] cross-fades two 8-bit pictures (pages x 0x2C0 and 0x240, y 256, three 128-wide sprites each,
  additive). It returns true on the frame it reads a count above 0x1A3, and then clears `0x800A3B0C`. So the card
  shows for 420 frames, with no pad test.

## The opening

New Game runs SOP's narration, `FUN_80109450` (sm[0x50]): 0 load, 1 fade-in (31 frames, sm[0x6C] counts down), 2
the crawl until the pending byte is set or Start is pressed, 3 fade-out (31 frames), 4 reset to the next intro
step. The scripted opening in area 0 runs with load mode `0x800BF89C` = 2 at `fieldRun` case 9 (a dialog
cutscene); Start there sets case 10, a 31-frame fade from sm[0x6E] = 0x1F, then cases 7, 8 and 6 load area 0 in
ordinary play (load mode 4).
Start skips neither fade in the retail code: the narration's fade-in ignores the pad, and case 10 always runs
its 31 steps.

The narration's sound is one XA clip, channel 7 from LBA 66515 to 75523, played whole: `FUN_8001D2A8` (chan,
start, end, flags) restarts task slot 2 on `FUN_8001CFC8`, which pauses, sets the filter and location, issues ReadS
and unmutes the CD mix (`FUN_8001CF00(1)`) only once `GetlocL` reports a sector inside the clip. The clip's audio
ends at its sector 628 (about LBA 71540); the rest of it is digital silence. The crawl's pending byte `0x800BF839` is
set by the scene object `FUN_800527C8` in substate 1, after its own 30-tick wait, `BgSceneTransitionSm_readyForProgress`
(`FUN_80042728`: no dialog box and `0x800BF849` clear) and a 20-tick countdown: about 2 s of the silent tail
plays before the byte is set and 1 s more through the fade-out (observed); state 4 then stops the clip
(`FUN_8001CF2C`), and area 0 starts its music, channel 4 from LBA 84515, through `FUN_8001D2A8` with the loop flag.

## Not a transition: FUN_80127798's node[5] = 3

The area-0 object `FUN_80127798` (a node at `0x800F1F58` in area 0) leaves state 1 when `0x1F800207` is 29-31 or
event flag 1 (`0x800BF9B5`) is 1. Its node[5] = 3 phase is an in-area event: `FUN_80042354(1, 1)` plays a jingle
and sets `0x1F800137`, `FUN_80054D14(G, 0x71, 8)` sets Tomba's action 0x71, the camera flies to (0x49B3, 0xFA94,
0x204C), flag 1 goes to 3 then 4 and `0x1F800207` = 0x22. It writes neither the pending byte nor `0x1F800236`.

## The memory-card pages

The game-over screen (sm[0x4A] = 2, GAME `0x80106478`) runs the card machine `0x800BF84A` from its state 7 (load)
and 8 (save): case 0 loads CRD, then `FUN_8007BE18` runs CRD's browser on sm[0x50]. CRD `0x8018FBF0` calls
`0x8018A1E8` on a per-port record: phase (+0x40) 0 calls `_card_info` (A0:0xAB) on port (+0x3D) << 4, sets phase 1,
+0x43 = 0 and +0x41 = 0xFF; phase 1 tests the four card events at `0x800BF498` + 0x1C, 0x20, 0x24 and 0x28 through
`FUN_80080840` and returns 1-4 for the one that fired, else counts +0x43 and returns 2 (timeout) at 0xFF. The
browser shows "Checking MEMORY CARD..." until the check settles and keeps calling `_card_info` on both ports every
few frames while it is up.

The browser `0x8018FBCC` runs the port check `0x8018A1E8` and then the page of its state (+0x00). State 0 is the
check page `0x8018DC2C`, stepped by +0x01: step 0 zeroes +0x50; step 1 counts +0x50 up to 11 with nothing to wait
on; step 2 waits until both port results (+0x4A, +0x4B) are neither 0xFC (unchecked) nor 1, then enters state 1
(the slot browser `0x8018DD38`). Every step, pad bit 0x2000 sets the page answer sm[0x50] to 2 (3 when +0x3C bit 0
is set) and bit 0x1000 sets 3. So the page shows for 1 + 11 frames before it reads a result: with the instant card
of an emulator the 13 frames are that count.

## Room swaps

A room is a part of the area entered through a door: `0x800BF816` is set while Tomba is in one, `0x800BF817` is its
key and `0x800BF818` the swap phase. Two MAIN machines run it.

- The door waiter `FUN_80073328` (door handler `0x800739AC`, A01's `FUN_8012583C` reuses it), by its +6:
  - 0: Tomba's contact (door +0x29, G+0x29, not 0x800E7FFB), or phase 5 with key == its +3, begins: `FUN_800732C0`
    (`FUN_80073260` holds Tomba, phase 1, key = its +3).
  - 1: the door swings (`FUN_80072E60`) until 0x800BF816 is set.
  - 2: waits for phase 2 and the fade (0x800BF80F) to end.
  - 3: Tomba is in the room. His contact again, or phase 6, takes him out: `FUN_80073300` (phase 3).
  - 4: phase 4 and the fade ended: phase 0.
- The room owner `FUN_80026AD0` (+5), called by each area's owner (A05 `FUN_80112020`, which spawns the room's list
  `key + 1` through `FUN_80111B48` when it returns 1):
  - 0: phase 1: +3 = key + 1, fade out (`FUN_800269BC`).
  - 1: fade done: the field's machine to 3 (`sm[0x4c]`, the hold run), phase 2, then 6.
  - 6: returns 1 once (the list spawns), then 2: fade back in.
  - 3: phase 3: fade out; 4: the room's nodes retire (`FUN_80026A1C`), machine back to 2 (`sm[0x4e]` 4), phase 4.

MAIN writes phases 1 to 4 and 0 only: 5 (enter) and 6 (leave) come from scripts. Phase 2 with the door at case 3 is
the settled in-room state, not a swap waiting to finish.

**Arriving inside a room.** An entry can be in a room: A01 entry 4 ("Trolley Entrance") arrives with 0x800BF816 set,
key 2, phase 2. A01's Tomba init `FUN_80109F7C` then holds him for the arrival scene (`FUN_80042354(1, 1)` sets
0x1F800137 to 1; machine 3), and his idle `FUN_80058918` case 0 turns that hold into G+4 = 4. The trolley ride hands
him over: A03's tick `FUN_80109024`, at the ride's end, writes the transition request 3 to area 1 entry 4
(0x800BF839 = 3, 0x800BF83A = 0x104) and scene flag 71 (0x800BF9FB) = 3. A01's trolley `FUN_80114D50` plays the
arrival on flag 71 being 3 or 4 (`FUN_80114A28`), and its scene ends the hold. Flag 71 below 3 (no ride) leaves
Tomba held for good.
