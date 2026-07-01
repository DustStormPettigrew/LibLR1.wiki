# LibLR1 Unknowns Audit

Cross-reference audit of `LibLR1` unknown or placeholder fields against:

- `LR1BinaryEditor` labels in `LR1BinaryEditor/LR1BinaryEditor/properties.cfg`
- local `LibLR1.wiki` format pages
- install-corpus notes in `Discovery/03-Track-Loading-Graph.md`
- older parser/reference implementation in `_ref_LR1`

## Goal

Separate fields into:

- unknown in name only, where the Binary Editor or corpus already gives strong semantic evidence
- genuinely unresolved fields that still need runtime or round-trip testing

This document is intended as the review/test handoff before renaming fields in `LibLR1`.

## High-Level Summary

- `RAB`, `BDB`, `FDB` renames are complete. `TDB` and `CPB` partially renamed. `DDB` has runtime-backed semantics for Stat1–4 and a conservative class/effect interpretation for `Unknown34`; Stat5–6 remain reserved/no-consumer fields.
- `TRB` and `TIB` are structurally identified as trigger/timer data, but their inner fields still need behavioral mapping.
- `EMB` is confirmed as a visual particle-emitter format and now has a dedicated wiki page. `EVB`, `MDB`, and remaining `MIB` flags still need focused empirical testing before deeper semantic renames.
- `SKB` and billboard-related `WDB` fields are close to rename-ready.

## Fields With Strong Rename Candidates

### BDB

**Renames completed.**

- `Unknown27` → `Tree` (`BDB_TreeNode[]`, polymorphic; nodes are `BDB_TreeParent` / `BDB_TreeLeaf`)
- `Unknown2B` → `VisibleRegions` (`int[]`)
- Inner node fields fully named: `Parent`, `Child1`, `Child2`, `SelectorX/Y/Z/Value` on parent nodes; `Parent`, `GraphOffset`, `GraphLength`, `CarInRegion`, `VisibleRegionOffset`, `VisibleRegionLength` on leaf nodes.

### RAB

**Renames completed** in commit `7945ee4` (evidence: `Discovery/03-Track-Loading-Graph.md`, all 14 tracks).

All string-ref properties are now named. Remaining unknowns:

- `Unknown28_A / Unknown28_B` (property `0x28`) — two LRVector3 values; likely orientation vectors or camera parameters
- `Unknown29` (property `0x29`) — one LRVector3 value; likely a position or camera reference point

These require in-game testing or camera-rig correlation before rename.

### FDB

**Rename completed.**

- `Unknown2C` → `Spacing` (int; per-font layout adjustment, values −2 to 1 observed across install corpus)

### SKB

Strong candidates:

- top-level `UnknownFloat` -> horizon height/value
- gradient `UnknownInt` remains unresolved

### WDB

Billboard fields are close to ready:

- `Unknown38` -> pivot axis / pivot vector
- `Unknown3A` -> width
- `Unknown3B` -> height
- `Unknown3C` -> cull radius
- `Unknown3E_A/B` -> extra int pair, still unresolved

Animated model:

- `Unknown35` already has strong evidence of being an interaction or behavior type id
- value `3` appears to trigger shot-counter behavior

Likely but not yet final:

- `Unknown3E` on scene models -> region/visibility linkage payload
- `Unknown3F` -> extra render/interaction float pair
- `Unknown42` / `Unknown4C` -> object behavior flags

## Formats Identified Structurally But Not Semantically

### TRB

Resolved by corpus dump (275 records / 28 files) and Ghidra trace of `trb_load` / `trigger_base_record_read`. Canonical field semantics in [TRB-Format](TRB-Format.md):

- `Vec29` → `Position` (world-space trigger center)
- `Float2A` → `Radius`
- `String2D` → `Name` (dispatcher key; load-time resolved to index into table at game-state `+0xA8`)
- `Int2E` → `UnusedInt2E` (dev-only; 1 / 275 records, NEWTRIG)
- `Bool2F` and `Name` are mutually exclusive; together with `Int2B` they define three disjoint trigger classes (Ambient / Named / Anonymous-main). See [TRB-Format § Trigger Classes](TRB-Format.md#trigger-classes).

Open items:

- `Int2B` consumer site at runtime (record offset `+0x04`). The corpus identifies it as a per-track, hand-assigned trigger ID, banded by class. Behavioral semantics require Ghidra trace.
- Sibling format at `0x00446e80` — **resolved**: same TRB on-disk format, lighter runtime pipeline (0x3C-byte runtime record for ambient triggers, ENVIRON.TRB). See [TRB-Format § Runtime Layout](TRB-Format.md#runtime-layout).
- `trb_load` (`0x00445b70`) decompilation. The shared base reader handles only `0x29` / `0x2A` / `0x2B` / `0x2F`; properties `0x2C` (UnusedFlag), `0x2D` (Name), and `0x2E` (UnusedInt2E) must be intercepted by `trb_load` before delegation. Decomp will confirm the dispatch shape and whether `0x2C` is actually handled or unsupported entirely.
- Source of the runtime `LR_CheckpointTrigger[+0x20]` type field (0=exit, 1=start/finish, 2=intermediate). Not TRB, not CPB; construction site unidentified.

### TIB

Timer Binary. 14 shipped files (`TIMER.TIB`, one per track), sizes 10–85 bytes. Loader is `lr_process_renderer_004468e0` (the third trigger-file load in `lr_update_game_state_00419b20`). Independent from the shared TRB base reader — has its own inline property switch.

Decoded shape (Ghidra, 2026-06-25):

| Property | Hex | Type | Notes |
|---|---|---|---|
| Int28 | `0x28` | int | May appear with explicit value (preceded by `0x2B` sub-marker) or "bare" (use reader's default — `this_00[0xe]`, usually 0). Bare/explicit recorded in a presence bitmask (bit 1). |
| Int29 | `0x29` | int | Same explicit/bare protocol as `0x28`, presence bit 2. When explicit, the loaded value is interpreted as a **range upper bound** and randomized at load (`lr_process_renderer_00446590` applies a PRNG-table mod). |
| Int2A | `0x2A` | int | Always explicit (direct `read_integral`); no sub-marker. |
| Int2D | `0x2D` | int | Always explicit. When `0`, the record initializer calls `FUN_00446880(this, randomized_Int29)` — likely a registration / hook install. |

Runtime record size: 0x24 bytes (same as CPB). 3-bit presence bitmask (`uVar7`) stored at runtime `+0x1C` with bit 0 masked off (`& 0xfffffffe`).

**LibLR1's current `TIB.cs` is incorrect.** It reads `0x2B` as a standalone int-with-header property. Against any real file that carries `0x28 [0x2B] <int>` or `0x29 [0x2B] <int>`, the current parser will misalign because the byte `0x2B` after `0x28` is not a type token. It has not crashed in practice only because no shipped TIB has been observed to exercise the explicit-`0x28` / explicit-`0x29` paths — most files are tiny (10-byte empty blocks).

Open items:

- Build `LR1Tools/TIBPropertyDump/` (empirical raw-byte dump) and run against all 14 shipped files to record the actual byte-level shape per record.
- Decompile `lr_reader_read_integral` (`0x00479220`) to resolve whether it consumes the `0x2B` sub-marker itself or expects it pre-consumed; the answer dictates the exact form of `TIB.cs`'s read loop.
- Patch `TIB.cs` and `tib.py` based on dump output and the resolved `lr_reader_read_integral` semantics.

### RRB

Very likely:

- `Unknown28` -> initial rotation
- `Unknown29` -> initial position
- `UnknownTiming` in each node -> pace / timing / speed byte

Still unresolved:

- `Unknown2A`
- `Unknown2B`
- `Unknown2C`
- `Unknown2D`
- node `Fract1`, `Fract2`

## Formats Needing Focused Testing

### EMB

**Particle-emitter format confirmed.** Runtime tracing shows a 0x44-byte visual emitter record with texture lookup, color, scale, speed, lifetime, loop, range, direction, and spawn positions. The "emitter" terminology is visual particle-system terminology, not spatial audio.

Remaining caution:

- `ParticleType` is still a small runtime enum without named values.
- `Variant` is a raw file index that the engine resolves to a texture-variant pointer.
- Visual testing is still useful for naming enum values, but the broad format semantics are no longer unknown.

### EVB

The format is structurally understood, but many flags are still opaque:

- event flags: `Unknown2D`, `Unknown3F`, `Unknown40`, `Unknown54`
- checkpoint flags: `Unknown50`, `Unknown3A`
- AI path flags: `Unknown36`, `Unknown37`
- trigger flag: `Unknown27`
- animation payloads: `Unknown35`, `Unknown36`, `Unknown37`, `Unknown27_*`, `Unknown41`, `Unknown2D`
- model flags: `Unknown3F`, `Unknown54`
- effect flags: `Unknown45`, `Unknown46`
- sound action flag: `Unknown41`

These are good candidates for systematic test-track toggles.

### MDB

Unknown flags and ints likely map to render-state behavior:

- culling
- smoothing
- alpha handling
- z-write / z-test
- blend state
- texture filtering or wrap mode variants

Needs isolated material tests on known opaque, alpha, and billboard meshes.

### MIB

Likely interpretations:

- `0x33` often behaves like text max length
- scene `0x2E` is likely a transform matrix payload
- item positioning `0x32` is probably layout/z-order/anchor behavior
- text-button/input `0x2B` arrays likely encode control state or navigation behavior

Still needs menu-level testing before rename.

### DDB

**Partial rename completed.**

String properties named: `ModelRef1` (0x28), `SkeletonModel` (0x29), `ModelRef2` (0x2A), `AssetPrefix` (0x2B).

Integer properties partially named:
- `DriverId` (0x33) — identity index referenced by other formats
- `HatIndex` (0x35), `HeadIndex` (0x36), `BodyIndex` (0x37), `LegsIndex` (0x38) — PCB block indices for driver body parts
- `Stat1–Stat4` (0x2C–0x2F) — runtime-backed AI action thresholds: action group 1, special powerup, turbo, shield
- `Stat5–Stat6` (0x30–0x31) — initialized into racer bytes but no read sites found; reserve/no-consumer fields
- `Unknown34` (0x34) — feeds racer class/effect index path; tentative `AiSpeedClass`, not proven to be a physics speed multiplier
- `BossCircuit`, `BossTrack` (0x3A pair) — boss encounter circuit and track numbers

Needs runtime testing only for Stat5/Stat6 consumers, `Unknown34 == 6` fall-through behavior, and whether the class/effect path has any hidden physics coupling.

## Partial Candidates By Format

### CCB

Likely:

- `Unknown2B` -> chassis id
- `Unknown28`-`Unknown2A` -> asset refs
- `Unknown2D` -> offset/position vector
- `Unknown2C` -> tuning float or scale-like value

### CDB

Likely:

- `Unknown3C` -> strobe frames on / frames off
- `Unknown36` -> repeated 5-int model payload, still unresolved

### CMB

Likely:

- `Unknown32`
- `Unknown33`

are chassis behavior/config ints, not arbitrary values.

### CPB

**Rename completed** based on corpus dump (713 records across 13 RACE.CPB files) and Ghidra trace of `cpb_record_read` (`0x00403510`).

- `CPB_Checkpoint_Timing` → `CPB_Checkpoint_NextLinks`
- `Timing.VarA` → `NextPrimary` (main race traversal next-link)
- `Timing.VarB` → `NextAlternate1` (alternate-path next; sentinel `255`)
- `Timing.VarC` → `NextAlternate2` (second alternate-path next; sentinel `255`)
- `Timing.VarD` → `UnusedNextLink` (reserved; `255` in all shipped records)
- `Direction.VarD` → `PlaneOffset` (plane equation D constant)
- `CPB_Checkpoint.Timing` → `CPB_Checkpoint.NextLinks`

No remaining unresolved fields in CPB.

### GDB

Likely:

- `Meta 0x2F` and `0x30` are extra index-meta markers
- they probably participate in draw-batch or partition boundaries

### GHB

Likely:

- `Unknown2A` and `Unknown2B` are ghost/session metadata, not path geometry

### PCB

Likely:

- `Unknown1` on chest/leg entries is a category/type/hook id

## Test Plan

### 1. Rename-Ready Review Pass

Review first, then rename in `LibLR1` once approved:

- ~~`BDB`~~ — **done** (Tree, VisibleRegions, node fields)
- ~~`RAB`~~ — **done** (`7945ee4`)
- ~~`FDB`~~ — **done** (Spacing)
- `SKB`
- billboard-related `WDB` fields

### 2. Corpus Dump Pass

Add or run tooling that prints unknown-field values across the install corpus for:

- `EMB`
- `EVB`
- `MDB`
- `MIB`
- `TRB`
- `TIB`
- `DDB`

Record:

- field presence frequency
- value ranges
- whether values are constant, sparse, enum-like, or per-object varying

### 3. Test Track Behavioral Pass

Use `GAMEDATA\TEST` or another minimal track and change one field at a time for:

- `TRB`
- `TIB`
- `EVB`
- `RRB`
- `GHB`
- `DDB`
- `CMB`

Observe:

- trigger firing
- timers
- AI behavior
- pathing changes
- ghost playback differences

### 4. Rendering Pass

Use isolated objects/materials to toggle:

- `MDB`
- `GDB` meta extras
- `WDB` behavior flags
- `EMB`

Observe:

- alpha blending
- culling
- depth behavior
- billboarding
- interaction flags
- particle behavior

### 5. Menu/Cutscene Pass

Test these by visible output diffs rather than only static parsing:

- `MIB`
- `CDB`
- `CEB`

For `CEB`, test fade flags independently because parser interpretations currently conflict.

## Specific Recommended Tests

### CEB Fade Flags

Create variants toggling `0x62`, `0x63`, and `0x64` independently to determine:

- which bit is the actual fade-in behavior
- which bit is the required auxiliary fade flag

### TRB / TIB

Dump raw entries and correlate with:

- trigger locations
- trigger radii
- timer UI behavior
- scripted event timing

### MDB

Toggle one flag at a time on:

- opaque mesh
- translucent mesh
- billboard-like textured mesh

Record exact render changes.

### DDB / CMB

Modify one value at a time and measure:

- acceleration
- steering
- lap pace
- aggression
- path-following quality

### MIB

Test:

- text clipping
- input length
- focus behavior
- navigation behavior
- item stacking / anchoring

## Parser Findings

The previously noted BDB parser bug (`BDB_Unknown28.Read` assigning `val.d` twice) does not exist in the current `LibLR1` source. Current `BDB_TreeParent.Read` correctly reads all 3 ints and all 4 floats into distinct fields. The audit note was either based on an older version or a transcription error.

## Recommended Next Step

After review:

1. confirm which Binary Editor-labeled fields you want promoted into `LibLR1`
2. patch the concrete parser bug in `BDB`
3. rename high-confidence fields in small batches
4. leave the behavior-sensitive formats for targeted testing first
