# RRB — NPC Path

AI opponent racing path using compact fixed-point encoding for dense node arrays.

## Top-Level Blocks

| Block ID | Hex | Type | Description |
|---|---|---|---|
| Nodes | `0x27` | `RRB_Node[]` | Path node array |
| Initial rotation | `0x28` | LRQuaternion | Initial path rotation. LibLR1 also keeps `Unknown28` as the raw token alias. |
| Initial position | `0x29` | LRVector3 | Initial path position. LibLR1 also keeps `Unknown29` as the raw token alias. |
| Unknown 2A | `0x2A` | LRVector3 | Unknown |
| Unknown 2B | `0x2B` | LRQuaternion | Unknown |
| Unknown 2C | `0x2C` | int | Unknown |
| First active node index | `0x2D` | int | Runtime uses this value while loading the node array. LibLR1 also keeps `Unknown2D` as the raw token alias. |

Runtime loader notes:

- `0x28` and `0x29` load the initial rotation and position, with mirror handling applied to Y and quaternion Y/W.
- `0x2A` and `0x2B` load a second vector/quaternion pair with the same mirror-axis handling, but current evidence does not prove final behavior names.
- `0x2D` is read before the node array and used by `rrb_read_record_array` to skip the leading node records and compact the remaining records down. LibLR1 exposes this as `FirstActiveNodeIndex`; Track Editor and LR1Tools consume that active slice for path display/export while preserving the raw node array in LibLR1. Track Editor list rows show both active path point indexes and their native node indexes.
- `0x2C` is copied to runtime state `+0x40`; shipped values are always multiples of 32, but no consumer was identified in the current Ghidra pass.

## RRB_Node

Uses fixed-point types for compact storage:

| Field | Type | Description |
|---|---|---|
| DeltaX | Fract16Bit | X position delta (÷256) |
| DeltaY | Fract16Bit | Y position delta (÷256) |
| DeltaZ | Fract8Bit | Z position delta (÷16) |
| RotX | Fract8Bit | Quaternion X (÷16) |
| RotY | Fract8Bit | Quaternion Y (÷16) |
| RotZ | Fract8Bit | Quaternion Z (÷16) |
| RotW | Fract8Bit | Quaternion W (÷16) |
| Fract1 | Fract8Bit | Unknown |
| Fract2 | Fract8Bit | Unknown |
| UnknownTiming | byte | Timing/speed? |

Each node is 10 values: 2×Fract16 + 7×Fract8 + 1×byte = very compact per-frame path data. Shipped files store the node table as a compact struct array with struct id `0x17`.

## File Naming Convention

Each track folder contains a set of RRB files following this pattern:

```
R{0-5}_{F,M,S}_{0-N}.RRB
```

| Segment | Values | Meaning |
|---|---|---|
| `R0` | demo racer | Attract-mode demo AI. Exists **only** on the 4 c0 demo-eligible tracks: RACEC0R1, RACEC0R2, RACEC0R3, RACEC1R0. Always F-tier. Demo loads 6 RRBs (R0+R1-R5); normal play loads 5 (R1-R5). |
| `R1`–`R5` | 5 AI slots | Computer racer slots for normal races. |
| `{tier}` | `F`, `M`, `S` | Speed tier: Fast, Medium, Slow. |
| `{variant}` | `0`–`N` | Variant index within the tier (most tracks 0–2; some R3_M entries reach index 3). |

### Confirmed Slot/Tier Assignments

Derived from an earlier full inventory of RRB files across all 14 race folders:

| Slot | Tier | Exceptions |
|---|---|---|
| R0 | always F | Demo-only; only on 4 c0 tracks |
| R1 | always F | None (39/39) |
| R2 | always M | None (39/39) |
| R3 | M-dominant | S on 5 tracks (35 M, 8 S of 43) |
| R4 | S-dominant | M on 7 tracks (32 S, 7 M of 39) |
| R5 | S-dominant | R5_F_0 on RACEC2R0; R5_M_0 on RACEC2R3 (38 S, 2 other of 40) |

R3_M reaches variant index 3 on RACEC0R0, RACEC1R1, and RACEC2R1.

## Per-Race Selection

At race init, one variant is selected randomly per occupied slot. Normal races use R1–R5 (5 files); attract-mode demo uses R0+R1–R5 (6 files). The random selection is per-slot, not across all files — each racer always gets a path of the appropriate tier for their slot.

## Read/Write Support

Read/write support is byte-identical for all 208 installed `.RRB` fixtures, covering 205139 path nodes. Focused validation asserts `FirstActiveNodeIndex` over all 208 shipped records and requires the value to stay inside the loaded node array. The writer preserves shipped property order, compressed quaternion payloads, and compact node struct arrays.

---

*[Back to Home](Home)*
