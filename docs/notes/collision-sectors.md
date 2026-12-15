# Collision sectors: Tomba's paths

Tomba and every grounded actor move on sectors: straight runs in X/Z, each with a 64-unit grid of cells that bends
the path and holds the floor lines. Movement is one-dimensional along the run; the X/Z the probe starts from is
projected back onto it every tick. Read from MAIN (addresses below) and checked against A00's table live
(2026-12-02, town state, table at 0x8019F3FC, 50 sectors).

## Table and record

`*0x1F8001C8` is the area's sector table: u16 0 is the sector count, u16 s (1-based) the offset of sector s's record
in halfwords from the table. A record (offsets in bytes):

| off | field |
|---|---|
| +0x0 | x0 (s16) |
| +0x2 | x1 |
| +0x4 | z0 |
| +0x6 | z1: the run is (x0, z0)-(x1, z1), inclusive ends on cell edges (sector 1: 3200..14399) |
| +0x8 | slope, 1.14: minor-axis delta per major-axis unit (dz/dx when the run is X-major, dx/dz when Z-major; ±16384 a 45° run, 0 axis-aligned) |
| +0xA | neighbours: low byte the sector joined at (x0, z0), high byte at (x1, z1); 0 none |
| +0xC | cells, halfword offset from the record |
| +0xE | links, halfword offset |
| +0x10 | lines, halfword offset |
| +0x12 | tangents, halfword offset |
| +0x14 | columns: 4 bytes each, one per 64-unit X column from min(x0, x1): `{first z cell, first cell index}`; first z cell 0xFFFF is an empty column |

The column's cells run from its first cell index up to the next column's; cell row = (z - min(z0, z1)) >> 6 minus
the first z cell. The last two columns are not bounded by the next column.

- **Cell** (8 bytes at cells + 8 i): `{tag, a, b, c}`.
  - tag bit 15 clear: a leaf. a = first line, b = line count, c = path bytes (lo, hi). Bits 0-1 mirror the cell's
    along / across coordinates, bit 2 swaps them (the path crosses the cell in Z), bit 3 picks the profile below.
  - tag 0x8000 only: defer to a neighbour cell. Bit 2 set: bits 0-1 pick it (0 -X, 1 +X, 2 -Z, 3 +Z); bit 2 clear:
    across the run (bit 1 ±X on a Z-major run, bit 0 ±Z on an X-major one).
  - tag 0xC000: a junction or stack. a = first link entry, b = link count, c = two link indices (lo, hi) that are
    branches. Entry 0 is the cell's own leaf. With tag bit 0, the entry is picked by Tomba's y: entry i (1..b-1, not
    lo or hi) when `(u16)(entry.b - (y - 32)) < entry.c`, i.e. y in (b + 32 - c, b + 32]. The tag is kept in
    `0x1F8001A8` (Tomba copies it to `G+0x16C`).
- **Link** (8 bytes at links + 8 i): a leaf, or `0x4000 | sector`: a redirect to that sector (y window in b, c when
  picked by height; A00 sector 41 sends Tomba above y -2464 to sector 40).
- **Line** (8 bytes at lines + 8 i): `{attribute, y, dy, tangent}`. Attribute bit 0 marks a floor; only floors are
  read by the ground code. Lines without bit 0 are walls (below). `& 0xF00` is the
  type, bit 0x8000 hazard, bits 12..14 the water kind (`hazard-falls.md`). y is the floor at the cell's entry edge, dy
  its rise across the cell (World Y points down). Lines in a cell are ordered bottom first.
- **Tangent** (3 signed bytes at tangents + 3 i): the floor's direction (along X, Y, along Z) at length 64; flat ground
  along +X is (64, 0, 0), a dy of -20 is (60, -20, 0).

Path and height inside a cell (along `t` and across `u` are the 0..63 position in the cell after the tag's mirror and
swap; `lo`/`hi` from the cell's c):

- bit 3 set: across = lo + (hi - lo) * t / 64; floor y = line.y + line.dy * t / 64.
- bit 3 clear: across = hi * (t - lo) / (63 - lo); floor y = line.y + line.dy * (t - lo) / (63 - lo). With c = 0 (most
  cells) the path is the cell's lower edge and the floor linear across it.

## Functions

- `Collision_areaInit` `0x80048D3C`: on each area's view setup (`0x800783DC`; skipped for area modes 2, 3, 7, 0x14,
  0x15), `0x1F8001C8` = `g_AreaSectorTable` `0x800ECF74` (the table the area load left) and sector 1 loaded as
  `Collision_sectorLoad` does. It and `Collision_sectorLoad` order the run's ends with unsigned compares, so a
  coordinate below 0 breaks `1AA`-`1B0`: every run lies at x, z >= 0.
- `Collision_gridSetup` `0x80049968`(s): table pointers for s: `0x1F8001CC` columns, `1D0` cells, `1D4` links,
  `1D8` lines, `1DC` tangents.
- `Collision_sectorLoad` `0x80048ECC`(s): `0x1F8001FE` = s, `1B2`/`1B6` x0/x1, `1B4`/`1B8` z0/z1, `1BA` slope,
  `1FC`/`1FD` neighbours, `1AA`/`1AC` min x/z, `1AE`/`1B0` |dx|/|dz|.
- `Collision_sectorFind` `0x800490E4`(node): the first sector whose box (128 margin) holds (`1BC`, `1C0`) into
  `node+0x2A`; none: sector 1, the probe moved to its (x0, z0).
- `Collision_sectorProject` `0x80047778`(node): loads `node+0x2A` (or finds one when it is 0 or past the count),
  clamps the major coordinate to the run and derives the other from the slope:
  `z = z0 + ((x - x0) * slope >> 14)` on an X-major run, `x = x0 + ((z - z0) * slope >> 14)` on a Z-major one.
  Past an end it calls `Collision_sectorRunEnd`.
- `Collision_sectorRunEnd` `0x80048FC4`(node, keep): the nearer end's neighbour becomes `node+0x2A` (unless keep) and
  is loaded; with no neighbour the probe is put on that end and it returns -1. This is the hold at A00 sector 1's
  x 3200: its neighbours are 0/0.
- `Collision_gridQuery` `0x80047CBC`: the cell under (`1BC`, `1C0`), following deferrals, junction entries and the
  y pick; `1E0` the leaf (or redirect), `1E4` the first cell read.
- `Collision_snapObjectToTerrain` `0x8004766C`(node): project, query, follow redirects (`node+0x2A` = tag low byte,
  project again), then `Collision_cellPathOffset` `0x80048134` and `Collision_cellTangentPick` `0x80048034` (the
  tangent of the top floor not more than 128 above y) and write the bent X/Z back to `node+0x2E/0x36`.
  `Collision_gridResolve` `0x800498C8` is the same with `Collision_gridStep` `0x8004798C` (no `node+0x2A` change at
  a run end, only `0x1F8001FE`).
- `Tomba_floorProbe` `0x800455C0`(node, d, dy, heading) via `Tomba_floorProbeAt` `0x80049250`: the probe is the
  node moved d along its facing `node+0x56` and dy in Y, resolved as above, then `Collision_floorAtPoint`
  `0x80045724` (`Collision_cellPathPoint` `0x80048360` and `Collision_floorLineTest` `0x80045810` per floor line):
  the first floor at or above the feet and less than 128 above them stands him (`0x1F8001C4` = the y step,
  `1A4` = floor y, `1A6` = attribute, `1E8` = tangent); a first line more than 128 above still holds him (he cannot
  be below the bottom line); a later one ends the search with no floor. Type 0x100 (unless `0x800BF873`), 0x600 and
  0x700 return 2 (touched, not stood on); others snap y and return 1.
- `Tomba_groundCheck` `0x8005444C`: probes at 0 and ±`G+0x80` (half while grown), `G+0x29` the result, `G+0x6A`
  the attribute (cleared when only an edge probe found hazard water), `G+0x16C` the junction tag;
  `Tomba_floorTangent` `0x80049674` turns the tangent into `0x1F8001A0` (yaw) and `1A2` (pitch, to `G+0x142`) and
  `G+0x48/0x4A/0x4C`. Pitch is `Trig_ratan2(rise, sqrt(x² + z²))` of the tangent bytes, 4096 to the turn.
- `Tomba_surfaceMode` `0x800532A0`(G): picks Tomba's surface mode `G+0x16A` from the floor attribute `G+0x6A`, type
  `& 0xF00` and surface bits 12..15. Type 0, surface 3 (0x3001) is a slide: mode 14 - (pitch >> 7) once `|G+0x44|`
  (speed) reaches 0x1500 or `|G+0x142|` (pitch) reaches 0xF0, about 21 degrees. Type 0, surface 2 is slippery (mode
  4 - (pitch >> 7) while `G+0x147` is set, else speed halves). Surface 3 on types 1-3 and 5 is snow, only while
  `0x800BF870 == 4` (mode 6); type 5 surface 4 is mode 8 for a suit with `G+0x17E & 0x30`. The mode indexes
  `0x800A4478` by `(mode & 0xE) >> 1` for Tomba's state `G+5`. A00 has no floor of type 0 surface 2 or 3.
- `Collision_floorAt` `0x800489E4`(node, y): project, query, then `Collision_floorBelow` `0x80048B30`: the highest
  floor not more than 128 above y.
- `Collision_runHeading` `0x80049760`: `0x1F8001A0` = -atan2(z1 - z0, x1 - x0) & 0xFFF.
- `Tomba_snapToRun` `0x80055D5C`: each tick (unless `G+0x16B`) `Collision_snapObjectToTerrain`, then
  `Collision_runHeading` into `G+0x140` and `0x1F800207` = `G+0x2A`.

## Walls

A wall is a line with bit 0 clear. `Collision_wallAhead` `0x800468AC`(node, d, dy, heading) and `Collision_wallSlide`
`0x80045CAC` (the same probe, then the node is put against the wall) resolve the cell d ahead of the node at its
y + dy, then `Collision_cellWalls` `0x8004602C`(mask) tests each line of the cell with `attribute & mask` through
`Collision_wallLineTest` `0x800462E4`. The mask is the walk's direction against the run: 4 toward the run's high end
(x1, z1), 8 toward its low end.

- **Height.** With bit 0x80 clear the wall stands from y to y + dy (either order): a probe below it misses, a probe
  above it passes. A jump that carries the probe over the top clears the wall.
- **Edge.** Bit 0x40 puts the wall on the cell's high edge (along 63), bit 0x20 on its low edge; with both set the
  probe is put past the cell. A walk is stopped by a wall on the edge it enters the cell through: 0x48 stops a walk
  toward the low end, 0x24 one toward the high end.
- **Fence.** A00 sector 1's first cell (x 3200..3263) holds `0x48` at y -704, dy -300: the beach fence, drawn at
  x 3175..3200, stops Tomba walking toward x 3200 at x 3322, 300 units high, so a jump clears it.
- **Swimming.** Mode 0x1D walks with the same probes, so a wall stops a swimmer too.

## Moving between sectors

- Run ends: neighbour bytes (`Collision_sectorRunEnd`). In A00 almost every run is chained this way (sector 21:
  low 22, high 20).
- Redirect cells: a link `0x4000 | s` reached through a junction's y pick switches `node+0x2A` to s mid-run.
- Junction cells (tag 0xC000, bits 1..3 say which branches exist): `Tomba_junctionTurn` `0x800559F4` with
  `G+0x16C & 0xC000`: input `G+0x148 & 0xA0000` with tag bit 1 → `Collision_junctionBranch(G, 1)`, mode 0xA; else
  `Collision_junctionBranch(G, 0)` and tag bit 3 → mode 0xB with no input; else input `& 0x60000` with tag bit 2 →
  mode 0xA. `Collision_junctionBranch` `0x80047B5C`(node, side)
  takes link entry a + lo (side 0) or a + hi (side 1), reads the target sector from its first byte and sets the
  turn heading `0x1F8001A0/1A2` from that sector's run (+0x800 when tag bit 4 is clear, +0x800 more for side 1);
  modes 0xA/0xB walk Tomba onto it. A00 sector 1's junctions: cells 22-23 (x 4608..4735) to sector 2, cells
  123-124 to sector 4, cell 174 (x 14336) to sector 16.
- Pad left and right move toward a run's (x0, z0) and (x1, z1) ends, kept across a run end: A00's chains join one
  run's low end to the next one's high end (sector 5 low 6, sector 6 high 5), so holding one direction carries on.
- Nothing else leaves a run: there are no free X/Z walls; the run's extent and the cell grid are the edges.

## Camera

No per-sector camera data. The field camera (`CutsceneCamera_mainFollow` `0x8006E0F0`; `CutsceneCamera_fieldSetup`
`0x8006EA7C` sets it up per area and runs it once) derives everything from Tomba's run heading `G+0x140` (`0x800E7FC0`):

- target X/Z (`0x1F8000DC/E4`) eases toward Tomba's X/Z plus a lead `cam+0x58` along the heading
  (`CutsceneCamera_distSolve` `0x8006D2AC`, the lead swinging toward `G+0x147`'s side);
- eye X/Z (`0x1F8000D0/D8`) moves half way each tick to Tomba's X/Z (`0x1F800160/164`, copied each tick) plus
  `-*(s16 *)0x1F8000EE` (1750, `CutsceneCamera_resetFollowAccum`) at angle `G+0x140 + cam+0x52 (0x400) ± cam+0x56
  (0x100)`, the sign by whether Tomba faces along the run (`G+0x56 == G+0x140`) (`CutsceneCamera_rotBuild`
  `0x8006E464`); junction turns and other modes use `0x1F800196` instead;
  the areas' camera events set that distance as absolute values (A00's render-mode handler near `0x8010D1FC`: -0x514,
  -0x3E8, -0x7CE, -0x6A4; A01, A05 and A0B likewise), the overlay camera modes of A02, A07 and A0K read it, and scene
  actors copy it into their scripted camera (`cam+0x6C`, A05 `0x80125404`);
- eye and target Y from Tomba's y with fixed offsets (`CutsceneCamera_pitch` `0x8006D654`, `CutsceneCamera_heading`
  `0x8006DCF4`); camera mode `G+0x164`, scene override `G+0x61`.

A new run therefore brings its camera with it: the view turns to face the run side-on.

## Swimming

Water is a floor line: type 0x100 or 0x200 with the hazard bit (A00: 0xC101 in sector 17 at y -640 and sectors 22-24 at y -128,
0xD101 in sector 34 at y -128). `TombaTick_hazardFloor` (A00 `0x8010E408`) with the swim suit `G+0x17E & 0x100` (and not `G+0x181`)
starts mode 0x1D (`G+4 = 1, G+5 = 0x1D, G+6 = 0`); without it the hazard state (`hazard-falls.md`). Sectors 0x1D and
0x1F have no water lines: there the tick itself makes y -2020 (0xF81C) a surface once Tomba sinks past it.

Mode 0x1D in A00 is `TombaSwim_step` `0x8010A7F8` (via `Tomba_modeDispatch`): the stroke, `Tomba_snapToRun` every
tick (the swimmer stays on the sector runs, passes run ends and redirects as on foot), and `Collision_floorAt(G, y)`
for `G+0x6A`/`G+0x16C`. `TombaSwim_bob` `0x8010A33C` keeps y around the surface `0x1F80019E` (set by
`Tomba_groundCheck` from the floor y, or by the hazard tick) minus 20 (10 grown), with the splash effects.

## Open

- How mode 0x1D leaves the water (the exit test on `G+0x6A`).
- A00 sector 1 also carries non-hazard water lines (0x1101/0x1201, cells 57-72); their use is not traced.
