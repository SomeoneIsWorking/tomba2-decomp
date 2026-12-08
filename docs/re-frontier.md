# Tomba! 2 RE frontier

The ordered execution-evidence chain toward faithful Tomba! 2 behaviour, run with re-harness `re_frontier.py` from
this repository's root. Evidence and `where` fields name psx-tomba paths (`game/...`, `docs/issues/...`), where the
port owner or the issue holds the proof.

## Execution spine

### T2-00 — Preserve authenticated title and overlay identity
- status: re-partial
- deps:
- evidence: Existing binary/run evidence identifies `SCUS_944.54` and the recorded resident/overlay behaviors. C044 records an independently checked MAIN.EXE digest; address-collision evidence identifies `0x801113B4` in A03 and A0B with different entry shapes. The launcher provisioner now owns a size/SHA-256 manifest.
- where: title provisioning metadata; binary-backed findings; user-supplied disc outside Git
- gap: Enforce exact-content identity in product loading; historical binary evidence and runtime generation tokens are not an authenticated input manifest.

### T2-01 — Execute authenticated images through psxport Lightrec
- status: re-partial
- deps: T2-00, T2-06
- evidence: The shipping Lightrec product completes a real-image native startup frame with nonzero translated execution and zero fallback; exact counters and the reached second-frame failure are recorded in project-state S001 and issue 0007. Linked products pass the execution-boundary discriminator.
- where: shared `external/psxport/` executor; title composition in `cmake/port.cmake`
- gap: Complete authenticated overlay activation and representative gameplay, with measured invalidation and bounded fallback accounting; startup is not conformance. Diagnostic interpreter mode is not a product selector.

### T2-02 — Prove a resident native override and original call
- status: in-progress
- deps: T2-01
- evidence: Production catalog tests exercise resident generation binding, scoped original calls, and a different-image collision negative through Lightrec. An isolated authenticated MAIN.EXE probe now exercises the shipping `Str::length` native owner, its scoped original guest body, and wrong-address/disabled negatives with 9 translated blocks and zero fallback.
- where: title-native owner in `game/`; shared image-aware override/original-call dispatcher in `external/psxport/`
- gap: Reach this native owner on a real game route and compare the resident original call there; the isolated real-byte fixture does not prove retail reach.

### T2-03 — Prove colliding-overlay override and original calls
- status: in-progress
- deps: T2-02
- evidence: Binary evidence establishes that numeric address `0x801113B4` belongs to different entry shapes in A03 and A0B; address-only dispatch is therefore invalid. The title activates loaded A00–A0L MODE images through both area-loader paths. A local diagnostic with manifest-authenticated A03/A0B bytes proves two bounded Lightrec original returns, image-scoped fixture selection, retirement, and a wrong-image guest negative (14 translated blocks, zero fallback).
- where: overlay-authentication owner and shared runtime dispatcher; title-owned override selected by complete image identity
- gap: No production A03/A0B native owner is declared and no real game route has reached this collision under both overlays. Runtime overlay-content authentication, reached owner/original-call comparison, and representative gameplay remain open; the diagnostic fixture does not establish title conformance.

### T2-04 — Re-establish the current boot-to-free-roam frontier
- status: todo
- deps: T2-03
- evidence: Recorded pre-migration runs reach GAME at frame 25 and free-roam at frame 216, complete 620/620 presentation fences, and preserve the fatal guest-VSync boundary at `0x80085900`.
- where: native title runtime and frame driver; shared Lightrec executor and PSX services
- gap: Reach the same frontier with all native owners active, nonzero Lightrec execution, relevant overlay invalidation, and no generated guest code or interpreter in the gameplay link/selector surfaces.

### T2-05 — Prove representative interactive gameplay
- status: todo
- deps: T2-04
- evidence: Existing boot and bounded free-roam captures are checkpoints, not representative gameplay conformance.
- where: shipping product plus independent emulator/hardware or separately built test oracle; deterministic gameplay scenario
- gap: Cover real player input, guest PC/registers and memory, interrupts/timing, relevant CD/GPU/SPU behavior, native override reachability, and declared frame-time/correctness budgets with positive and negative controls.

### T2-06 — Remove the Tomba! 2 static path
- status: re-verified
- deps: T2-00
- evidence: The generated tree, generator entry point, emission-only seeds, static registry and build inputs, and generated-symbol tests are absent. Provisioning retains authenticated executable and overlay bytes only.
- where: absent by design; enforced by title CMake and provisioning boundaries
- gap: None for removal. Fresh product build/launch evidence belongs to T2-01 through T2-05 and cannot fall back to the retired path.

## Area machine facts

- `0x80108F60[area]` selects the sm[0x4c] handler after a load: 2 field run, 4/5/6 the GAME-image handlers
  `0x80107230` / `0x8010766C` / `0x80107790` (areas 2, 3, 7, 20). Their first state runs `FUN_8007B18C` and the
  area init chain and needs 695,994 cycles (2 display fields); `Engine::submode1` resumes them.
- `0x800BF89C`: 2 during the scripted opening, 4 in ordinary play. In mode 2 sm[0x4e] = 9 and Start skips to area 0
  (`fieldRun` cases 9, 10, 7, 8, 6).
- `0x80100400`: the 8-slot object array (stride 0x4C); `FUN_800263E8` fills it from the per-area type list at
  `0x8009D414[area]`, `FUN_80026368` dispatches slot type through the handler table at `0x8009D314`. Types 2..35 point
  into whichever MODE image owns the area, so a slot seeded for another area's code dispatches into the wrong image.
- Tomba! 2 has no retail debug menu or warp in the 28 disc images or the MAIN.EXE strings (searched for debug,
  warp, select, stage, test, cheat; stage ids reach only START, DEMO, GAME, via `FUN_80052078`). The retail area travel is Magic Wings (item
  text "fly to anywhere Tomba has been"), a player feature. A community debug menu exists outside the disc: the Tomba
  Club "Debug Menu (Press L3 to toggle)" GameShark/DuckStation code list for SCUS-94454 by unicorngoulash, carried
  verbatim in `mstan/Tomba2Recomp` (`mods/sources/tomba2_debug_menu.cht`). It is MIPS written to `0x8000C000` with five
  call sites in the gameplay overlay re-pointed at it; its WARP TOOLS page launches an area/entry transition (issue 0034).
- Debug menu decode (issue 0034; the payload is evidence only and nothing of it is carried here). The menu keeps its
  state at `0x8000DAE0`; WARP TOOLS keeps area and entry in two state bytes and launches by writing the
  destination halfword `0x800BF83A` (area high byte, entry low byte, the packed word the door code writes) and then the
  pending-transition byte `0x800BF839`; it calls no transition routine. The game's own field machine
  consumes the pair: `fieldRun` case 6 derives the area/entry bytes `0x800BF870/871`
  from the halfword (`swap(b83a) & 0x3F1F`) and `FieldTransition` runs the teardown, fade, song stop
  (`FUN_80074E48`) and area load (`FUN_80044BD4`). The pending byte takes any non-zero value in area machines 2 and 3,
  1 in machine 4 (other values go to the game-over path), and only 3 in machines 5 and 6. Machine 4 and up are the
  GAME-image handlers of areas 2, 3, 7 and 20. `0x800BF89C` (load mode) must be 4 for ordinary play; the scripted
  opening leaves it 2.
- Event flags: the 256-byte table at `0x800BF9B4` (`scene_flags::kFlagTable`), one byte per flag, written directly by
  the menu with a stepped index and value. Inventory: `0x800BFAB4`, one count byte per item id (0..255), and
  GRANT ALL ITEMS writes 1 for the unique items and 9 for the consumables over nine id runs
  (`ItemGrant`) and raises the quest-pass counter `0x800BF8A1` to 0xFF. It does not touch the recently-acquired ring
  or the quest cross-reference, so it is a raw fill, not a chain of `FUN_8004D338` calls.
- The title commands (`game/core/debug/dev_*.cpp`, control channel and Debug tab): `warp <area> [entry]`,
  `items all`, `items <id> [amount]`, `flag get <i>`, `flag set <i> <v>`. Each arms between frames and
  `tomba::FrameDriver::stepFrame` writes it at the frame boundary. The warp has no second path: the old synchronous cold
  load is gone, because the game's own transition reaches every case it covered. Not decoded: FREE POSITION, SYSTEM
  TOOLS and WORLD INFO.
- Charles (`docs/notes/charles.md`): scripts are his only driver; his model is optional DAT entry 11 in every area
  (`g_ModelEntries`), his texture shares Tomba's resident page 0x17, his animations are the towns' shared set. The
  second pad buffer `g_PadBuf2` is registered and never read. Open: his retail node and the event that spawns it.
- The field subscreen (GAME page 6, `docs/notes/field-subscreen.md`): `GameStage_pageStep` opens it as its own field
  arm does, `Subscreen_step` runs the 0x30-byte `g_Subscreen` at `0x80100660`, and the Items tab's step, list and hint
  box are decompiled (`ItemsTab_step`, `ItemsTab_itemAt`, `FUN_80033FF4`). The port reaches it with `subscreen <item>`
  and shows a selected suit's lent effects in the hint box (`game/ui/items_tab.cpp`, `game/ui/subscreen_hint.cpp`).
  The list places items by `0x800BFBB4[id]`, which GRANT ALL leaves unset, so a granted item shows only after the
  game's own give-and-flag.
- Area transitions: `Engine::frame` owns sub-mode `sm[0x4A]` 5 (`FieldTransition::step`), and `submode1Case0Native`
  loads the area in `0x800BF870` rather than the stale `sm[0x6E]`. Warps to areas 4 and 5 abort in the area handler
  (issue 0035).
- Transition variants, the boss-clear card, the opening's fades and the memory-card check are decoded in
  `docs/notes/scene-transitions.md`. CRD's check page `0x8018DC2C` holds 11 frames on a count before it reads the port results.
- Memory-card saves (file names, directory scan, the load ops and a direct-load sequence) are decoded in
  `docs/notes/memory-card-saves.md`. Open: the writer of the play-time frame counter `0x800BF878`.

## Render producers

### T2-R1 — Key the largest unkeyed draw submitters
- status: re-partial
- deps: T2-03
- evidence: Decompiled with `decomp_pipeline.py` against SOP and A08 at the MODE slot load base 0x80108F9C, body present on every target. SOP FUN_8010C26C is FUN_80115598's tile grid with no V bias plus three CLUT palette cycles (scripts at 0x8010D2FC stride 12, countdowns at 0x8010D390, `{0xFF, n}` rewinds, LoadImage of a 16x1 row). SOP FUN_80109FE0 loads the scene camera from 0x1F8000F8 into GTE control 0-7 and draws each visible block (`list+0xC` blocks, `list+0x10` u16 indices, count at `list+6`) through the SOP GT3/GT4 list emitters 0x801099B4/0x80109C80; FUN_8010A0E0/0x8010A3AC rebuild that list each frame. FUN_8010C79C is the narration crawl: line strings from table 0x8010D320 through drawText and FUN_80078CA8. A08 FUN_80116904 draws 32 rain streaks from a fixed-seed LCG lattice (seed node+0x50, multiplier 0x801450D8) around the camera's 2048-unit cell, one LINE_G2 + DR_TPAGE per drop, trail per drop at 0x801485E8+4i. Ports pass recordcheck mismatched=0 at 4:3 30 fps and give byte-identical RAM, scratchpad and shots to the guest bodies at intro f300/f600/f990 and area-8 f540/f548. FUN_8007E1B8 emits one POLY_FT4 per 16-byte definition piece staged at scratch 0x1F800004, corner order by the attribute flags' low nibble (jump table 0x8001728C: 1 mirror X, 2 mirror Y, 3 both, a mirrored axis pulls its UVs in by one, 5 mirrors Y and pushes V out, 4 holds the staged positions). FUN_80027768 writes one POLY_GT4 per 36-byte record (corners as bytes << 8, RTPT then RTPS, AVSZ4 + s16 bias, DPCT/DPCS by scratch IR0 0x1F800090, list ends at word 1 <= 0). FUN_8002AB5C, the drop-shadow draw function, sets IR0 = (0x80 - node+0x4E) * 32 and far colour 0, scales 0x800A2014/16 by node+0x50, composes like FUN_800318A0 and writes mesh 0x8009FAE8. All three ports are byte-identical to the guest over 300 random cases each.
- where: `game/render/tile_grid_layer.cpp`, `sop_ground.cpp`, `rain_streaks.cpp`, `model_packet.cpp`, `packed_mesh.cpp`, `drop_shadow.cpp`, `game/ui/font.cpp`, `ui_sprite_quads.cpp`
- gap: SOP 0x8010BF54 and A08 0x80117628/0x80117E84 draw whole models through FUN_8011731C, which names no primitive elements yet.

### T2-R2 — Model list emitters with a canvas-wide screen cull
- status: re-partial
- deps: T2-R1
- evidence: Disassembled from the authenticated overlays at 0x80108F9C. A05 0x8013544C/0x8013590C, A07 0x8012CDF4/0x8012D2B4 and A08 0x80129BAC/0x8012A06C are one lit GT3/GT4 body (only local jump targets differ): RTPT/RTPS, FLAG reject, NCLIP, depth by colour-word bits 24-25 (0 AVSZ, 2 nearest, 1/3 farthest SZ, then >> 2), per-corner intensity 2 x |corner - light| (light s16 xyz at 0x1F800160, cap 0x4000) or a3 when nonzero, one DPCS per corner. A08 0x80140FBC/0x801411D8 are A00 0x801465EC/0x801467BC plus a UV scroll (flag bit 2, s16 at 0x80145A6E; the GT3 copy adds it to uv0 twice and never to uv2); the plain GT4 has no screen cull. A01 0x801316A8/0x80131BB0 is that lit body plus flag bit 6 (hide while 0x1F80009C is set; GT3 tests it after staging the depths, GT4 before) and bit 3 (bucket + 0x80, clamped to 0x7FF). Resident 0x8007FDB0/0x8008007C and SOP 0x801099B4/0x80109C80 are one unlit body differing by data: stage 0x1F800080/84 vs 0x1F800000/04, colour mask 0xFFF0F0F0 vs 0x00F0F0F0 (GT4 word +4 0xFFF0F0F0), depth mode flag & 3 vs the whole byte (1 farthest, 2 nearest, else AVSZ), farthest staged at sp+0 and nearest at sp+0xC (GT3) / sp+0x10 (GT4), and the resident GT4 runs RTPS on corner 3 before RTPT. A0B 0x80112A24/0x80112CF0 and A0C 0x80113788/0x80113A54 are SOP's body. A01 0x80130838 (frame 0x38): after the bucket, bit 3 sways each corner, SX += or -= rcos(phase + VX) >> 9 (+ when VZ is odd), SY += rsin(phase + VZ) >> 9, phase s16 at 0x80139004, then bucket + 0x80; else bit 4 adds the bytes at 0x801388EC/0x801388EE to the UVs. Its GT4 0x80130D9C never sways. A01 0x8012F8D8/0x8013000C: bit 3 sways (bucket + 0x96), else bit 6 hides, else DPCS per corner with IR0 = SZ / 4, plus the top 10 bits of the LCG at 0x1F800080 (x 0x41C64E6D + 0x3039) when bit 2 is set; GT4 bit 7 cues only corners whose bits 3..6 are set and skips the UV scroll. A01 0x80132690/0x801329C4 (the drawer 0x80132DC0's branch with neither 0x800B8873 nor 0x800B8816) is SOP's unlit body keeping every code byte, staging SZ at its 16-byte frame for every record and depth-cueing each corner by SZ / 4. The other overlays' copies, normalised over j/jal targets and branch offsets: A07 0x801311D0/0x801313A0 and A0L 0x80112DEC/0x80112FBC are A00's plain pair. A02 0x801246A4/0x8012496C and A07 0x8012C7E0/0x8012CAA8 are A00's ground pair picking the farthest SZ for flag mode 2 too; A0L 0x8010AA4C/0x8010AD40 does as well and adds 0x64 to GT3 mode 1 and GT4 mode 2. A0A-A0F and A0H-A0J share one unlit body (0x801103F4/0x80110698 in A0A): frame 0x10, flag byte 0 AVSZ, 1 farthest, anything else nearest, SZ staged at sp+0 only for those two; its GT4 jumps past the link after sorting a farthest/nearest record, so only averaged quads draw. A0G 0x8010BC40/0x8010BF28, A0I 0x8010B3DC/0x8010B6C4, A0H 0x8010AF58/0x8010B240 and A0J 0x8010A3AC/0x8010A69C are SOP's body with a near clamp before compression: depth += lift (A0J 0x50), and (u32)(depth - 0x28 + reach) < reach sets 0x28 (reach 0x1B7, A0H 0x27F); SZ and OTZ are never negative, so only A0G-A0I's [0, 0x28) band is reachable. A06 0x8013BA44/0x8013BD40 is SOP's body with the lit depth code and flag bit 2 hiding the record while 0x1F80009C is set; A06 0x8013C0D8/0x8013C5B4 is the lit body with that hide; A06 0x8013CF00/0x8013D1E4 (drawer 0x8013D568) is A01's third pair on the resident stage with flagged depth from the low 2 bits, the resident GT4 corner order and, for flag bit 3, (u16 0x8014A450 >> 4) added to each corner's U after the last UV. A0A 0x801142EC, A0B 0x801141B0, A0D 0x80116B9C and A0F 0x80116778 are A00's tile grid 0x80115598 without the V bias (A0B's starry backdrop). Natives are byte-identical to all 70 retail bodies on 14000 random lists, a quarter of the cases with a short focal length so the near clamp is reached.
- where: `game/render/model_packet.cpp`, `lit_model_emitter.cpp`, `unlit_model_emitter.cpp`, `sway_model_emitter.cpp`, `overlay_gt3gt4.cpp`, `overlay_ground_gt3gt4.cpp`, `tile_grid_layer.cpp`
- gap: not ported: A04 0x801175FC/0x801178A0 (the GT4 is SOP's projection with flag bit 3 hiding while the byte 0x1F800207 is 15-17, else bit 5 while the word 0x1F80009C is set, 0 average / 1 farthest / else nearest staged at 0x1F800080; the GT3 has no screen cull; the drawer 0x801185F0 calls the pair only while bit 4 of the area event mask 0x800BFE56 is set, else A04's fogged pair) and A05 0x8013484C/0x80134B74 (`notes/a05-scenery-emitters.md`). Never called: A04 0x8013D0F8/0x8013D568, A07 0x8012DBB4/0x8012DE60, A0G 0x8010C3A4/0x8010C664. A0K's pairs are in `notes/a0k-scenery-emitters.md`. SOP's effect 0x8010BF54 (a word of MAIN's table at 0x800A22BC beside 0x8010BEAC; called with ra 0x8003C2AC through the new game's narration) draws only through the packed-mesh writer 0x80027768, which has no screen cull.

### T2-R4 — The text fonts
- status: re-verified
- deps: T2-R1
- evidence: `docs/notes/text-fonts.md`. Decompiled `FUN_80078CA8`, `FUN_80078988`, `FUN_8007C940` with `decomp_pipeline.py`; `FUN_8007CC00` and `FUN_8007CDD4` are native in the port. The cell formulas name the 8x16 and 8x8 fonts (cell = ASCII - 0x20) and the 16x16 icons on page (960, 256), each read back from VRAM at the area 8 pause menu; the callers of each drawer are every caller Ghidra holds.
- where: psx-tomba `game/ui/text_fonts.h`, `font.cpp`, `dialog_glyphs.cpp`
- gap: none for the drawers; the token table (0x800A55E0) and its strings are decoded, and the unshadowed font at v 152 has no drawer (`text-fonts.md`).

### T2-R5 — Tomba's draw transform
- status: re-verified
- deps: T2-R3
- evidence: `docs/notes/tomba-draw-transform.md`. Ghidra C of `FUN_800597AC` (`decomp_pipeline.py`, body present) names every field it reads; store watches on G+0x88..0x8E and on record 2's +8..+0xE and +0x38..+0x3E over a village run and jump give the writers and which of them move. The pan `G+0x14E` (gated by `G+0x177` bit 0) is the idle sequence's
  (`FUN_8005A39C`, table `0x800A4610`), observed turning 0 to 0x400 in 0x80 steps while Tomba stands in the village; the
  same sequence writes the camera shake state `0x800E807E`, whose jitter reaches the next tick's view. The look-at
  `FUN_8006D02C` builds the view from the eye and target words alone, so a shaken view is the look-at of the anchor
  plus the tail's offset.
- where: psx-tomba `game/core/frame/draw_motion.cpp` (the `tomba` and `tomba pan` tracks, `ShakenView`)
- gap: the area overlays' own `+0x14E`/`+0x177` writers (A04, A05, A06, A0B, A0I) are not decompiled.

### T2-R3 — Render-record reuse
- status: re-verified
- deps: T2-R1
- evidence: FUN_8007AAE8 is the only allocator of render records: it pops a LIFO stack (count s16 0x800ED098, cursor 0x800E7E74 walking record pointers) and leaves a0 = 0x800E0000, a1 = the count, a2 = 0x800F0000 and, on success, v1 = the cursor. Records are pushed back by FUN_8007ADDC (despawn class 4, inlined in `Spawn::despawn`), 0x80058230 and inline copies in A00 (3), A04 (2), A05, A07 (2), A0B and OPN; the pool is initialised at 0x8007B140/0x8007B1E4. A despawn followed by a spawn therefore reuses the record just freed. Measured at the area 0 load: 18 records popped at f227, freed and popped by other owners at f228; no drawn record was seen reused inside a scene in about 3000 frames of areas 0, 1, 2 and 8.
- where: `game/world/render_record_pool.cpp`, `graphics_bind.cpp`
- gap: none for the allocator; no in-scene respawn of a drawn record has been captured.

## Menus

### T2-M1 — The pause menu and the Options pages
- status: decompiled
- deps: none
- evidence: `docs/notes/pause-and-options-menus.md`. Ghidra C of `PauseMenu_step` (GAME), `GuestUiDraws_pauseMainPage`, `OptionsMenu_step` and its five page draws, `OptionsMenu_commit` and `MenuText_centredColumn` (`decomp_pipeline.py`, 2026-12-08); the strings read from MAIN. Both menus' row counts are immediates (no row table), the pause menu's page is `entry + 3`, and its nine-piece frame is sized for three rows.
- where: psx-tomba `game/ui/game_menus.cpp` (plan 0078)
- gap: `OptionsMenu_step` has no Ghidra function object, so its C is checked against the reference sites only; the page draws of Sound and Screen adjust are not needed and not described row by row.
