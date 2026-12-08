# Evil Pig battles (A0A-A0F)

Read in A0A (area 10, the Evil Flame Pig) on 2026-12-06 from the decompiled overlay and MAIN.EXE. The six arenas are
areas 10-15, named by MAIN's map tables (`FUN_800787F8`/`FUN_80078798`): 10 Evil Flame Pig, 11 Evil Ice Pig, 12 Evil
Ghost Pig, 13 Evil Earth Pig, 14 Evil Water Pig, 15 Last Evil Pig. Story order is the same (a fan FAQ's event list and
the town each capture cures: the Coal-Mining Town's fire first).

## One battle, six copies

Every arena overlay carries its own copy of one battle source: the copies match instruction for instruction with
their immediates and call targets masked, and A0A's copy indexes its per-arena tables by `area - 10` and branches on
the area byte `0x800BF870` for arena-specific steps. Each copy's entry addresses:

| function | A0A | A0B | A0C | A0D | A0E | A0F |
|---|---|---|---|---|---|---|
| `EvilPig_tick` | `8010F238` | `8010FC1C` | `80110FE8` | `8010FEBC` | `8010F9B4` | own |
| `EvilPig_caught` (state 2) | `8010D88C` | `8010E22C` | `8010F504` | `8010D158` | `8010DD90` | `8010FE34` |
| `EvilPig_nextAttack` | `8010C094` | `8010CA34` | `8010DD0C` | `8010B960` | `8010C598` | `8010E63C` |
| `EvilPig_tombaContact` | `8010944C` | `801093F4` | `8010940C` | `8010943C` | `80109440` | `80109458` |
| `EvilPig_bagContact` | `80109314` | `801092BC` | `801092D4` | `80109304` | `80109308` | `80109320` |
| `PigBag_catch` | `80116FC8` | `80115B28` | `80116040` | `801158FC` | `80116350` | `801192C8` |
| `PigBag_tick` | `801179C0` | `80116520` | `80116A38` | own | `80116D48` | own |
| `Arena_weaponPass` | `8010A234` | `8010AE50` | `8010B174` | `8010A1D4` | `80109F44` | `8010A47C` |

"own" is a body that differs from A0A's (the Last Evil Pig, and A0D's bag), still to be read. Each arena's intro
flag is bit `area - 10` of `0x800BFA1A` (scene flag 102): set, the pig and the bag skip the entrance and the fight
starts at once (A0A `0x8010F3A4`, `0x80117B38`).

## Actors

- The pig: kind `+2` = 0x65, pointer at `0x1F80024C`. `+0x6E` is the throws still needed, 3 at init (A0A `0x8010F430`,
  stored at `0x8010F454`); the Last Evil Pig's state 0 sets 5 (A0F `0x801125F0`, stored at `0x80112614`), and its
  copy tests 3 and 2 where the others test 2 and 1.
- The bag: kind 0x64, pointer at `0x1F800248`. It orbits the arena centre (0x12C0, 0x1162) at radius 0x4B0 and
  publishes its position at `0x1F800240`/`242`/`244`; its model part `+0xC0[0]` turns its opening (part angle `+8`).
- `0x1F800246`, the battle phase: 0 fighting, 1 the pig held, 2 the pig thrown, 3 the pig in the bag.

## The pig's state machine (`EvilPig_tick`)

Byte `+4` is the state, `+5` the mode, `+6` its step; byte `+0` is the contact class (1 touchable, 2 untouchable,
3 knocked, 4 thrown, 8 hidden, 10 in the bag).

- State 0: the entrance (`EvilPig_intro` `8010F714`) unless the intro flag is set; then `+0x6E` = 3, state 1.
- State 1, the fight. `+0x2B` set skips the frame (counts down). Modes:
  - 0, decide: `EvilPig_nextAttack` picks the next mode from a per-arena table `0x8011BC80[(area - 10) * 2 +
    (+0x6E < 2)]` by `+0x66 & 0xF` and stores the attack id in `+0x64` (1-5); `EvilPig_dodgeTest` (`8010BFA8`: Tomba
    jumping (`G+0x144 == 1`) above it within reach) sends it under ground (mode 1) instead.
  - 1, burrow and re-emerge (`8010C850`): sinks, hides (`+0` = 2, 0x28 frames), reappears at a hole of the table
    `0x8011BA78` picked by `8010C1A4`, rises, `+0` = 1, and picks the mode `+0x64` names (5 or 6 for attacks 1 and 2,
    6 only on the last throw; 2 for 3 and 4; 3 for 5).
  - 2 (`8010CEE4`), 3 (`8010D748`), 5 (`8010EA9C`), 6 (`8010ECF0`): the attacks; each dodges through mode 1 when
    `EvilPig_dodgeTest` passes.
  - 4, idle: animation 10 for `(rand & 0x30) + 0x28` frames (`+0x40`), then mode 0. It never dodges.
- State 2, caught (`EvilPig_caught`), by mode:
  - 1, held: Tomba is biting it. For 0x5A frames, while Tomba stays in action mode 3 below substate 3, the pig and
    Tomba both turn toward the bag by at most 0x80 a frame; when the time runs out with Tomba still there, he is hurt
    (`Tomba_damageGuarded`) and thrown off. Once he jumps (substate 3 on) it keeps turning both toward the bag.
  - 3, thrown: step 0 sets `+0` = 4, phase 2, `0x800BF841`/`0x800BF809` (the rest of the arena waits), the heading
    `+0x56` turned toward the bag by at most 0x80 and a spin `+0x6A` by the camera's side; step 1 flies level at
    `+0x44` = 0x40 a frame along `+0x56` for 0x5A frames, the camera following (`8010BBB4`); a miss ends in steps 7
    and 8 (back to state 1, burrowing). In the bag: step 2 shrinks and spins it, 3 holds it, 4 and 6 spit it out.
  - 0, 2, 4-11, knocked: step 0 launches it away (`+0x2B << 4` or Tomba's side `G+0x147` for mode 2), it falls,
    fades and returns to state 1 mode 1 step 3 (re-emerge) with the next attack picked.
- State 3: freed.

## What reaches the pig

- Tomba's body, `EvilPig_tombaContact` (from the arena's Tomba contact loop `8010A0C8`, kind 0x65), through
  `CollisionResolve_classifyBodyContact` (`8001F40C`, -1 no contact, else the side): with `G+0x144 == 1` (landing on
  it from a jump), `+0` free of 0x18 and a top or side contact, `Tomba_biteStart` (`8001FDB4`, (pig, 6, 3, 0x1E))
  makes the grab: Tomba to action mode 3 hold 6 with `G+0x10` = the pig, the pig to state 2 mode 1. With
  `G+0x144 == 2` and `+0` free of 0x0A the pig is knocked (state 2 mode 0, `+0` = 3, `+0x2B` = the contact angle
  `>> 4`). Otherwise Tomba is pushed out and hurt (`Tomba_damageGuarded(G, pig, 1, 0)`).
- Tomba's weapons, `Arena_weaponPass`: every live weapon object on the list `0x800F2738` (`+0x24` next) with `+0`
  bit 0 and `+0x2B` clear, against each mover of kind 0x65 that `Box_touch` (`80022F04`) overlaps, calls
  `Weapon_hitActor` (`8001DC9C`, (weapon, pig, 0, 1)), or in A0E with the pig's `+0xBF` set `Weapon_hitShielded`
  (`8001E860`). `Weapon_hitActor` dispatches on the weapon kind `+2` (0-0xB); with resistance bit 0 set, as here,
  every kind knocks the pig (state 2, mode 0, or 4, 5, 6 or 10 by weapon, `+0` = 3, `+0x2B` = the weapon heading
  `>> 4`) and marks the weapon spent (`+0x2B` = 2). No weapon damages a pig: the throw into the bag is the only
  damage.
- The bag, `EvilPig_bagContact` (from the arena's collision pass `80109F08`, pig mover against bag collider): with the
  pig flying (`+0` = 4, `+0x2B` clear) and heading at the bag (`Trig_angleCmp` 0), `Box_overlap` (`800240FC`) and the
  bag's opening within 0x100 of front, the bag catches it: bag `+0x29` = 1, pig `+0` = 10, state 2 mode 3 step 2,
  phase 3. A pig that flies past (more than 0x100 away) is marked `+0x2B` = 1 and is not tested again.

## The aim

Only the heading is aimed for the player: while held, the pig and Tomba turn toward the bag at 0x80 a frame. The
flight keeps its height, so the throw lands only when it leaves at the bag's height (the bag bobs about y -0x4D8),
which is the jump's timing, while the bag's opening faces it.

## The bag (`PigBag_tick`, `PigBag_catch`)

State 1 mode 0 orbits; mode 1 (phase non-zero) stops orbiting once the pig is thrown (`0x800BF841`) and turns the
opening toward Tomba (`8011636C` plays its animation); its `+0x29` (the catch) moves it to mode 2, `PigBag_catch`:
step 0 pulls the pig in, 0x30 a frame in each of x, z and y (`PigBag_pull` `80116D58`), and once within 0x40 sets the
pig's step 3; step 1 closes and lowers `+0x6E` by one; step 2 either spits it out (sound 0x83) or, at zero, captures it
(`0x800BF84C` = 1, `0x1F800259` = 1, mode 3); step 3 sets the pig's step 6 and, on the last throw, clears the arena's
part effects. The capture leads to `EvilPig_captured` (`80116998`), which plays the robe and ends with the clear step
(`scene-transitions.md`, type 8).

## HUD

`FUN_80025D98` draws the HUD: the vitality gauge `GuestUiDraws_vitalityGauge` (`80025934`, (block `0x800ED058`, show,
colour)) draws one segment per vitality point up to the maximum from the layout `0x8009D30C[block + 10]`, then the
digit and the ring (`vitality-gauge.md`). It reads only the vitality `0x800E7FEE` and its maximum `0x800BF87D`, so a
second gauge needs only another pair of values and an origin.
