# GCB — Unknown (Geometry Collision?)

Contains compact vertex data and named model sets with polygon arrays. Purpose unknown but structure suggests collision or LOD geometry.

## Top-Level Blocks

| Block ID | Hex | Type |
|---|---|---|
| Vertices | `0x28` | `GCB_Vertex[]` |
| Model Sets | `0x2C` | `Dict<string, GCB_ModelSet>` |

## GCB_Vertex

Uses fixed-point types for very compact storage:

| Field | Type |
|---|---|
| a–e | Fract16Bit × 5 |
| f–h | Fract8Bit × 3 |

## GCB_ModelSet

| Property | Hex | Type |
|---|---|---|
| Models | `0x2B` | `GCB_Model[]` (struct array) |
| Unknown 2D | `0x2D` | float |

## GCB_Model

| Property | Hex | Type |
|---|---|---|
| Name | `0x27` | string |
| Polygons | `0x2A` | `GCB_Polygon[]` — 3 int (integral) vertex indices |

## Read/Write Support

Read/write. Path-loaded files preserve original bytes on no-change save; edited files use the LibLR1 semantic writer.

Installed validation: `--small-family-formats` covers both shipped GCB files, 7659 vertices, and 109 model sets.

---

*[Back to Home](Home)*
