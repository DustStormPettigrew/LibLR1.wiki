# SKB — Skybox Gradient

Defines sky color gradients for track environments. Supports multiple named gradient sets.

## Top-Level Blocks

| Block ID | Hex | Type | Description |
|---|---|---|---|
| Gradient Sets | `0x2C` | `Dict<string, SKB_Gradient>[]` | Array of named gradient dictionaries |
| Preferred Set | `0x2D` | string | Name of the default gradient set |
| Horizon Offset | `0x2E` | float (nullable) | Exposed as `HorizonOffset`; raw `UnknownFloat` remains available. Runtime loader stores this top-level SKB float at sky-material state `+0xAC`. |

## SKB_Gradient Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Unknown Int | `0x28` | int (nullable) | Unknown |
| Color 1 | `0x29` | LRColor (RGB, no alpha) | Top/horizon color |
| Color 2 | `0x2A` | LRColor (RGB, no alpha) | Middle color |
| Color 3 | `0x2B` | LRColor (RGB, no alpha) | Bottom color |

## Notes

The gradient set array uses a custom nested parsing pattern (not the standard `ReadDictionaryBlock`), making this one of the more complex formats structurally.
Track Editor previews `HorizonOffset` by shifting the middle gradient band in its generated skybox mesh; this is editor preview behavior, not a full renderer reconstruction.

## Read/Write Support

Read/write. Path-loaded files preserve original bytes on no-change save; edited files use the LibLR1 semantic writer.

Installed validation: `--small-family-formats` covers all 14 shipped SKB files, 16 gradient sets, 16 gradients, and 4 `HorizonOffset` values.

---

*[Back to Home](Home)*
