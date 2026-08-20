# RRB — NPC Path

AI opponent racing path using compact fixed-point encoding for dense node arrays.

## Top-Level Blocks

| Block ID | Hex | Type | Description |
|---|---|---|---|
| Path points | `0x27` | `RRB_Node[]` | `PathPoints` |
| Start rotation | `0x28` | LRQuaternion | `StartRotation` |
| Start position | `0x29` | LRVector3 | `StartPosition` |
| Loop position | `0x2A` | LRVector3 | `LoopPosition` |
| Loop rotation | `0x2B` | LRQuaternion | `LoopRotation` |
| Loop time | `0x2C` | int | `LoopTime` |
| Loop point index | `0x2D` | int | `LoopPointIndex` in matched 1999 source; also exposed as `FirstActiveNodeIndex` for the verified 2001 loader interpretation. |

Runtime loader notes:

- `0x28` and `0x29` load the initial rotation and position, with mirror handling applied to Y and quaternion Y/W.
- `0x2A`, `0x2B`, and `0x2C` are named `LoopPosition`, `LoopRotation`, and `LoopTime` by the matched source. Mirrored loading applies the same coordinate conversion to the loop transform.
- `0x2D` is `LoopPointIndex` in the matched 1999 declarations. Direct 2001 evidence also shows the loader using it to skip leading records and compact the active slice, so LibLR1 retains `FirstActiveNodeIndex` as a version-specific interpretation rather than flattening that delta into the 1999 name.
- Node-tail `Fract1`, `Fract2`, and `UnknownTiming` remain unresolved.

The former `Nodes`, `InitialRotation`, `InitialPosition`, and `UnknownXX` properties remain for downstream compatibility but are marked `[Obsolete]`.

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

The ten-corpus matrix discovered, parsed, wrote, and byte-identically reproduced 1,058 RRB files with zero failures. The writer preserves shipped property order, compressed quaternion payloads, and compact node struct arrays.

---

*[Back to Home](Home)*
