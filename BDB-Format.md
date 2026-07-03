# BDB — Bounding Data

Spatial partitioning data (BSP-style visibility tree) and bounding boxes. Referenced by WDB for BDB model entries.

## Top-Level Blocks

| Block ID | Hex | Type | Field |
|---|---|---|---|
| Tree | `0x27` | `BDB_TreeNode[]` (polymorphic) | `Tree` |
| Bounding Boxes | `0x2A` | `BDB_BoundingBox[]` | `BoundingBoxes` |
| Visible Regions | `0x2B` | `int[]` | `VisibleRegions` |

## BDB_TreeNode (Abstract, Polymorphic)

Each node in the tree array is prefixed by a type byte:

| Type Byte | Class | Description |
|---|---|---|
| `0x28` | `BDB_TreeParent` | Interior node with child pointers and splitting selector |
| `0x29` | `BDB_TreeLeaf` | Leaf node referencing a range in `VisibleRegions` |

### BDB_TreeParent Fields

| Field | Type | Description |
|---|---|---|
| `Parent` | int | Index of parent node (−1 = root) |
| `Child1` | int | Index of first child node |
| `Child2` | int | Index of second child node |
| `SelectorX` | float | Splitting plane normal X |
| `SelectorY` | float | Splitting plane normal Y |
| `SelectorZ` | float | Splitting plane normal Z |
| `SelectorValue` | float | Splitting plane D offset |

### BDB_TreeLeaf Fields

| Field | Type | Description |
|---|---|---|
| `Parent` | ushort | Index of parent node |
| `GraphOffset` | ushort | Start index into `VisibleRegions` |
| `GraphLength` | ushort | Count of entries in `VisibleRegions` |
| `CarInRegion` | Fract16Bit | Signed fractional value; exact semantics unresolved |
| `VisibleRegionOffset` | Fract16Bit | Signed fractional value; exact semantics unresolved |
| `VisibleRegionLength` | Fract16Bit | Signed fractional value; exact semantics unresolved |

## BDB_BoundingBox Fields

| Field | Type | Description |
|---|---|---|
| `MinPoint` | LRVector3 | AABB minimum corner |
| `MaxPoint` | LRVector3 | AABB maximum corner |

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 14 shipped `.BDB` files. LibLR1 now writes tree nodes, bounding boxes, and visible regions, and preserves original bytes for unchanged path-loaded files.

---

*[Back to Home](Home)*
