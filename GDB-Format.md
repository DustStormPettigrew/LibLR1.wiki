# GDB — 3D Model

Mesh geometry format. Marked as "VERY WORK IN PROGRESS" in source.

## Top-Level Blocks

| Block ID | Hex | Type | Description |
|---|---|---|---|
| Materials | `0x27` | `string[]` | Material name array |
| Vertex (Normal) | `0x29` | `GDB_Vertex_Normal[]` | Vertices with normals |
| Vertex (Colored) | `0x2A` | `GDB_Vertex_Color[]` | Vertices with vertex colors |
| Indices | `0x2D` | `GDB_Polygon[]` | Triangle index list |
| Indices Meta | `0x2E` | `GDB_Meta[]` | Material assignment and mesh partitioning |
| Scale | `0x33` | `float` | Model scale factor (default 1.0, only written if ≠ 1) |

## Vertex Types

A GDB file contains **either** normal vertices or colored vertices (or both, though typically one).

### GDB_Vertex_Normal

| Field | Type | Description |
|---|---|---|
| Position | LRVector3 | World-space position |
| TexCoords | LRVector2 | UV texture coordinates |
| Normal | LRVector3 | Surface normal vector |

### GDB_Vertex_Color

| Field | Type | Description |
|---|---|---|
| Position | LRVector3 | World-space position |
| TexCoords | LRVector2 | UV texture coordinates |
| Color | LRColor | Per-vertex RGBA color |

## GDB_Polygon

| Field | Type | Description |
|---|---|---|
| V0 | byte | Vertex index 0 |
| V1 | byte | Vertex index 1 |
| V2 | byte | Vertex index 2 |

> Note: Vertex indices are `byte` (0–255), limiting a single mesh partition to 256 vertices. Larger meshes use the Meta system to define multiple partitions.

## GDB_Meta (Polymorphic)

The meta array contains interleaved entries of different types, identified by a leading type byte:

| Type Byte | Class | Fields |
|---|---|---|
| `0x27` | GDB_Meta_Material | `MaterialId` (ushort) — index into the Materials array |
| `0x2D` | GDB_Meta_Indices | `Offset` (ushort), `Length` (ushort) — polygon range |
| `0x2F` | GDB_Meta_2F | `Value` (int) — unresolved extra index-meta marker |
| `0x30` | GDB_Meta_30 | none — unresolved extra index-meta flag |
| `0x31` | GDB_Meta_Vertices | `VertexIndexOffset` / raw `UnknownByte` (byte), `Offset` (ushort), `Length` (ushort) — vertex index base and range |
| `0x32` | GDB_Meta_Bone | `BoneId` (ushort) — skeleton bone reference |

The meta entries define how the flat vertex/polygon arrays are partitioned into sub-meshes, each with its own material, vertex range, and polygon range.

`GDB_Meta_Vertices.VertexIndexOffset` is a non-breaking alias over the raw `UnknownByte` field. LR1Tools and Track Editor use this value while reconstructing mesh segments by subtracting it from encoded polygon vertex indices before applying the vertex-range `Offset`. The alias describes current LibLR1/tooling structural behavior.

Installed-corpus validation currently sees 7,915 vertex-meta records and zero shipped `GDB_Meta_2F` or `GDB_Meta_30` records across 812 GDB files. LibLR1 supports meta `0x2F` and `0x30`, but they are unobserved in shipped files; keep them as structural tokens until a synthetic fixture or non-installed sample proves payload behavior.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 812 shipped `.GDB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when model fields are modified.

---

*[Back to Home](Home)*
