# MDB — Material List

Named material definitions with colors, textures, and rendering flags.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Materials | `0x27` | `Dict<string, MDB_Material>` |

## MDB_Material Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Ambient Color | `0x28` | LRColor (RGBA) | Ambient lighting color |
| Diffuse Color | `0x29` | LRColor (RGBA) | Base diffuse color |
| Bool2A | `0x2A` | flag | Disable Smooth Shading |
| Bool2B | `0x2B` | flag | Unknown boolean |
| Texture Name | `0x2C` | string | Reference to texture file |
| Bool2D | `0x2D` | flag | Unknown boolean |
| Bool2E | `0x2E` | flag | Unknown boolean |
| Bool38 | `0x38` | flag | Unknown boolean |
| Bool3A | `0x3A` | flag | Unknown boolean |
| Bool3F | `0x3F` | flag | Unknown boolean |
| Bool41 | `0x41` | flag | Unknown boolean |
| Bool45 | `0x45` | flag | Unknown boolean |
| Alpha | `0x46` | int (nullable) | Alpha/transparency value (`0`-`255`) |
| Bool4A | `0x4A` | flag | Unknown boolean |
| Bool47–Bool49 | `0x47`–`0x49` | flag | Unknown booleans |
| Bool4B–Bool4C | `0x4B`–`0x4C` | flag | Unknown booleans |
| Int4D–Int50 | `0x4D`–`0x50` | int (nullable) | Unknown integers |

"Flag" properties are boolean — presence of the property byte means `true`; no data follows.

## Runtime Shape Notes

`lr_load_mdb` keeps most material switches as compact byte fields:

- `0x2F` is a nested subtype byte. Subtypes `0x30` and `0x36` are bare flags; `0x31`-`0x35` and `0x37` carry an integral value that is narrowed to a byte at runtime.
- `0x38` carries two subtype bytes in the range `0x39`-`0x43`.
- `0x46`, `0x4D`, `0x4E`, `0x4F`, and `0x50` carry integral values that are narrowed to byte-sized runtime state.
- The shared material commit helper copies a compact material state into runtime fields: texture pointer, flag word, ambient/diffuse colors, and four byte-sized render-state selectors.
- The same helper rewrites alpha-related selectors when the texture record has native flag bit `0x20` and renderer context flags `0x80` or `0x100` are active.

Installed-corpus validation currently sees 2,420 materials across 208 MDB files, 2,971 bare material flag tokens, 45 `Property38` records, 149 `Alpha` records, and no shipped `Property2F` records. Shipped bare flags are currently limited to `0x2A`, `0x2B`, `0x2D`, `0x2E`, `0x45`, and `0x4A`. LibLR1 also preserves additional parser-supported fields, but keep render-state names conservative until visual/runtime behavior proves specific meanings.

Current unresolved/render-state tokens are `0x2B`, `0x2D`, `0x2E`, `0x38`, `0x3A`, `0x3F`, `0x41`, `0x45`, `0x47`-`0x50`, plus shipped raw flag `0x4A`. Token `0x46` is already identified as `Alpha` / material transparency and should not be counted as an MDB unknown.

Observed `Property38` subtype pairs:

| Pair | Count | Sample use |
|---|---:|---|
| `0x3F,0x3A` | 14 | turbo/emitter flame and flash materials |
| `0x3F,0x41` | 31 | beam/energy-style materials such as `magbeam` |

First-pass visual testing on `Property38` did not show a direct visual difference on the sampled effect path. Removing the block had no obvious effect; changing the second value to `0x3A` or changing the first value away from `0x3F` produced a performance hit without an obvious visible beam change. The Binary Editor "Blend Mode" hint remains a render-state hypothesis, not a LibLR1 field name. Trace the renderer/material consumer before promoting a stronger alias.

## Key Files

| File | Purpose |
|---|---|
| `LPIECELO.MDB` | Low-detail brick piece materials |
| `LPIECEHI.MDB` | High-detail brick piece materials |

Both must be edited together for consistent results.

## Read/Write Support

Full installed-corpus no-change round-trip. Validation covers 208 shipped `.MDB` files and 2,420 material entries.

Shipped files use compact color struct definitions in placements that are not represented by the decompressed material object model. LibLR1 preserves the original bytes for unchanged path-loaded files and falls back to semantic writing when fields are modified.

---

*[Back to Home](Home)*
