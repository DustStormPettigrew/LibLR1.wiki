# BMP, TDB, and MDB Transparency Relationship

Practical note on where texture transparency behavior lives across the `BMP`, `TDB`, and `MDB` formats as currently understood in the LibLR1 toolchain.

## Short Version

- `BMP` stores the image pixels.
- `TDB` stores the per-texture transparent color key.
- `MDB` stores the per-material alpha/opacity value.

## What Lives Where

### BMP

`BMP` stores the decoded image data.

- It may be palettized or direct RGB.
- The current `LibLR1` parser does not expose a dedicated alpha channel or transparency flag.
- Transparency is therefore not currently modeled as intrinsic `BMP` metadata in LibLR1.

### TDB

`TDB` stores texture-level metadata.

- `0x2A` / `IsBitmap` marks the texture as bitmap-backed.
- `0x2C` / `ChromaKey` is the important transparency-related field.
- `ChromaKey` is an RGB color, not RGBA.

In practice, `TDB.ChromaKey` is the RGB color to treat as transparent (punch-through / color-key).

### MDB

`MDB` stores material-level rendering metadata.

- `0x2C` links the material to a texture name in `TDB`.
- `0x46` / `Alpha` is the overall alpha value for the material.

This is separate from the `TDB` color key.

## Practical Interpretation

When a texture appears transparent in downstream tools, the current working model is:

1. `BMP` provides the pixels.
2. `TDB.ChromaKey` provides the RGB color to treat as transparent.
3. `MDB.Alpha` provides whole-material opacity.

So the transparency split is:

- `TDB.ChromaKey` — punch-through / color-key transparency
- `MDB.Alpha` — whole-material alpha

## Scope Note

This page documents the current format relationship as used by the LibLR1-based toolchain. It does **not** mean the `BMP` format itself has been proven incapable of carrying transparency semantics in every historical usage, only that the current LibLR1 parser and consuming tools do not model it that way.

## Related Pages

- [BMP](BMP-Format)
- [TDB](TDB-Format)
- [MDB](MDB-Format)

---

*[Back to Home](Home)*
