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

Runtime reader notes:

- `gcb_read_compact_vertex_table` reads top-level token `0x28` as compact 0x0e-byte vertex records with five 16-bit fixed values plus three byte attributes.
- The native loader also has a token `0x29` branch with `vertexRecordMode = 1`; that mode reads one extra byte attribute per compact vertex record. No shipped LibLR1-facing semantic name is promoted for that path in the current audit.
- Current evidence proves the compact record shape, but not whether the byte attributes are color, normal, selection, or another geometry basis. Keep `a`-`h` raw until renderer/preview behavior proves the field meanings.

## GCB_ModelSet

| Property | Hex | Type |
|---|---|---|
| Models | `0x2B` | `GCB_Model[]` (struct array) |
| Unknown 2D | `0x2D` | float |

`gcb_read_model_set_record` stores `Unknown 2D` at the native model-set record offset `+0x08`. First-pass visual testing changed `helmet2` from `0.015625` to `0.02` and found no obvious driver builder/editor difference. No runtime or visual consumer has been isolated, so `Unknown2D` remains raw.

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
