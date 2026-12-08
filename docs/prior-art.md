# Prior art

Other work on Tomba! 2 (USA): boot `SCUS_944.54` (SHA-1 `9f68ffd6e4dfa9f9ff6ba6818760ee4c625be421`) loading
`MAIN.EXE` (SHA-1 `f41c4065788e8c838cbd8b22f0fff6d4bc7de49a`) and the 28 `BIN/*.BIN` overlays in `docs/overlays.md`.
Rows checked through the GitHub API on 2026-11-13; address checks against our images date from 2026-10-13. Where a
reference and our measurement disagree, the measurement wins. Licences are GitHub's SPDX ids; "none" means no licence
file GitHub recognises. Permissive sources (MIT, BSD, zlib, CC0) may be copied with attribution; the rest are evidence
only, and none of their names or code enter this repository.

## Projects

| project | URL | kind | licence | target build, how matched | what we may take | verified features (file) | last push |
|---|---|---|---|---|---|---|---|
| erneztox/tomba2-decomp | https://github.com/erneztox/tomba2-decomp | Ghidra C dumps (`src/main`, `src/scus`, `src/overlays`, 8,984 `.c`), `symbol_addrs.txt` (~2,100 names), and a Rust/Bevy reimplementation (`bevy_tomba2/`) | none | USA `MAIN.EXE` `f41c4065…` and `SCUS_944.54` `9f68ffd6…` (README, 2026-10-13). Not a decomp: no splat config, no build; its README now says it is no longer byte-matching | evidence only (function boundaries; names are unverified and conflict with ours at `0x8001D940`, `0x8001DB8C`, `0x8001CE90`) | none for the PS1 build | 2026-10-14 |
| mstan/Tomba2Recomp | https://github.com/mstan/Tomba2Recomp | psxrecomp static recompilation | NOASSERTION (PolyForm-Noncommercial-1.0.0) | USA `SCUS-94454` (and Italian PAL): boot entry `0x80018B6C` equals our header; hooks `0x8003F9A8`, `0x8003D0BC`, `0x8003FA44` are function starts in our `MAIN.EXE` | nothing (runtime and design excluded) | widescreen plugin `src/mods/tomba2_widescreen_plugin.c`; interpolation retired to `development/retired-interpolation/` | 2026-11-06 |
| igawa6/Tomba2RecompDS | https://github.com/igawa6/Tomba2RecompDS | fork of Tomba2Recomp (dual screen, Android) | NOASSERTION (psxrecomp-v4 PolyForm) | same as Tomba2Recomp | nothing | claims 60 fps interpolation; only mod manifests (`mods/preloaded/packages/tomba2.experimental.interpolated-frame-rate/`) seen | 2026-09-11 |
| dguillot-gh/tomba2-android | https://github.com/dguillot-gh/tomba2-android | psxrecomp Android build scripts | MIT (own code over psxrecomp) | USA disc per README; not address-checked | evidence of target only | | 2026-11-06 |
| SiergiejW/Tomba2Edit | https://github.com/SiergiejW/Tomba2Edit | asset editor/extractor (levels, collision, models, animation, text, audio, movies) | none | Tomba! 2 disc data | evidence only (formats) | | 2026-11-09 |
| WCreve/Tomba2_Randomizer | https://github.com/WCreve/Tomba2_Randomizer | randomizer | GPL-3.0 | US disc, not checked | evidence only | | |
| jywjyw/tomba2-hack | https://github.com/jywjyw/tomba2-hack | Chinese translation from the JP disc | none | JP build | evidence only (text/font formats) | | 2025-04-10 |

No other decompilation of `SCUS_944.54`/`MAIN.EXE` exists, and before this repository no splat config existed for
any region. erneztox/tomba2-decomp's `symbol_addrs.txt` (no licence, names unverified) is evidence only: none of its
names are in `config/symbols/`, which holds only names from our own RE.

## Cheat codes (psx-tomba mods plans 0061-0064)

Searched 2026-11-13 for existing Tomba! 2 mods: pit void-out, permanent suit abilities, co-op, sea/sky
replacement. None exists; only GameShark/CodeBreaker/Action Replay codes for the USA disc, which name RAM we can
cross-check (evidence only, no code):

| source | codes | what they tell us |
|---|---|---|
| almarsguides.com (Tomba 2 NTSC-U CodeBreaker, Action Replay, ASM codes pages); cheatcc.com; gamerevolution.com | Infinite Health `800E7FEE 0010`; items `300BFAB4`..`300BFABF`; outfits `300BFAC0`, `800BFAC2 0101`, `300BFACA`; Max AP `800BF874`/`800BF876`; magic `800BF87E`; event flags `0x800BF8A8`/`0x800BF8AA` | the inventory is one count byte per id from `0x800BFAB4` with the suits at `0x800BFAC0`..; vitality halfword `0x800E7FEE` |
| almarsguides.com ASM codes | Squirrel Suit flight `8005721C EA60`, `8005709A 2400`; Walk On Water `800456BE 2400` (held by `D00ECF55`); Golden Power invulnerability (`80059FB8`, `80066260`, `80022C10`, `80020288`, `80022D1C` set to `FE50`/`9042`); Moon Jump `80057638`; Uncap FPS `80050CDA`/`80050CF2 2400` | code patches that name branch sites in the suit, water and damage paths; each needs our own decompilation before any use |

Searched 2026-11-13: GitHub repositories ("tomba", "tomba2", "tomba decomp", "tombi", "evil swine", "Tomba2Engine",
serials), decomp.dev, and the web for Tomba 2 decomps, widescreen and 60 fps patches.

## Water (psx-tomba plan 0075, goal G006)

Searched 2026-12-06 for water enhancements to Tomba! 1/2 and for the techniques other ports use. Nothing exists for
either Tomba: no mod, texture pack, shader or recomp feature touches the water.

| project | URL | kind | licence | what it does to water |
|---|---|---|---|---|
| mstan/Tomba2Recomp (and forks) | https://github.com/mstan/Tomba2Recomp | psxrecomp static recompilation | PolyForm-Noncommercial | nothing; fixes a water/cloud UV seam at the old 4:3 edge in its compositor |
| mstan/TombaRecomp (Tomba! 1) | https://github.com/mstan/TombaRecomp | psxrecomp | PolyForm-Noncommercial | nothing; loads DuckStation-format texture packs keyed by palette, which cannot follow a palette cycle |
| Tomba! / Tomba! 2 Special Edition (Limited Run, 2025) | https://store.playstation.com/concept/10015010 | commercial re-release, closed | — | "updated 3D visuals", no water change described; evidence of nothing |
| DuckStation PGXP / texture replacement | https://github.com/stenzek/duckstation | emulator | not SPDX | perspective-correct, sub-pixel vertices; replacements per palette state, never blended |
| Beetle PSX HW | https://github.com/libretro/beetle-psx-libretro | emulator | GPL-2.0 | PGXP as above |
| RT64 | https://github.com/rt64/rt64 | N64 renderer for emulators and ports | MIT | in-betweens by matching tagged draws, texture scroll interpolated; the model for water that moves exactly where the original moves |
| Zelda64Recomp | https://github.com/Zelda64Recomp/Zelda64Recomp | static recomp over RT64 | GPL-3.0 | scrolling water at any frame rate with the original texture |
| OpenGOAL (Jak 1-3) | https://github.com/open-goal/jak-project | decomp port | ISC | `game/graphics/opengl_renderer/ocean/` redraws the PS2 ocean natively from the game's own wave data and timing, near/mid/far mesh tiers and envmap kept |
| canvascycle "BlendShift" | https://github.com/jhuckaby/canvascycle | palette-cycle player | MIT | each palette entry faded into the next by the tick's fraction: palette-cycle interpolation |

Taken: nothing as code. The techniques: the cycle's CLUT rows cross-faded between ticks (psx-tomba's replay already
does this for the declared rows), the game's own polygons tessellated with its texture and phase kept (OpenGOAL), and
motion tied to the game's own clock and draw identity (RT64).

## Fire (psx-tomba plan 0077, goal G007)

Searched 2026-12-06 for fire enhancements to Tomba! 1/2 and for fire and particle work in other ports and remasters.
Nothing exists for either Tomba: no mod, pack or recomp feature touches the flames.

| project | URL | kind | licence | what it does to fire |
|---|---|---|---|---|
| mstan/Tomba2Recomp (and forks) | https://github.com/mstan/Tomba2Recomp | psxrecomp static recompilation | PolyForm-Noncommercial | nothing found for fire |
| DuckStation texture replacement | https://github.com/stenzek/duckstation | emulator | not SPDX | a replacement per flipbook cell and palette, swapped whole each frame; no in-between, no particles |
| NVIDIA RTX Remix 1.2 particle system | https://wccftech.com/nvidia-rtx-remix-1-2-advanced-path-traced-particle-system/ | remaster runtime (DX8/9) | proprietary | particles emitted from tagged game draws, simulated host-side: the model for embers placed by the game's own emitters |
| GTA V "Revamped Particle Effects" | https://www.gta5-mods.com/misc/gtav-particle-rework | asset mod | none | new fire art; excluded here (no new art) |
| RT64 | https://github.com/rt64/rt64 | N64 renderer | MIT | in-betweens by matching tagged draws; flipbooks are not cross-faded |
| canvascycle "BlendShift" | https://github.com/jhuckaby/canvascycle | palette-cycle player | MIT | frames faded by the tick's fraction: the cross-fade technique, here applied to flipbook cells |

Taken: nothing as code. The techniques: a flipbook cross-faded between its two ticks' cells (exact under the flames'
additive blend), particles placed by the game's own emitters and clock (RTX Remix's approach, without new art), and
the detail scaled by projected size as better water's cells are.

## Charles co-op (psx-tomba plan 0064)

Searched 2026-12-06 (web, GitHub code search over the projects above) for a Tomba! 2 two-player mode, a playable Charles
or a co-op hack: none exists. Co-op mods exist for other games (Super Mario 64's online co-op, Super Mario Galaxy 2's
split screen, Burning Rangers) but none touches Tomba.

| source | what it gives | used |
|---|---|---|
| SiergiejW/Tomba2Edit `docs/reference/TOMBAMAP_us.txt`, `labels/us-retail.json` (no licence) | a map of `TOMBA2.DAT` naming Charles's model at 0x14F314 (A02 pack), 0x548B88, 0x60C2CC and 0x863800, and the intro's at 0x28A68 | evidence only; the offsets were checked against the disc and `TOMBA2.IDX` (`notes/charles.md`) |
| SiergiejW/Tomba2Edit `game/npc_catalogue.py` | that Charles's body plays the towns' shared animation set | evidence only; the shared set's address was matched in A02's RAM |
| the event lists of the game's FAQs (video-games-museum.com, Tomba! 2 guide) | Charles's retail places: the coal-mining town's house, the Kujara summit, the Donglin deep forest | where to look; not yet confirmed in RAM |

Usable: nothing as code or design. The co-op model is the plan's own (a sidekick who cannot fail, after Tails in
Sonic 2).

## The game's own menus (psx-tomba plan 0078)

Searched 2026-12-08 (web) for a Tomba! 2 mod or hack that adds rows to the pause menu or the Options pages: none
exists; Tomba! 2 hacks are cheat codes, the randomizer and translations (the Projects table). Ports of other games
that put their own options inside the retail menus:

| source | what it gives | used |
|---|---|---|
| fgsfdsfgs/perfect_dark (PC port of the n64decomp Perfect Dark decomp) | its port options as an "Extended" entry inside the game's own options menus, drawn by the game's menu dialog code | the model: port rows in the retail menu, in retail style, beside the retail rows |
| sm64ex (Super Mario 64 PC port fork) | an options menu opened from the game's pause screen, drawn in the game's own font | the model for reaching port options from pause |
| jkdansereau/goldeneye-pc-port | a separate overlay (F10 / Select) for its options | the opposite choice; ours keeps host and framework options in the RmlUi overlay |

Usable: nothing as code (different engines); the design follows Perfect Dark's: a retail-styled entry in the
game's own Options leading to the port's rows.

## Boss fights (psx-tomba plan 0076, goal G009)

Searched 2026-12-06: Tomba! 2 mods, cheats and romhacks (GameFAQs, romhacking.net, GameShark/PAR code lists,
GitHub), and boss-HP or stun-then-capture mods for other capture-style bosses.

| project | URL | kind | licence | what it does to the Evil Pig fights |
|---|---|---|---|---|
| mstan/Tomba2Recomp (and forks) | https://github.com/mstan/Tomba2Recomp | psxrecomp static recompilation | PolyForm-Noncommercial | nothing found for the fights |

Taken: nothing. No mod gives the Evil Pigs hit points or a guaranteed throw. The design follows the battle's own
states (`docs/notes/evil-pig-battles.md`).
