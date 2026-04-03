# CPB — Checkpoint Layout

Array of checkpoints with direction, timing, and location data.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Checkpoints | `0x27` | `CPB_Checkpoint[]` (struct array) |

## CPB_Checkpoint Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Direction | `0x28` | CPB_Checkpoint_Normal | Normal vector + unknown float |
| Timing | `0x29` | CPB_Checkpoint_Timing | 4 unknown ints |
| Location | `0x2A` | LRVector3 | World position |

## Sub-Types

**CPB_Checkpoint_Normal:** LRVector3 (normal) + float (unknown)

**CPB_Checkpoint_Timing:** 4 × int (all unknown purpose)

## Read/Write Support

Read only.

---

*[Back to Home](Home)*
