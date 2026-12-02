# Tomba's model

Read live on 2026-12-02 in A00 (the beach, entry 0, standing), Tomba's block G = `0x800E7E80`.

## Parts

Tomba is 17 rigid parts: G's render commands (`G+8` count, `G+9` capacity, pointers at `G+0xC0 + 4i`), each a record
of the render-record pool (`0x800F2740`, stride 0x44). Per record: `+6` parent index (negative: G's own matrix,
`tomba-draw-transform.md`), `+8/A/C` part angles, `+0x2C/30/34` world position, `+0x18` local rotation, `+0x38/3A/3C`
part offset, `+0x40` its geometry block. `Render_cmdListDispatch` `0x8003CDD8` composes each part's matrix with the
camera and draws its block through the area's mode table, or the resident GT3/GT4 pair `0x8007FDB0`/`0x8008007C`.

| part | parent | GT3 | GT4 | | part | parent | GT3 | GT4 |
|---|---|---|---|---|---|---|---|---|
| 0 | G | 16 | 7 | | 9 | 8 | 10 | 2 |
| 1 | 0 | 66 | 3 | | 10 | 9 | 11 | 0 |
| 2 | 0 | 0 | 9 | | 11 | 10 | 6 | 1 |
| 3 | 2 | 8 | 8 | | 12 | 8 | 10 | 2 |
| 4 | 3 | 10 | 0 | | 13 | 12 | 11 | 0 |
| 5 | 0 | 0 | 9 | | 14 | 13 | 6 | 1 |
| 6 | 5 | 12 | 6 | | 15 | 1 | 0 | 2 |
| 7 | 6 | 10 | 0 | | 16 | 15 | 0 | 2 |
| 8 | G | 12 | 3 | | | | | |

188 triangles and 55 quads in all. The blocks sit one after another at
`0x8017C858`-`0x8017ED44` in the beach's RAM.

## Geometry block

A 16-byte header, then the GT3 records, then the GT4 records:

- header: word 0 the counts (GT3 count in bits 0-7, GT4 count in bits 16-23), words 1-3 zero;
- GT3 record, 36 bytes: `+0` rgb0 | code 0x34, `+4` colour word (top byte: depth mode and emitter flags),
  `+8` uv0 | CLUT, `+0xC` uv1 | tpage, then the corners' s16 part-local x, y, z (`+0x10/12/14`, `+0x18/1A/16`,
  `+0x1C/1E/20`) and uv2 at `+0x22`;
- GT4 record, 44 bytes: the same first four words, uv2 | uv3 at `+0x10`, corners at `+0x14/16/18`, `+0x1C/1E/1A`,
  `+0x20/22/24`, `+0x28/2A/26`.

## Texture

Every record samples one 4-bit page: tpage 0x0017, VRAM (448, 256), 256 x 256 texels. Ten CLUTs, all at x 496:
rows 413-488 (`0x675F` ... `0x7A1F`; `0x7A1F` on 105 records, `0x795F` on 43, `0x681F` on 28).

## Open

- Which file and texture group carry the blocks and the page (`texture-groups.md`).
- Whether other suits swap the blocks, the CLUTs or both.
