# SPB — Start Positions

Start position sidecar referenced from RAB `StartPosFile` strings such as `startpos.sps`, which resolve to installed `.SPB` files.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Start Positions | `0x27` | indexed `SPB_StartPosition` records |

Each record is keyed by an integer racer/start-slot index.

## SPB_StartPosition

| Property | Hex | Type |
|---|---|---|
| Position | `0x28` | `LRVector3` |
| Orientation | `0x29` | 6 floats |

## Encoding Note

Installed `.SPB` files use compact token struct definitions for the position and orientation payloads. LibLR1 writes this compact layout so unmodified files round-trip byte-identically instead of expanding the decompressed token stream.

## Read/Write Support

Read/write. Verified by the LibLR1 `--track-formats` tester across all 14 installed `.SPB` files: 79 start-position records round-trip byte-identically.

---

*[Back to Home](Home)*
