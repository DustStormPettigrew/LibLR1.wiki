# PWB — Powerup Layout

Power brick placement on tracks. Two brick types: colored and white.

## Top-Level Blocks

| Block ID | Hex | Type |
|---|---|---|
| Color Bricks | `0x27` | `PWB_ColorBrick[]` (struct list) |
| White Bricks | `0x2F` | `PWB_WhiteBrick[]` (struct list) |

## PWB_ColorBrick Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Position | `0x28` | LRVector3 | World position |
| Color | `0x2A`–`0x2D` | flag byte | Red=`0x2A`, Yellow=`0x2B`, Blue=`0x2C`, Green=`0x2D` |

The color is stored as the property byte itself — no data follows it.

## PWB_WhiteBrick Properties

| Property | Hex | Type |
|---|---|---|
| Position | `0x28` | LRVector3 |

## Encoding Note

Installed `.PWB` files use a compact token struct definition for the shared position payload. The definition is emitted once before the first colored or white brick record, then both brick blocks use compact raw-vector records. LibLR1 writes this compact layout so unmodified files round-trip byte-identically instead of expanding the decompressed token stream.

## Read/Write Support

Read/write. Verified by the LibLR1 `--track-formats` tester across all 26 installed `.PWB` files: 419 colored-brick records and 260 white-brick records round-trip byte-identically.

---

*[Back to Home](Home)*
