# The pause menu and the Options pages

Start's pause menu (GAME page 1) and the Options pages it opens (page 3), which the title's Options item opens too.
Read from `PauseMenu_step` (`FUN_801084F8`, GAME), `GameStage_pageStep` (`FUN_8010810C`, GAME), and in MAIN
`GuestUiDraws_pauseMainPage` (`FUN_8007EAE4`), `OptionsMenu_step` (`FUN_8007B45C`), its page draws `FUN_8007F078`,
`FUN_8007F104`, `FUN_8007F250`, `FUN_8007F498`, `FUN_8007F73C`, `FUN_8007F8F8`, `OptionsMenu_commit`
(`FUN_8007B38C`) and `MenuText_centredColumn` (`FUN_800793C4`), with `decomp_pipeline.py` (2026-12-08). Ghidra holds
no function object at `0x8007B45C` (its callers are "inside no function"), so its C was checked against the branch
sites the `--refs 0x800BF808` query lists, all inside `0x8007B528..0x8007BD80`.

`g_PadPressed` (`0x800E7E68`) is the pressed-edge word every step reads: `0x0010` Up, `0x0040` Down, `0x0020`
Right, `0x0080` Left, `0x0008` Start, `0x1000` Triangle, `0x2000` Circle, `0x4000` Cross. `0x800ECF54` is the held
word (Screen adjust's repeat). `g_MenuEntry` (`0x800BF808`) is the cursor row of whichever menu is open; the same
byte is the first byte of the 104-byte control block `FUN_800796DC` zeroes.

## The pause menu (GAME page 1)

`GameStage_pageStep` page 0 opens it on Start: `sm[0x6B] = 1`, `0x1F800136 = 1` (the field draws under it),
`g_MenuEntry = 0`, `0x800BF84A = 0`, `SongSwitch_play(0)` (the pause tone), and `FUN_8001CF78(0)` unless
`0x800BE0E4 & 4`. Each frame page 1 dims the field (`ScreenFade_draw(0x808080, 0, 4)`) and calls `PauseMenu_step`.

`PauseMenu_step` first draws the page (`GuestUiDraws_pauseMainPage`), then takes one press:

| press | effect |
|---|---|
| Up | `g_MenuEntry - 1` unless 0; sound 0x15 |
| Down | `g_MenuEntry + 1` unless already 2; sound 0x15. No wrap either way |
| Start or Circle (`0x2008`) | `sm[0x6B] = 2` (back to play), `SongSwitch_play(1)`; no sound |
| Cross | `sm[0x6B] = g_MenuEntry + 3`, `sm[0x50] = 0`, `0x1F800136 = 2` (the field draw held off), sound 0x11. Page 3 Options sets `g_MenuEntry = 0`; page 4 Load data and 5 Quit game call `ModeStateArm_arm(0, 0, 0)` and set `g_MenuEntry` to 0 (load) or 1 (quit's "No") |

The row count, 3, is a constant in both the step (the Down clamp) and the draw; there is no row table in data.
The page numbers come from `entry + 3`, so a fourth entry would open page 6 (the field subscreen): an added row is
taken before that sum.

### `GuestUiDraws_pauseMainPage` (`FUN_8007EAE4`)

- The rows' strings are three pointers in MAIN data: `0x800A2854` "Options", `0x800A2858` "Load data",
  `0x800A285C` "Quit game" (ASCII, NUL-terminated, at `0x80010ADC`, `0x80010AD0`, `0x80010AC4`).
- `MenuText_centredColumn(strings, 3, xs)` writes each row's centred x, `0xA0 - (strlen / 2) * 8`, and returns the
  leftmost of them minus 16 (`left`).
- Row i is `Font_drawText(xs[i], 0x58 + 16 i, colour, string, bucket 0)`, colour 2 for the selected row, 0 else.
- The feather cursor is `UiSprite_drawFixedDef152(left, rowY + 4, 1)`.
- The frame is nine `UiSprite_quads` pieces, definition indices `0x800A58E8[i]` (s16) into the pointer table
  `0x80017334`, template base `*0x800ECF58`, attributes `{0, 1, 0x8000}` (bucket 1, semi-transparent). A
  placement is the top-left `(x, y)` plus an optional `(w, h)` (0 keeps the piece's own size):

  | piece | x | y | w | h |
  |---|---|---|---|---|
  | 0, 1 | `left - 14` | `0x5C`, `0x84` | | |
  | 2, 3 | `0x148 - left` | `0x5C`, `0x84` | | |
  | 4, 5 | `left - 14`, `0x148 - left` | `0x67` | | `0x18` |
  | 6, 7 | `left - 4` | `0x51`, `0x8F` | `0x146 - 2 left` | |
  | 8 | `left - 4` | `0x54` | `0x146 - 2 left` | `0x40` |

  The frame's height is fixed for three rows; one more row (16 pixels) moves pieces 1, 3 and 7 down 16 and
  stretches 4, 5 and 8 by 16.

## The Options pages (`OptionsMenu_step`, `FUN_8007B45C`)

One step for the in-game page 3 and the title's Options (DEMO s6 calls it and watches `sm[0x50]`). Before its
switch it takes Triangle: sound 0x11, `sm[0x6B] = 2`, `OptionsMenu_commit`, return. Then it draws the footer
(`FUN_8007F078`: the Circle and Triangle icons through `Font_iconGlyphEmit` with ":Return" and ":Exit" in the small
font at y 200) and runs the page in `sm[0x50]`:

| `sm[0x50]` | page | draw | rows | values |
|---|---|---|---|---|
| 0 | Select Options | `FUN_8007F104` | Messages, Sound, Screen adjust, Controls | Cross opens page `entry + 1`, `sm[0x60] = 0`, `g_MenuEntry = 0`, sound 0x11; Circle: sound (0x14, -9), `sm[0x6B] = 1`, `g_MenuEntry = 0`, `0x1F800136 = 1`, `OptionsMenu_commit` |
| 1 | Messages | `FUN_8007F250` | Speed, Voices | `0x800FB161` 0..2, `0x800FB162` 0..1 |
| 2 | Sound | `FUN_8007F498` | three rows | `0x800FB163` 0..1, `0x800FB164`, `0x800FB165` 0..9 (applied through `FUN_80075D58`) |
| 3 | Screen adjust | `FUN_8007F73C` | | `0x800E7E70` -8..8, `0x800E7E72` 0..16 (with their copies at `0x800EA0B0`/`0x800EC120`), held repeat after 8 frames |
| 4 | Controls | `FUN_8007F8F8` | Vibration, Configuration | `0x800FB167` 0..1, `0x800FB166` 0..1 |

On a value page Circle goes back to page 0 with sound (0x14, -9) and `g_MenuEntry` set to the page's own row
(page - 1); Up and Down move `g_MenuEntry` (sound 0x15, no wrap); Left and Right step the row's value (sound 0x15,
clamped, no wrap). Values live in the `0x800FB160` block while the pages are open; `OptionsMenu_commit` copies them
to the saved block (`0x800BFE4C..`, `0x800BF8A3`, `0x800BF88A`/`B`) on the way out. Page 0's Down clamp is a
constant (`entry > 2` refuses), like the pause menu's.

### The page draws

- Page 0 (`FUN_8007F104`): the ":Select" hint (`Font_iconGlyphEmit(0x26, 200, ...)` and the small font at x 0x32),
  the title "Select Options" at (0x20, 0x20) colour 0, the four rows centred by `MenuText_centredColumn` from y
  0x4C, 24 apart, colour 8 for the selected row, the cursor at `(left, rowY + 4, 0)`, then the backdrop
  `OptionsPage_pushBackdrop`. A fifth row at y 0xAC ends above the hint at y 200.
- Page 4 (`FUN_8007F8F8`), the on/off page: the title "Controls" at (0x30, 0x20); rows from x 0x40, y 0x40 then
  0x58 (24 apart), colour 8 selected; the cursor at `(0x2C, rowY + 4)`; each row's choices on the row's y + 3:
  "On" at x 0xC4 and "Off" at 0xF4 with "/" (`0x800172F0`) at 0xE0, the chosen one colour 3, the other 0. "On" and
  "Off" are `0x800A28D8` and `0x800A28DC`.
- Strings are plain ASCII in MAIN (`0x80010xxx`); the drawers take a guest pointer, so a new row's text has to be in
  guest memory when the drawer runs (the port's `HintWriter` writes its text into the caller's guest frame).

## Extending a menu

Neither menu has a data-driven row table: both counts are immediates in the step's clamp and the draw's loop, and
both draws build their string arrays on the stack. A row is added by owning the step and the draw of that page
(the rest of the step stays the guest's), reusing the leaves above with their retail positions, colours and sounds.
