# Tomba! 2 decomp

A decompilation of **Tomba! 2: The Evil Swine Return** (USA, `SCUS-94454`), set up with
[splat](https://github.com/ethteck/splat). It currently holds the build-matched split configuration for every
code image on the disc, a symbol map from our own reverse engineering, and the RE notes. No C is matched yet.

The PC port [psx-tomba](https://github.com/SomeoneIsWorking/psx-tomba) consumes this repository as a submodule and
reads its guest addresses from the symbol map.

## Bring your own disc

No game bytes are ever committed here: not the executables, not overlays, not the split assembly or data. Copy the
files from your own disc into `disc/` (gitignored), keeping the disc's layout:

```
disc/SCUS_944.54
disc/MAIN.EXE
disc/BIN/START.BIN  DEMO.BIN  GAME.BIN  SOP.BIN  OPN.BIN  CRD.BIN  A00.BIN .. A0L.BIN
```

Each config carries the file's SHA-1 and splat refuses a mismatch. The images are listed in `docs/overlays.md`.

## Progress

Counted by re-harness's `tools/decomp_progress.py` over the split: C is functions written in matched C, by count and by code bytes; named is functions the symbol map names; noted is functions a doc under `docs/` describes.

<!-- progress -->
| image | functions | C | C (bytes) | named | noted |
|---|---:|---:|---:|---:|---:|
| a00 | 511 | 0.0 % | 0.0 % | 6.7 % | 19.8 % |
| a01 | 406 | 0.0 % | 0.0 % | 4.9 % | 12.6 % |
| a02 | 306 | 0.0 % | 0.0 % | 1.6 % | 5.9 % |
| a03 | 44 | 0.0 % | 0.0 % | 4.5 % | 11.4 % |
| a04 | 474 | 0.0 % | 0.0 % | 1.3 % | 3.8 % |
| a05 | 470 | 0.0 % | 0.0 % | 1.1 % | 4.0 % |
| a06 | 519 | 0.0 % | 0.0 % | 1.5 % | 5.6 % |
| a07 | 373 | 0.0 % | 0.0 % | 2.1 % | 3.5 % |
| a08 | 536 | 0.0 % | 0.0 % | 1.1 % | 4.3 % |
| a09 | 51 | 0.0 % | 0.0 % | 0.0 % | 2.0 % |
| a0a | 133 | 0.0 % | 0.0 % | 15.0 % | 21.8 % |
| a0b | 107 | 0.0 % | 0.0 % | 18.7 % | 21.5 % |
| a0c | 121 | 0.0 % | 0.0 % | 9.9 % | 11.6 % |
| a0d | 106 | 0.0 % | 0.0 % | 11.3 % | 12.3 % |
| a0e | 114 | 0.0 % | 0.0 % | 12.3 % | 18.4 % |
| a0f | 140 | 0.0 % | 0.0 % | 7.9 % | 7.1 % |
| a0g | 38 | 0.0 % | 0.0 % | 5.3 % | 10.5 % |
| a0h | 35 | 0.0 % | 0.0 % | 11.4 % | 17.1 % |
| a0i | 33 | 0.0 % | 0.0 % | 12.1 % | 15.2 % |
| a0j | 52 | 0.0 % | 0.0 % | 7.7 % | 7.7 % |
| a0k | 139 | 0.0 % | 0.0 % | 0.0 % | 6.5 % |
| a0l | 110 | 0.0 % | 0.0 % | 4.5 % | 7.3 % |
| crd | 35 | 0.0 % | 0.0 % | 60.0 % | 51.4 % |
| demo | 15 | 0.0 % | 0.0 % | 13.3 % | 20.0 % |
| game | 33 | 0.0 % | 0.0 % | 24.2 % | 54.5 % |
| main | 1741 | 0.0 % | 0.0 % | 30.3 % | 17.9 % |
| opn | 16 | 0.0 % | 0.0 % | 0.0 % | 0.0 % |
| scus_944.54 | 306 | 0.0 % | 0.0 % | 0.0 % | 0.7 % |
| sop | 41 | 0.0 % | 0.0 % | 22.0 % | 41.5 % |
| **all** | **7005** | **0.0 %** | **0.0 %** | **11.0 %** | **11.3 %** |

As of 2026-12-16.
<!-- /progress -->

## Split

```
uv run --frozen splat split config/main.yaml
uv run --frozen splat split config/scus_944.54.yaml
uv run --frozen splat split config/overlays/a00.yaml     # one config per overlay
```

Output goes to `asm/<image>/` and `build/`, both gitignored. splat is pinned in `pyproject.toml`/`uv.lock`.

## Layout

| path | what |
|---|---|
| `config/*.yaml`, `config/overlays/*.yaml` | splat configs, one per image |
| `config/symbols/<image>.txt` | the symbol map, splat `symbol_addrs` format; overlay configs also read `main.txt` |
| `docs/overlays.md` | the image set, load slots and segment boundaries |
| `docs/re-frontier.md` | the ordered RE evidence chain (`re_frontier.py`) |
| `docs/notes/` | behaviour notes on guest routines |
| `docs/unplaced-overlay-names.md` | named overlay routines whose image is not yet recorded |
| `docs/prior-art.md` | other Tomba! 2 work, licences and what we take |

Notes cite psx-tomba paths (`game/...`, `docs/issues/...`) where a port owner or an issue holds the evidence.

## Licence

MIT (`LICENSE`), covering this repository's own files only. Tomba! 2 is © Whoopee Camp / Sony Computer
Entertainment; nothing of it is distributed here.

Built with AI assistance (Claude and other LLMs).
