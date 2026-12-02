# Object collision pairs

Read in A00 on 2026-12-02 (Town of the Fishermen, the seesaw catapults).

## The pass

`FUN_80113C5C` runs once per logic frame after the objects' updates and ends with `FUN_80112C0C`, which pairs every
mover in render queue A (`0x1F80013C`, count `0x1F800144`) with every collider in render queue B (`0x1F800148`, count
`0x1F800150`). Both queues are the ones the object cull `FUN_8007712C` fills, so an object takes part only while the
cull keeps it. A mover is skipped when its byte 0 is 2 or has bit 3 set; a collider needs bit 0 of byte 0, and its
kind byte `+2` picks the test:

| kind | test |
|---|---|
| 0 | `FUN_801114F4` |
| 1 | `0x80023870`, part 0 |
| 3 | `FUN_80111620`, a cylinder against part 0: radii `+0x80`/`+0x82`, heights `+0x84`/`+0x86`; puts the mover beside or on top of it |
| 5 | `0x80023D48` against parts 0 and 1 |
| 6 | `FUN_80134DE8`, a ramp |
| 0x10 | `0x80023D48`/`0x80023870` along the parts, a bridge |

## The ramp (kind 6)

`FUN_80134DE8` reads only the mover's z (`+0x36`). Its parts are segments ordered by world z (`+0x34`); for a mover with
z in `[0x1130, 0x1643]` it finds the segment, takes the segment's height (`+0x30`) plus its slope (`+0x22`) times the
z offset, and if the mover's feet are below that it sets the mover on the surface (`+0x29` = 1, `+0x4A` from the slope).
It never compares x, so it relies on the cull keeping it out of queue B while it is far away: A00's kind-6 ramp at
(14405, -1940, 4470) would lift any queued mover in its z band anywhere along the town.

## The catapult egg

`FUN_80125E0C` is the egg on each seesaw catapult (`FUN_8012EB54`, the beam assembly it belongs to at `+0x10`). The
init `FUN_801253E8` sets it 0x3C above the beam's part 1; in outer state 1 substate 0 (`FUN_80125FE0`) it only tilts
with half the part's pitch, so nothing returns it to the beam if it is moved. `FUN_80125C4C` knocks it loose when
`+0x2B` (contact) is set: one part fewer, launch velocity `+0x4A` = -0x1800, substate 1; `FUN_80126138` integrates
it, and substate 2 (`FUN_80125800`) flies it to the target part `+0x5F` + 2, shrinking it, then frees it.
