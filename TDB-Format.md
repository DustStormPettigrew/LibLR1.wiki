# TDB — Texture List

Named texture definitions with rendering flags. Stored as a dictionary of `TDB_Texture` entries, keyed by texture name.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Textures | `0x27` | `Dict<string, TDB_Texture>` |

## TDB_Texture Properties

| Property | Hex | Field | Type | Description |
|---|---|---|---|---|
| FlipVertical | `0x28` | `FlipVertical` | flag | Flip the texture image vertically |
| Unknown 29 | `0x29` | `HasUnknown29` + `Unknown29` | flag + int | LibLR1-supported from reference comparison; unobserved in shipped files |
| IsBitmap | `0x2A` | `IsBitmap` | flag | Texture references a BMP file (vs. TGA) |
| IsTga | `0x2B` | `IsTga` | flag | Texture references a TGA file |
| ChromaKey | `0x2C` | `HasChromaKey` + `ChromaKey` | flag + LRColor (RGB, no alpha) | Color to treat as transparent (punch-through / color-key) |
| Bool2D | `0x2D` | `Bool2D` | flag | Unknown flag |
| Unknown 2E | `0x2E` | `Unknown2E` | flag | LibLR1-supported from reference comparison; unobserved in shipped files |

All properties are optional. Flags are emitted as a bare token byte with no value; `0x29` emits a token followed by one int.

## Transparency

`TDB.ChromaKey` (property `0x2C`) is the RGB color treated as transparent when rendering the texture. See [BMP, TDB, and MDB Transparency Relationship](BMP-TDB-MDB-Transparency) for how this interacts with `MDB.Alpha`.

## Read/Write Support

Full installed-corpus round-trip. Validation covers 162 shipped `.TDB` files and 1,271 texture entries.

Shipped files use compact token compression for chroma keys: `0x2C` RGB payloads are emitted through a per-file struct token (`0x17`) with three raw Int32 components. LibLR1 preserves that compact layout for no-change writes.

---

*[Back to Home](Home)*
