# FDB — Font Database

Named font definitions used by menu and HUD text rendering.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Fonts | `0x27` | `Dict<string, FDB_Font>` |

## FDB_Font Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Flags | `0x28` | flag | Font-level flags; semantics still unclear |
| Color | `0x2A` | int × 3 | RGB color |
| Characters | `0x2B` | heterogeneous array | Character order / glyph map; may contain strings, ints, and nested arrays |
| Spacing | `0x2C` | int | Per-font layout adjustment; likely character spacing or advance modifier |

## Observed Spacing Patterns

From the installed localized fonts:

- `GFONTS.FDB` values range from `-2` to `1`
- `LEGOFNTS.FDB` values are `-1` or `0`

The small signed range and per-font nature confirm this is a layout tweak rather than an arbitrary identifier.

## Notes

- `0x2A` is already known and should not be treated as a generic unknown field.
- The `Characters` payload is not always flat; some fonts use nested list items.
- `legofnts.fdf` in `RAB` is a logical ref that resolves to localized `LEGOFNTS.FDB` files on disk.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 22 shipped `.FDB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when font fields are modified. The semantic writer supports nested character-list items.

---

*[Back to Home](Home)*
