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

- `RAB`, `BDB`, `FDB`, `SKB`, and parts of `WDB` are close to rename-ready.
- `TRB` and `TIB` are structurally identified as trigger/timer data, but their inner fields still need behavioral mapping.
- `EMB`, `EVB`, `MDB`, `MIB`, and `DDB` still need focused empirical testing before semantic renames.
- One concrete parser issue was exposed during the audit in `LibLR1/Formats/BDB.cs`; see the parser findings section.

## Fields With Strong Rename Candidates

### BDB

- `Unknown27` and `Unknown2B` are very likely not generic unknown blocks.
- The older parser treats them as:
  - tree parent/leaf nodes
  - region bounds
  - visible region list
- Best current interpretation:
  - `Unknown27` -> spatial tree / BSP-like partition nodes
  - `Unknown2B` -> visible-region table

### RAB

The install corpus gives very strong evidence for several string refs:

- `Unknown2D` -> font database ref (`.FDB` / `.FDF`)
- `Unknown37` -> trigger sidecar (`.TRB` / `.TRG`)
- `Unknown38` -> timer sidecar (`.TIB` / `.TIM`)
- `Unknown39` -> trigger sidecar (`.TRB` / `.TRG`)
- `Unknown40` -> common/global WDB
- `Unknown45` -> local WDB
- `Unknown49` -> camera rig basename (`.ADB` + `.SDB`)
- `Unknown4A` -> `.TGF` gameplay sidecar

Very likely but slightly less final:

- `Unknown27` -> background scene WDB
- `Unknown34` -> additional scene WDB
- `Unknown3B` -> blended scene WDB
- `Unknown43` -> `TMB` sidecar
- `Unknown31` -> `.TOB` sidecar
- `Unknown32` -> `.PTH` sidecar

### FDB

Binary Editor and the older parser strongly suggest:

- `2A` is transparent color, not just generic color
- `2C` is likely spacing

So `Unknown2C` is a strong rename candidate to something like `Spacing` after confirmation.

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

This is clearly trigger data rather than an unidentified format.

Current structural mapping:

- `Vec29` -> trigger position
- `Float2A` -> likely radius/range/extent
- `Int2B` -> likely trigger type or mode
- `String2D` -> likely target/event/script name
- `Int2E` -> likely target id / parameter
- `Bool2F` -> mode flag

Still needs in-game testing before rename.

### TIB

This is clearly timer data.

Current structural mapping:

- `Int28`, `Int29`, `Int2A`, `Int2D` -> timer parameters
- inline `0x2B` parser bodge suggests a real flag/marker exists and is not modeled

Still needs behavioral testing.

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

This one needs the most caution.

There is a semantic mismatch between:

- current `LibLR1` naming
- Binary Editor labels
- older `_ref_LR1` parser naming

Binary Editor currently implies:

- size
- direction
- positions
- scale min/max
- variant
- lifetime
- loop
- speed min/max
- range
- texture
- color

The older parser leans more toward:

- gravity
- start width/height
- end width/height
- duration
- material

Conclusion:

- do not rename `EMB` unknowns yet without direct visual tests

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

Likely structure:

- `0x28`-`0x2B` -> driver asset refs
- ints -> AI tuning values such as speed, aggression, difficulty, rubber-banding, or behavior class

Needs runtime comparison against known driver behavior.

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

Likely:

- direction float in `CPB_Checkpoint_Normal` is some checkpoint width/tolerance/orientation scalar
- timing ints are lap/checkpoint timing parameters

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

- `BDB`
- `RAB`
- `FDB`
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

One concrete issue was exposed during the audit:

- in `LibLR1/Formats/BDB.cs`, `BDB_Unknown28.Read` assigns `val.d` twice and never assigns `val.f`

Current code pattern:

- reads `d`
- reads `e`
- reads another float into `d` again
- reads `g`

Impact:

- one parsed float is effectively lost
- the object state is wrong even before semantic naming is settled

This is a real parser bug and should be fixed independently of the unknown-field rename pass.

## Recommended Next Step

After review:

1. confirm which Binary Editor-labeled fields you want promoted into `LibLR1`
2. patch the concrete parser bug in `BDB`
3. rename high-confidence fields in small batches
4. leave the behavior-sensitive formats for targeted testing first
