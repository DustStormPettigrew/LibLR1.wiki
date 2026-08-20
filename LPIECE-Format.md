# LPIECEHI / LPIECELO

`MENUDATA\PIECEDB\LPIECEHI.LEB` and `LPIECELO.LEB` are high- and low-detail `LegoPieceLibrary` documents. Their section grammar is defined in `legopiecelibrary.h` and consumed by `LegoPieceLibrary::Load`.

## Piece record

Every `pieces` (`0x27`) record contains:

| LibLR1 field | Runtime field | Meaning |
|---|---|---|
| `Name` | `m_name[9]` | Case-insensitive lookup name; the loader retains at most eight characters |
| `PieceType` | `m_pieceType` | On-disk integer narrowed to `uint16` |
| `ShapeDataOffset` | `m_shapeData` | Index into the `shapes` array |
| `IndexCommandCount` | `m_indexCommandCount` | On-disk integer narrowed to `uint16` |
| `IndexOffset` | `m_indexOffset` | Index into the `indices` array |

The earlier `Token`/`BrickId`, `VertexCount`, `FaceCount`, and `GeometryOffset` labels were compatibility interpretations, not the names used by the loader. They remain obsolete aliases in `LPieceEntry`.

After loading, the runtime sorts records by piece type and index-command count, then assigns variant indices to records sharing a piece type. `FindPieceRecord(pieceType, variant)` uses that sorted table; `FindPieceRecordByName` performs a case-insensitive name scan.

## Geometry sections

| Token | Source field | Runtime representation | Scale/use |
|---:|---|---|---|
| `0x28` | indices | `uint16[]` | Index-command stream |
| `0x29` | positions | signed 16-bit XYZ | Divided by 256 when exposed as floats |
| `0x2A` | normals | byte XYZ | Returned as packed normal bytes |
| `0x2B` | texture coordinates | signed 16-bit UV | Divided by 1024 when exposed as floats |
| `0x2C` | shapes | byte pairs | Shape header/cell data used for width, height, occupancy, and volume |

A shape begins with a width/height cell. It is followed by `width * height` cells and a trailing 16-bit part type. The first byte's high bit marks an occupied cell; the low six bits of the pair describe upper and lower heights.

The stock corpus contains 161 piece records in each file, but the matched loader allocates the declared count dynamically. LibLR1 therefore does not enforce 161 as a format limit.

---

*[Back to LEB](LEB-Format)*
