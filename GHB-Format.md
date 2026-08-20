# GHB — Ghost Path

Time-trial ghost path data. Similar to RRB but with initial state and slightly different node layout.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Ghost Path | `0x2C` | `GHB_GhostPath` (struct) |

## GHB_GhostPath Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Nodes | `0x27` | `GHB_Node[]` | Path node array |
| Initial Position | `0x28` | LRVector3 | Starting position |
| Initial Rotation | `0x29` | LRQuaternion | Starting rotation |
| Unknown 2A | `0x2A` | int[3] | Unknown |
| Unknown 2B | `0x2B` | int | Unknown |

These residual metadata fields should be cross-checked with RRB `0x2A` / `0x2B` because both families sit near pathing/playback setup. Current evidence does not prove ghost timing, AI behavior, or validation semantics.

## GHB_Node

| Field | Type | Description |
|---|---|---|
| px, py, pz | Fract16Bit | Position deltas (÷256) |
| rx, ry, rz, rw | Fract8Bit | Quaternion rotation (÷16) |

7 values per node: 3×Fract16 + 4×Fract8.

## Encoding Note

Installed `.GHB` files store `Initial Rotation` as an inline compressed array of 4 floats and store the node payload as a compact token struct array: struct `0x17` with 3 `Fract16` values followed by 4 `Fract8` values. LibLR1 writes this shipped layout so unmodified files round-trip byte-identically instead of expanding the decompressed token stream.

## Read/Write Support

Read/write. Verified by the LibLR1 `--track-formats` tester across all 12 installed `.GHB` files: 5375 ghost-path nodes round-trip byte-identically.

---

*[Back to Home](Home)*
