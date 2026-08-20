# ADB — CmbModelPart Animation Data

ADB stores the shared position and rotation pools, fixed track records, and named part definitions consumed by `CmbModelPart`. The names below follow the matched 1999 source. Older LibLR1 names remain as obsolete compatibility aliases.

## Top-level document

| Token | Source name | LibLR1 member | Shape |
|---|---|---|---|
| `0x27` | `data` | `TrackData` | Optional `ADB_Data` struct |
| `0x2B` | `tracks` | `Tracks` | Optional non-empty `ADB_Pointer[]` |
| `0x2C` | `parts` | `Parts` | Optional non-empty named `ADB_Meta` dictionary |

The loader accepts the three sections in any order and accepts an absent section. LibLR1 records section presence and order so edited saves do not synthesize absent blocks.

## Track data (`CmbModelPartTrackData`)

| Token | Source name | LibLR1 member | Runtime use |
|---|---|---|---|
| `0x28` | `vertices` | `Vertices` | Position frames (`GolVec3`) |
| `0x29` | `frames` | `Frames` | Rotation frames (`GolVec4`/quaternion) |
| `0x2A` | `keys` | `Keys` | Frame keys narrowed to `LegoU16` |

Each present array must be non-empty in the matched loader. The three properties are independently optional and may be ordered arbitrarily. `RuntimeKeys` exposes the source's unsigned-16 assignment without discarding the original integer tokens.

## Track records (`CmbModelPartTrack`)

Each track contains six integers in this serialized order:

1. `RotationFrameIndex`
2. `RotationKeyIndex`
3. `RotationKeyCount`
4. `PositionFrameIndex`
5. `PositionKeyIndex`
6. `PositionKeyCount`

The indices select ranges in the shared frames, vertices, and keys pools. The matched interpolation code handles zero, one, and multiple keys separately and wraps multi-key interpolation across the part's logical frame count.

## Named parts (`CmbModelPartData`)

| Token | Source name | LibLR1 member | Default/runtime behavior |
|---|---|---|---|
| `0x2B` | `track` | `TrackIndex` | `0` |
| `0x2D` | `frames` | `FrameCount` | `0`, narrowed to `LegoU16` |
| `0x2E` | `loopFrames` | `LoopFrameCount` | `0`, narrowed to `LegoU16` |
| `0x2F` | `frameDuration` | `FrameDuration` | `0`; divided by `1000.0` |
| `0x30` | `velocity` | `Velocity` | `(0, 0, 0)` |
| `0x31` | `bounds` | `Bounds` | `(0, 0, 0, FLT_MAX / 2)` |

Every part property is optional. LibLR1 preserves explicit presence and property order. Names are preserved as stored; the runtime copies them into an eight-byte `GolName`, so longer names have truncated runtime lookup semantics.

## Compatibility aliases

The former `Data`, `Pointers`, and `Animations` root members map to `TrackData`, `Tracks`, and `Parts`. The former pool names (`PositionOffsets`, `Transforms`, `TimeOffsets`), pointer offset/length names, and generic metadata names remain obsolete aliases over the source-shaped members.

## Validation and evidence

Matched evidence:

- `common/src/cmbmodelpart.cpp` — root dispatch, tracks, parts, and name lookup
- `common/src/cmbmodelparttrackdata.cpp` — pool parsing and interpolation
- `common/src/cmbmodelpartdata.cpp` — optional part fields, defaults, and time wrapping
- corresponding headers — tokens, field widths, and layouts

The installed tree contains 842 ADB paths (including its extracted/original copy): 19,684 vertices, 31,122 rotation frames, 33,806 keys, 7,782 tracks, and 1,262 named parts. All shipped files contain all root and pool sections. Sparse/order behavior is therefore covered by a source-shaped synthetic fixture. The original source demonstrates no ADB writer.

---

*[Back to Home](Home)*
