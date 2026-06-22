# CPB — Checkpoint Layout

Array of track checkpoints. Each checkpoint carries a surface-plane direction, timing parameters, and a world-space position.

## Top-Level Block

| Block ID | Hex | Type | Field |
|---|---|---|---|
| Checkpoints | `0x27` | `CPB_Checkpoint[]` (struct array) | `Checkpoints` |

## CPB_Checkpoint Properties

| Property | Hex | Type | Field | Description |
|---|---|---|---|---|
| Direction | `0x28` | `CPB_Checkpoint_Direction` | `Direction` | Checkpoint plane (normal vector + scalar) |
| Timing | `0x29` | `CPB_Checkpoint_Timing` | `Timing` | 4 timing integers |
| Location | `0x2A` | LRVector3 | `Location` | World-space position of the checkpoint |

## Sub-Types

### CPB_Checkpoint_Direction

Represents the checkpoint plane. The first three floats form the surface normal; the fourth is an opaque scalar whose semantics are unresolved (likely a plane-equation D offset or width parameter).

| Field | Type | Description |
|---|---|---|
| `Normal` | LRVector3 | Surface normal (x, y, z) |
| `VarD` | float | 4th scalar; name matches ben221199 reference; semantics unresolved |

### CPB_Checkpoint_Timing

Four signed integers. Purpose is unresolved; likely encodes per-checkpoint timing, lap counter logic, or sequence parameters.

| Field | Type |
|---|---|
| `VarA` | int |
| `VarB` | int |
| `VarC` | int |
| `VarD` | int |

## Read/Write Support

Read only.

---

*[Back to Home](Home)*
