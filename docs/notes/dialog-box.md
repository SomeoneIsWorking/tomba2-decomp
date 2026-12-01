# Dialog box step and the cutscene letterbox cue

`FUN_8007D594` (`DialogBox_step`, a0 = the box node) runs one frame of a dialog box. Its state is `box + 5`, its
kind `box + 3`; `box + 0x46` bit 0 locks it against the pad.

- State 1, typing. Kinds 0-1: with the confirm edge (`g_PadPressed & 0x1F800174`) and the box unlocked, the stream
  runs to the page end in one call (`FUN_8007C0D0(box, 0)`); otherwise the mode timer `box + 0x40` counts down
  and lays one more step (`FUN_8007C0D0(box, 1)`). Kinds 2-5 only use the timer.
- State 2, page shown. With the confirm edge and the box unlocked it plays the page sound (`FUN_8001CF78`, unless
  `box + 0xD` is -1) and turns the page (`FUN_8007D14C`); otherwise it draws the continue prompt (`FUN_8007CDD4`)
  every 9 frames.
- `0x1F800174` (u16) is the confirm mask from the button layout, 0x2000 (Circle) in the default layout.
- `g_PadCurrent` (`0x800ECF54`) is the pad sample `FUN_800788AC` takes each frame and `g_PadPrevious` the one
  before; `g_PadPressed` is `cur & ~prev`, so a held button gives one edge.

`0x1F800137` (u8) is the letterbox cue: 1 while a cutscene holds the bars open (`FUN_80026864`), 0 or 2 closes
them. The music coordinator reads the same byte as dialog mode.
