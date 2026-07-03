# IDB — 2D Image List

Named image metadata used by menu and HUD resources. The bitmap payloads live in `.BMP` files; IDB records describe render flags and optional key colors.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Images | `0x27` | `Dict<string, IDB_Image>` |

## IDB_Image Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Transparent | `0x29` | flag | Enables transparent rendering |
| Color | `0x2B` | int x 3 | RGB key/color values |

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 23 shipped `.IDB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when image fields are modified.

---

*[Back to Home](Home)*
