# HZB Format

HZB is the track hazard format referenced by `RAB.HazardFile`. Files use the normal tokenized binary encoding and contain one top-level hazard list.

## Installed Coverage

The installed corpus has 14 `HAZARDS.HZB` files. Focused LibLR1 validation loads and byte-identically no-change round-trips all 14, covering 27 entries across the shipped token set:

`0x28`, `0x29`, `0x2A`, `0x2B`, `0x2C`, `0x2D`, `0x2E`, `0x2F`, `0x30`, `0x32`, `0x33`, `0x34`, `0x36`, `0x3D`, `0x3E`, `0x3F`, `0x40`, `0x43`, `0x48`, `0x49`.

## Top-Level Layout

| Token | Field | Type | Notes |
|---|---|---|---|
| `0x27` | Hazards | counted list | Count is followed by a `{ ... }` body containing hazard entries |

## Entry Tokens

| Token | LibLR1 name | Shape |
|---|---|---|
| `0x28` | Pillar objects | Bare token; native loader resolves `piltop` / `pilcol` |
| `0x29` | Sphinx blowup | Bare token; native loader resolves `sphinx` / `blowup` |
| `0x2A` | flag/structural object | Bare token |
| `0x2B` | Ghost trail | Bare token; native loader resolves `ghostly` / `gtrail` |
| `0x2C` | Lava/bubble setup | Bare token; native loader resolves `mmlavbl` |
| `0x2D` | Mars Mission code setup | Bare token; native loader resolves `mmcode1` / `mmcode2` / `mmcode3` |
| `0x2E` | flag/structural object | Bare token |
| `0x2F` | flag/structural object | Bare token |
| `0x30` | Default display/particle setup | Bare token; native loader resolves `dp_def` |
| `0x32` | flag/structural object | Bare token |
| `0x33` | Cannon / path struct | Struct with vectors, radius, checkpoint; native loader resolves `cannonb` |
| `0x34` | Destructible hazard | Struct with collision model, model list, checkpoint |
| `0x36` | Surface hazard | String plus two floats |
| `0x3D` | Water zone | Struct with two vertex/index arrays and optional path sub-struct |
| `0x3E` | Rotating hazard | Struct with model, checkpoint, four floats |
| `0x3F` | flag/structural object | Bare token |
| `0x40` | Spinning hazard | Struct with checkpoint, optional position/model, duration, rotation |
| `0x43` | Animated hazard | Struct with model, checkpoint, duration |
| `0x48` | Flying hazard | Struct with checkpoint, model, three floats |
| `0x49` | flag/structural object | Bare token |

## Native Runtime Notes

`lr_load_hzb` is an object factory. It reads token `0x27`, then allocates a runtime object per hazard token and calls that object's virtual load slot. Some runtime names are resource-string backed, such as pillar objects (`piltop`/`pilcol`), sphinx blowup (`sphinx`/`blowup`), ghost trail (`ghostly`/`gtrail`), `mmlavbl`, `mmcode1`-`mmcode3`, `dp_def`, and cannon (`cannonb`).

Water zones are confirmed by Ghidra as token `0x3D`: `hzb_load_water_zone` reads vertex/index arrays under tokens `0x37` and `0x38` and accepts the token `0x33` path/cannon sub-struct.

LibLR1 keeps the raw `Type` byte and existing fields intact, but exposes `NativeRole` for evidence-backed roles and non-breaking `CannonData` / `CannonPath` aliases for the token `0x33` struct where the native loader resolves `cannonb`. Tokens without resource-string or runtime-behavior evidence remain structural.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 14 shipped `.HZB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when hazard entries are modified.
