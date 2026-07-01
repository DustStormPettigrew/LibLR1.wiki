# TMB - Track Material Physics

Track material physics sidecar referenced from RAB `TrackMaterial` strings such as `racec0r0.tmt`, which resolve to `.TMB` files on disk.

## Top-Level Blocks

| Block ID | Hex | Type | Description |
|---|---|---|---|
| Materials | `0x27` | `Dict<string, TMB_Material>` | Named material records |

## Material Properties

The parser preserves property order and original integer token widths. Semantic names are still pending runtime comparison, so current names stay token-based.

| Property | Hex | Type |
|---|---|---|
| Property28 | `0x28` | int |
| Property29 | `0x29` | int |
| Property2A | `0x2A` | int |
| Property2B | `0x2B` | int |
| Property2C | `0x2C` | LRVector3 |
| Property2D | `0x2D` | LRVector3 |
| Property2E | `0x2E` | int |
| Property2F | `0x2F` | int |
| Property30 | `0x30` | int |
| Property31 | `0x31` | string |
| Property32 | `0x32` | float |
| Property33 | `0x33` | float |
| Property34 | `0x34` | float |
| Property35 | `0x35` | float |
| Property36 | `0x36` | float |
| Flag37 | `0x37` | flag |
| Flag38 | `0x38` | flag |
| Flag39 | `0x39` | flag |

## Read/Write Support

Read/write. Verified by the LibLR1 tester across all 14 installed `.TMB` files.

---

*[Back to Home](Home)*
