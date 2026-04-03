# BDB — Bounding Data

Bounding box and spatial partitioning data. Referenced by WDB for BDB models.

## Top-Level Blocks

| Block ID | Hex | Type |
|---|---|---|
| Unknown 27 | `0x27` | `BDB_Unknown27[]` (polymorphic) |
| Bounding Boxes | `0x2A` | `BDB_BoundingBox[]` |
| Unknown 2B | `0x2B` | `int[]` |

## BDB_Unknown27 (Polymorphic)

| Type Byte | Class | Fields |
|---|---|---|
| `0x28` | BDB_Unknown28 | 3 ints + 4 floats |
| `0x29` | BDB_Unknown29 | 3 ushorts + 3 Fract16Bit |

## BDB_BoundingBox

| Field | Type | Description |
|---|---|---|
| MinPoint | LRVector3 | AABB minimum corner |
| MaxPoint | LRVector3 | AABB maximum corner |

## Read/Write Support

Read + partial write (BoundingBox has Write).

---

*[Back to Home](Home)*
