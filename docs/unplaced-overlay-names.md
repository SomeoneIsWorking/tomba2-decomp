# Unplaced overlay names

Routines psx-tomba named at MODE-slot addresses (`0x80108F9C` up) without recording which overlay image holds
them, and labels inside a function. Overlays reuse the slot, so a name enters `config/symbols/<image>.txt` only once its image is known. Move a
row there when it is placed.

| address | name |
|---|---|
| `0x801063C0` | `Demo_s0` |
| `0x801063F4` | `Engine_frame` |
| `0x801063F4` | `Engine_stageMain` |
| `0x8010641C` | `Demo_s1` |
| `0x80106464` | `Demo_s2` |
| `0x801064E8` | `Demo_s3` |
| `0x80106580` | `demo_frame_s4` |
| `0x801065DC` | `demo_frame_s5` |
| `0x801065EC` | `Demo_s6` |
| `0x8010957C` | `AreaFadeSequencer_step` |
| `0x80117658` | `beh_prng_velocity_machine` |
| `0x80118690` | `shared_8690` |
| `0x80127C9C` | `dat_tail` |
| `0x80127CD0` | `cd0_tail` |
| `0x8012D6AC` | `step_node18` |
| `0x8012D78C` | `advance_node32` |
| `0x8012D7D8` | `step_node18` |
| `0x8012D7FC` | `despawn_flag_block` |
| `0x8012D844` | `tail_set1_and_render` |
| `0x8012D848` | `tail_set1_and_render` |
| `0x8012D84C` | `tail_set1_and_render` |
| `0x8012DA04` | `beh_typed_anim_spawn` |
| `0x80131D08` | `beh_two_child_steer` |
| `0x801353C8` | `common_tail` |
| `0x80182000` | `preload_build_vram` |
