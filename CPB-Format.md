# CPB — Checkpoint Binary

Race-track checkpoint graph. Each track ships one `RACE.CPB` file under `GAMEDATA/RACE*/`.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Checkpoint Array | `0x27` | `CPB_Checkpoint[]` |

## CPB_Checkpoint Properties

| Property | Hex | Type | Field | Notes |
|---|---|---|---|---|
| Direction | `0x28` | `CPB_Checkpoint_Direction` | `Direction` | Checkpoint plane (normal vector + offset) |
| NextLinks | `0x29` | `CPB_Checkpoint_NextLinks` | `NextLinks` | Indices of next checkpoints in main and alternate traversal paths |
| Location | `0x2A` | `LRVector3` | `Location` | World-space position near the checkpoint plane |

## CPB_Checkpoint_Direction

| Field | Type | Notes |
|---|---|---|
| `Normal` | LRVector3 | Surface normal, unit length |
| `PlaneOffset` | float | Plane equation `D` constant; `Normal · P + PlaneOffset ≈ 0` defines the checkpoint plane. Range observed: -779 to +813. |

## CPB_Checkpoint_NextLinks

Stored as 4 ints in the file; engine truncates each to byte at runtime (Ghidra-confirmed in `cpb_record_read` at `0x00403510`). Effective range 0–255 per field; `255` is the sentinel for "no link."

| Field | Type | Notes |
|---|---|---|
| NextPrimary | int | Index of next checkpoint in main race traversal. Value `0` typically closes the loop (back to the start record). |
| NextAlternate1 | int | Optional alternate-path next index. `255` = no alternate. Present in 16 of 713 shipped records, at known branch/shortcut points (e.g., RACEC0R2 windmill shortcut). |
| NextAlternate2 | int | Second optional alternate-path next index. `255` = no alternate. Present in only 1 of 713 records (a single checkpoint with two alternate exits). |
| UnusedNextLink | int | Reserved slot. Present in all 713 shipped records; always `255` (sentinel). Engine reads the byte at runtime but no consumer of that byte position has been identified. |

## Runtime Notes

- Each runtime checkpoint record is 0x24 bytes; max 254 entries per `LR_CheckpointArray`.
- `Y` axis components of `Normal` and `Location` are negated at load time when the loader's mirror flag is set (`cpb_load_checkpoints` `param_2 != 0`). Same Y-flip mechanism observed in `trb_load`.
- The graph forms a directed cyclic structure: the primary loop closes back on the start record via `NextPrimary = 0`. Branch records merge back into the main path at specific shared indices.
- The runtime `LR_CheckpointTrigger[+0x20]` type field (0=exit, 1=start/finish, 2=intermediate) is **not** derived from CPB. Its source is a separate construction step not yet identified.
- `UnusedNextLink` distribution confirmed: 713 / 713 records carry the property and 713 / 713 hold the value `255`. By contrast `NextAlternate1` carries a non-sentinel value in 16 / 713 records and `NextAlternate2` in 1 / 713 — both functional but rarely exercised; `UnusedNextLink` is never exercised in shipped data.

## Encoding Note

Installed `.CPB` files store each checkpoint record in the order `Direction`, `Location`, then `NextLinks`. `Direction` is encoded as an inline compressed array of 4 floats (`Normal.X/Y/Z`, `PlaneOffset`), `Location` is encoded as a normal `LRVector3`, and `NextLinks` is encoded as an inline compressed array of 4 ints. LibLR1 writes this shipped layout so unmodified files round-trip byte-identically instead of expanding the decompressed token stream.

## Read/Write Support

Read/write. Verified by the LibLR1 `--track-formats` tester across all 13 installed `.CPB` files: 713 checkpoint records round-trip byte-identically.

---

*[Back to Home](Home)*
