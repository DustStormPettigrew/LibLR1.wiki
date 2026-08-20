# LEB - LEGO builder documents

The `.LEB` suffix is shared by four document shapes consumed by three 1999 runtime loaders. LibLR1 dispatches them through `LEB.Kind` and exposes source-shaped documents instead of one flat union.

| Files | LibLR1 document | 1999 loader |
|---|---|---|
| `LPIECEHI.LEB`, `LPIECELO.LEB` | `LEBPieceLibrary` | `LegoPieceLibrary::Load` |
| `L_COLORS.LEB` | `LEBColorTable` | `LegoColorTable::LoadColors` |
| `CRSTMGR.LEB` | `LEBCarPartSetManifest` | `CarPartSet::Load` |
| `*_CSET.LEB` | `LEBCarPartSetEntry` | `CarPartSet::Entry::Load` |

The old flat properties remain as obsolete compatibility aliases. Their former names were not source-accurate.

## Source token map

| Token | Source name | Document | Payload |
|---:|---|---|---|
| `0x27` | `pieces` | Piece library | Counted records: name, piece type, shape-data offset, index-command count, index offset |
| `0x28` | `indices` | Piece library | Counted integers, narrowed to `uint16` at runtime |
| `0x29` | `positions` | Piece library | Counted XYZ integer triples, narrowed to signed 16-bit |
| `0x2A` | `normals` | Piece library | Counted XYZ integer triples, narrowed to bytes |
| `0x2B` | `textureCoordinates` | Piece library | Counted UV integer pairs, narrowed to signed 16-bit |
| `0x2C` | `shapes` | Piece library | Counted integer pairs, narrowed to `ShapeCell` bytes |
| `0x2D` | `colors` | Color table | Ordered color-name strings |
| `0x2E` | `pieceType` | Car-part entry | Integer identity used by `CarPartSet::FindEntry` |
| `0x2F` | `parts` | Manifest | Ordered CSET filenames |
| `0x30` | `choices` | Car-part entry | Counted records, each containing one piece name and one color name |
| `0x31` | `name` | Car-part entry | Entry resource name |

The count on `choices` is the number of pairs, not the number of strings. Compact binary files consequently encode twice as many string elements as the declared choice count.

## Runtime resolution

Loading a CSET does not retain the two strings directly. For every choice, the runtime:

1. finds the piece name through `LegoPieceLibrary::FindPieceRecordByName`;
2. stores that record's 16-bit piece type, or zero if the name is absent;
3. finds the color name through `LegoColorTable::FindColorRecordIndexByName`;
4. stores the resulting index as a byte, making a missing color become `255`.

`LEBCarPartSetEntry.ResolveChoices` mirrors this resolution so tools can reject choices that would silently degrade in the game.

Color records retain their original disk/material index even though the runtime sorts the records by name for lookup. The material lookup is rebuilt by matching each color name against the loaded material library. Adding a string to `L_COLORS.LEB` therefore does not by itself create a renderable color; a matching material entry must also exist.

## Evidence level

`LegoColorTable::LoadColors`, `CarPartSet::Load`, and `CarPartSet::Entry::Load` are instruction-matched. `LegoPieceLibrary::ReadBracketedCountAndLeftCurly`, its token declarations, and its runtime consumers are matched, while the complete `LegoPieceLibrary::Load` function is currently 95.38% similar. The piece-library grammar is corroborated by those matched portions, the portable source, and every installed corpus file, but the complete loader should not be described as fully instruction-matched.

LibLR1 preserves the on-disk integers and exposes `Runtime*` projections for the loader's narrowing. Unchanged path-loaded files retain their original bytes. Semantic edits use the source-valid document grammar and preserve observed section/property order.

See [LPIECEHI / LPIECELO](LPIECE-Format), [L_COLORS.LEB](LCOLORS-Format), [CSET](CSET-Format), and [CRSTMGR.LEB](CRSTMGR-Format).

---

*[Back to Home](Home)*
