# CSET

Each `*_CSET.LEB` is one `CarPartSet::Entry` document.

| Token | Source name | Payload |
|---:|---|---|
| `0x2E` | `pieceType` | Integer used by `CarPartSet::FindEntry` |
| `0x30` | `choices` | Counted sequence of `(pieceName, colorName)` records |
| `0x31` | `name` | Entry name stored in the runtime's eight-byte field |

The loader accepts these properties in any order. The `choices` count is the number of pairs; it is not an even-length string count. LibLR1 preserves explicit presence and loaded property order.

For every choice, the runtime resolves the piece name through the active `LegoPieceLibrary` and the color name through the active `LegoColorTable`. Missing pieces become piece type zero. Missing colors become byte index `255`. Use `LEBCarPartSetEntry.ResolveChoices` to validate the same outcome before saving a mod.

Token `0x2E` is source-canonically `PieceType`. The previous `SetTag` name remains an obsolete compatibility alias. It must not be inferred from the entry's ordinal position in `CRSTMGR.LEB`.

Repeated piece names with different colors are ordinary distinct choices. This is the mechanism used to expose additional piece/color combinations, provided both names resolve in their respective source tables and the color also has a matching material.

---

*[Back to LEB](LEB-Format)*
