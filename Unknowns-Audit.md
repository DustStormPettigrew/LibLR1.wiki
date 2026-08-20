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

Active visual/gameplay checks live in `_decompilation/LegoRacers_exe/analysis/visual_confirmation.md`. Parser-load/storage-only items with no isolated runtime consumer are parked in `_decompilation/LegoRacers_exe/analysis/ghidra-unconsumed.md` until a later Ghidra/debug pass validates a consumer.

## High-Level Summary

- Source-name reconciliation is complete for EMB, EVB, MIB top-level bindings, RRB top-level fields, SDB, SKB, TIB, and the matched TRB fields. Older public names remain deprecated compatibility views.
- Residual fields are limited to genuinely unresolved nested semantics, including the RRB node tail, TRB `0x2C`–`0x2E`, selected MIB nested layout/text fields, and format-specific EVB payload details not named by matched source.
- `MDB`, WDB visual-only flags, and the remaining menu rendering behaviors still need focused empirical work.

## Fields With Strong Rename Candidates

### BDB

**Renames completed.**

- `Unknown27` → `Tree` (`BDB_TreeNode[]`, polymorphic; nodes are `BDB_TreeParent` / `BDB_TreeLeaf`)
- `Unknown2B` → `VisibleRegions` (`int[]`)
- Inner node fields fully named: `Parent`, `Child1`, `Child2`, `SelectorX/Y/Z/Value` on parent nodes; `Parent`, `GraphOffset`, `GraphLength`, `CarInRegion`, `VisibleRegionOffset`, `VisibleRegionLength` on leaf nodes.

### BVB

Polygon range fields now have non-breaking aliases while raw fields remain available:

- `FirstPoly` -> `FirstPolygonIndex`
- `NumPolys` -> `PolygonCount`
- `i0`-`i4` remain unresolved

Installed-corpus check: 33,959 polygon ranges across 45 BVB files; every aliased polygon span stays within the file's polygon array.

Ghidra reader check: the five preceding fields are stored before the polygon span as two short/sentinel-like values plus three values passed through a vector/packed-value helper. Keep `i0`-`i4` structural until collision behavior proves stronger names.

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

**Renames completed from matched source:** `States`, `InitialState`, `HeightOffset`, `DurationMs`, `TopColor`, `MiddleColor`, and `BottomColor`. Earlier gradient/preferred/horizon/numbered-color names are deprecated compatibility members. No SKB field remains in the rename-ready queue.

### WDB

Billboard fields now have non-breaking aliases in `WDB_Billboard` while raw token fields remain available:

- `Unknown38` -> `PivotAxis`
- `Unknown3A` -> `Width`
- `Unknown3B` -> `Height`
- `Unknown3C` -> `CullRadius`
- `Unknown2B_A/B` -> extra int pair, still unresolved
- `Unknown3E_A/B` -> extra int pair, still unresolved

Installed-corpus check: 139 billboards across 10 WDB files; width/height/cull-radius values are non-zero on all installed billboards, cull radius ranges from 300 to 2000, and `PivotAxis` is `0,0,1` on 132 / 139 records with 7 records omitting token `0x38`. Billboard token `0x2B` has zero shipped non-zero uses; token `0x3E` has one shipped non-zero use: `GAMEDATA\RACEC0R3\MGMMN.WDB` billboard index `3`, values `(0, 1)`. The runtime reader stages both pairs as shorts in the billboard record, but the traced scene-object builder does not consume them, so no semantic alias is promoted. First-pass visual testing found no `0x3E` animation/state change on the driller / `LEGO0.BMP` billboard, and a synthetic `0x2B` first value away from `0` caused the fatal popup `Illegal mat assign reference`.

Animated model:

- `Unknown35` / `Unknown_35` now has non-breaking `AnimationSelector` aliases where the runtime consumes token `0x35` (animated models and cameras).
- runtime readers accept int or string `0x35` payloads, resolve them to an animation index, call `lr_process_renderer_0047fcb0`, and set animation flag `0x10000`.
- value `3` on animated model `adshtct1` in `RACEC0R2\TEST.WDB` appears downstream as shot-counter shortcut behavior, but that does not prove a generic interaction mode, weapon-hit callback selector, or shortcut-trigger enum.
- other `0x35` values remain unnamed; installed corpus has 1026 WDB object records with only this one non-zero value.
- Follow-up: token `0x35` needs a focused RE/debug pass before promoting value-specific editor behavior beyond the observed value `3` note.

Resolved in the current audit:

- WDB model reference `Unknown` floats now have non-breaking `ModelSwitchDistance` aliases on `WDB_Ref_GDB`, `WDB_Ref_GDB_ADB_SDB`, and `WDB_Ref_GDB_BDB`. Runtime post-load squares the file value, stores it in render-object switch threshold slots, and inserts alternate model references in sorted threshold order. Raw `Unknown` remains for compatibility; value-specific visual LOD policy is not inferred.

Likely but not yet final:

- `Unknown3E` on scene models now has non-breaking `MaterialAnimationBindings` / `IndexMAB` / `AnimationIndex` / `MaterialIndex` / `MaterialTargetSlot` aliases. Runtime post-load code indexes the WDB MAB list and applies the selected MAB animation record to a material target. The raw fields remain for compatibility, and value-specific visual behavior is not inferred beyond the binding path.
- `Unknown3F` on static and animated scene models now has non-breaking `TextureScrollRates` / `TextureScrollRateU` / `TextureScrollRateV` aliases. Runtime post-load stores the two floats as render-object U/V texture scroll rates, the update path accumulates them into U/V texture offsets, and the draw path uses non-zero offsets. The raw fields remain for compatibility, and value-specific material/effect behavior is not inferred.
- `Unknown42` / `Unknown4C` -> object behavior/render flags. Runtime storage is known (`0x42` -> render-object flag bit `0x2`, `0x4C` -> flag bit `0x4`). Raw draw-dispatch evidence proves `0x4C` selects renderer slot `0xA4` instead of normal slot `0x94` when texture offsets are zero; only award `gold` and `silver` use it. `0x42` has 59 installed uses (`17` static, `28` animated, `14` BDB), but no final visual behavior name is proven. First-pass removal of a tested `k_42` token showed no visible difference, so the next useful work is a targeted bit `0x2` consumer trace.

Visual-only WDB follow-up:

- `Unknown42`: first-pass removal showed no visible difference on the tested target. Keep raw unless representative BDB/static/animated captures show object-local renderer-state changes or Ghidra isolates render-object flag bit `0x2`.
- `Unknown4C`: toggle on `MENUDATA\C_AWARD1\1STPLACE.WDB` `gold` and `MENUDATA\C_AWARD2\TWO.WDB` `silver`; expected visible outcome is sheen/overlay/blending/sorting difference if live.
- Billboard `Unknown3E_A/B`: first-pass removal/value edits on the shipped `(0,1)` billboard showed no visible animation/state change; keep raw as staged-only unless a later trace finds a consumer.
- Billboard `Unknown2B_A/B`: first-pass synthetic edit showed the first value can trigger `Illegal mat assign reference`, while the second value had no obvious effect. Trace the material-assignment/reference path before naming.

## Formats Identified Structurally But Not Semantically

### TRB

Resolved by corpus inspection and the matched `TriggerList::Load` / `ParseTrigger` source. Canonical field semantics are documented in [TRB Format](TRB-Format):

- `0x29` → `Position`
- `0x2A` → `Radius`
- `0x2B` → `EventId`
- `0x2F` → `MirrorRegistration`
- `0x2D` remains `Name`, and `0x2E` remains `UnusedInt2E`, until stronger matched semantics are available.

Open items:

- Value-specific `EventId` behavior still requires correlation with the runtime event dispatcher; the matched name does not assign meanings to individual numbers.
- Sibling format at `0x00446e80` — **resolved**: same TRB on-disk format, lighter runtime pipeline (0x3C-byte runtime record for ambient triggers, ENVIRON.TRB). See [TRB Format — Runtime Loading](TRB-Format#runtime-loading).
- Tokens `0x2C` through `0x2E` remain conservative. `0x2C` is runtime-tolerated but unshipped; when present it changes the runtime trigger scheduler request selector from `4` to `6`.
- Source of the runtime `LR_CheckpointTrigger[+0x20]` type field (0=exit, 1=start/finish, 2=intermediate). Not TRB, not CPB; construction site unidentified.

### TIB

Timer Binary. 14 shipped files (`TIMER.TIB`, one per track), sizes 10–85 bytes. Loader is `lr_process_renderer_004468e0` (the third trigger-file load in `lr_update_game_state_00419b20`). Independent from the shared TRB base reader — has its own inline property switch.

Decoded shape (Ghidra, 2026-06-25):

| Property | Hex | Type | Notes |
|---|---|---|---|
| `OnDurationMs` | `0x28` | int | May be bare or use the `0x2B` randomization sub-marker. Gameplay testing in `RACEC2R1\TIMER.TIB` confirms that it changes cannon cadence. |
| `OffDurationMs` | `0x29` | int | Same bare/randomized grammar as `OnDurationMs`; alternates with the on phase. |
| `EventId` | `0x2A` | int | Always explicit. The callback passes it to EVB event helpers when not `-1`. |
| `InitialDelayMs` | `0x2D` | int | Always explicit. Nonzero values count down before timer registration. |

Runtime record size: 0x24 bytes (same as CPB). 3-bit presence bitmask (`uVar7`) stored at runtime `+0x1C` with bit 0 masked off (`& 0xfffffffe`).

2026-07-07 Ghidra rename batch saved names for the scheduler helpers: `tib_tick_registration_gates` (`0x00446c40`), `tib_update_registration_gate` (`0x00446670`), `tib_scheduler_interval_callback` (`0x00446710`), and `tib_schedule_interval_callback` (`0x00446880`). The 2026-07-08 cleanup corrected the callback locals to `nextIntervalTicks` and `timerElapsedDeltaTicks`, named `g_random_table_cursor` (`0x004f1894`) and `g_random_u16_table_1024` (`0x004e78d8`), and verified the scheduler/vtable pointer label `PTR_tib_scheduler_interval_callback_004d7e20`.

**LibLR1 parser and names resolved.** `TIB.cs` treats `0x2B` as an inline duration-randomization marker under `0x28` / `0x29`, not as a standalone property. `Timers`, `OnDurationMs`, `OffDurationMs`, `EventId`, and `InitialDelayMs` are canonical. The former `Unknown27`, `Entries`, `ScheduleThreshold`, `EventIndex`, and `SchedulerRegistrationGate` views are deprecated compatibility members.

Open items:

- `RACEC0R3\TIMER.TIB` has no explicit integer payload under token `0x28`; future fixtures must preserve the valid bare/randomized `0x2B` grammar.
- Decompile `lr_reader_read_integral` (`0x00479220`) only if the shared helper's exact behavior is needed for naming or cross-format comparison; it no longer blocks LibLR1's TIB parser shape.
- Mirror the corrected `0x2B` sub-marker handling into `tib.py` if the Python reference layer is updated.

### RRB

Resolved from matched source:

- `0x27` → `PathPoints`
- `0x28` → `StartRotation`
- `0x29` → `StartPosition`
- `0x2A` → `LoopPosition`
- `0x2B` → `LoopRotation`
- `0x2C` → `LoopTime`
- `0x2D` → `LoopPointIndex`

Very likely:

- `UnknownTiming` in each node -> pace / timing / speed byte

Still unresolved: node `Fract1`, `Fract2`, and `UnknownTiming`.

Direct 2001 evidence uses `0x2D` to skip leading node records, so `FirstActiveNodeIndex` remains a verified version-specific interpretation beside the canonical 1999 `LoopPointIndex` name.

Former `Nodes`, `InitialXX`, and `UnknownXX` properties are deprecated compatibility members.

## Formats Needing Focused Testing

### EMB

**Particle-emitter format reconciled from matched source.** Canonical properties are `EmitInterval`, `EmitChance`, `Origin`, `Points`, `StartSizeUp`, `StartSizeForward`, `MaterialAnimationItemIndex`, `ParticleLifeMs`, `DurationMs`, `SizeGrowthUp`, `SizeGrowthForward`, `Radius`, `MaterialName`, and `Priority`.

The former particle count/type, scale/speed, texture/color, and loop interpretations are deprecated compatibility names. Remaining work is visual characterization, not format grammar or field naming.

### EVB

The format grammar and all thirteen top-level families are reconciled from matched source: `PartAnimations`, `MaterialAnimations`, `Sounds`, `EventLinks`, `Particles`, `SkyStates`, `Timers`, `ColorTransforms`, `LapZones`, `NodeTransforms`, `ModelDistances`, `LookTargets`, and `ExternalForces`.

- The older nine dictionary/type projections remain deprecated compatibility views because they can collapse duplicate event IDs.
- Nested links enforce `0x27` plus exactly one start (`0x36`), active (`0x34`), or end (`0x37`) subtoken. Top-level uses of the same bytes remain family-specific.
- Event-id activation/deactivation is now runtime-backed. `evb_activate_records_by_id`, `evb_deactivate_records_by_id`, `evb_switch_records_by_id`, and `evb_switch_spatial_records_by_id` scan record arrays by runtime id offset `+0x14`, call per-record activate/deactivate virtual slots, and propagate ids to HZB hazard objects. This supports event-id dispatch wording, not value-specific gameplay names.
- Parser/factory classification is parse-time only. EVB being a direct-switch/archetype-A loader does not mean runtime records are plain structs; event-id activation/deactivation still uses per-record virtual slots.
Residual member names within source-shaped resource records should change only when matched declarations or isolated runtime behavior justify them. Systematic test-track toggles remain useful for value-level effects, not for replacing the source family model.

### HZB

The format is an object-factory hazard list. Current semantic anchors:

- Resource-string-backed roles remain the strongest names: pillar objects (`piltop`/`pilcol`), sphinx blowup (`sphinx`/`blowup`), ghost trail (`ghostly`/`gtrail`), lava bubble (`mmlavbl`), Mars Mission code objects (`mmcode1`-`mmcode3`), default display particle (`dp_def`), cannon (`cannonb`), and water zone setup.
- Content taxonomy note: with the exceptions of secret-passage doors and literal blocking hazards, shipped active hazards appear to be derivatives of player power-up behaviors/effects. This should guide HZB-vs-power-up cross-checks, but it is not sufficient by itself to rename fields without runtime consumer, editor-visible, or visual/gameplay evidence.
- Gameplay testing in `RACEC0R3\HAZARDS.HZB` adds behavior evidence for three token roles: removing `0x2C` disables the lava bubble spinout hazard effect, removing `0x2D` disables the coded door/control-panel behavior, and removing `0x2E` disables the shield-accessible secret passage.
- Gameplay testing in `RACEC2R2\HAZARDS.HZB` (Adventure Temple Trail) and `RACEC2R3\HAZARDS.HZB` (Alien Rally Asteroid) adds behavior evidence for hazard roles: token `0x40` is the lightning tower, token `0x48` is the UFO beam pull hazard, token `0x3F` is the yellow level 4 mummy hazard, and token `0x3E` covers Adventure Temple Trail stone rollers whose first float is timing offset and whose remaining floats are blocking-barrier extents.
- For token `0x40`, token `0x46` is cycle duration in milliseconds and token `0x47` maps to travel radians, vertical variance, and downward tilt. Optional token `0x37` is the emitter position when present; the `RACEC2R2` variant instead uses model/anchor data (`arktp`) and still leaves token `0x3B` as a conservative checkpoint/order/anchor field.
- Parser/factory cross-check confirms HZB objects are polymorphic loaded objects. Nested `0x3B` for token `0x40` and token `0x48` should be traced inside those specific subclass virtual-load slots (`+0x10`), not the generic HZB reader.
- For token `0x48`, Ghidra confirms the first `0x42` float is stored at runtime field `+0x50` and multiplied into the UFO beam pull vector. The second and third floats are consumed as an activation window at runtime fields `+0x48` and `+0x4C`, but the exact coordinate basis/order remains unresolved.
- Event-id propagation is runtime-backed. `hzb_activate_objects_by_event_id`, `hzb_deactivate_objects_by_event_id`, and `hzb_switch_objects_by_event_id` walk the HZB object array, compare each object's event id at runtime offset `+0x08`, and call per-object virtual slots `+0x28` / `+0x2C`.
- The contextual helper `hzb_switch_objects_by_event_id_with_context` also checks object state through virtual slot `+0x20` and forwards transformed context vectors.

Still unresolved:

- Structural-only tokens `0x2A`, `0x2F`, `0x32`, `0x34`, `0x36`, `0x43`, and `0x49` need per-object virtual-method tracing or visual/gameplay confirmation before stronger names.
- Residual fields inside confirmed Adventure Temple Trail / Alien Rally Asteroid hazards remain conservative: token `0x40` `0x3B` checkpoint/order/anchor behavior, token `0x48` `0x3B` order/anchor behavior, and the exact axis/order for token `0x48` second/third floats.
- Event-id activation proves linkage to EVB, but not final visual or gameplay behavior for each hazard token.

### MDB

Unknown flags and ints likely map to render-state behavior:

- culling
- smoothing
- alpha handling
- z-write / z-test
- blend state
- texture filtering or wrap mode variants

Needs isolated material tests on known opaque, alpha, beam/emitter, and billboard meshes.

Runtime shape notes: `Property2F` is a nested subtype selector (`0x30`/`0x36` bare; `0x31`-`0x35`/`0x37` with byte-narrowed integral payload), and `Property38` carries two subtype bytes. The shared material commit helper copies compact MDB state into a runtime material object: texture pointer, flag word, ambient/diffuse colors, and four byte render-state selectors. It also rewrites alpha-related selectors when texture flag bit `0x20` and renderer-context flags `0x80`/`0x100` are active. Installed validation sees 2,971 bare flag tokens, 45 `Property38` records, 149 `Alpha` records, and no shipped `Property2F` records across 2,420 materials. Shipped bare flags are currently limited to `0x2A`, `0x2B`, `0x2D`, `0x2E`, `0x45`, and `0x4A`; other LibLR1-supported MDB booleans should remain compatibility/advanced fields until native evidence or a fixture proves them.

Active MDB unknown/render-state tokens after the visual cross-walk are `0x2B`, `0x2D`, `0x2E`, `0x38`, `0x3A`, `0x3F`, `0x41`, `0x45`, `0x47`-`0x50`, plus shipped raw flag `0x4A`. Token `0x46` is not part of this unknown set; Binary Editor and LibLR1 already identify it as material `Alpha` / transparency value (`0`-`255`), though exact visual direction can still depend on texture/render context.

`Property38` shipped pairs are `0x3F,0x3A` and `0x3F,0x41`. Samples are beam/turbo/emitter materials. First-pass visual testing found no obvious effect when removing the block; changing the second value to `0x3A` or changing the first value away from `0x3F` caused a performance hit without isolating a visible magbeam change. Treat "Blend Mode" as a render-state hypothesis and trace renderer consumers before naming.

### TMB

Runtime contact tracing confirms one semantic alias and one conservative flag alias:

- `0x2A` / `ContactEventId`: copied from the attached TMB material record during material contact and passed to EVB-style activation/clear helpers.
- `0x38` / `HasProjectilePassThroughFlag`: consumed by the projectile/world collision query as static projectile transparency / pass-through. This does not make the material nonblocking for racers by itself.
- `0x39` / `HasContactStateFlag`: checked by the same contact dispatcher, which copies a vehicle state byte when present. The final gameplay meaning remains unresolved.

Installed validation sees 14 TMB files, 46 `ContactEventId` properties, 49 `HasProjectilePassThroughFlag` properties, and one `HasContactStateFlag` property (`GAMEDATA\TEST\TEST.TMB::exit`). Gameplay/material review now backs several material-name roles: `startfin` is the normal start/finish contact material, `RACEC0R0` `rkstan` is that course's equivalent, `in` / `out` are checkpoints, `RACEC0R3` `mmcolas1`-`mmcolas6` are shield-effect contacts with ids `70`-`75`, `go_thru` is the static projectile pass-through material, and `RACEC0R1` `shootme` plus `RACEC2R3` `doorcol` are generic HZB `0x34` single-hit destructibles keyed by TMB `0x2B`. `RACEC0R0` `good` / `bad` use ids `150` / `151` and cross-reference checkpoint geometry, but their exact event behavior remains unresolved. Other TMB properties remain token-shaped. Vectors `0x2C` and `0x2D` are Y-mirrored by the native loader when the mirrored-load flag is set, but no final gameplay name is proven yet. Gameplay tests should target unresolved contact ids first, then water/ice/sand physics/effect parameters.

### MIB

Current evidence:

- Top-level bindings are reconciled to the matched `MenuBindingToken` names: `RegionBindings`, `ImageBindings`, `TextLabelBindings`, `FrameBindings`, `ButtonBindings`, `MultiStateBindings`, `HotspotBindings`, `SelectorBindings`, `ModelCarouselBindings`, `CompositeBindings`, `SceneBindings`, `TextFieldBindings`, `SceneRefBindings`, and derived-parser `TextButtonBindings`.
- Token `0x3C` now has a source-shaped multi-state parser: up to three six-image layers, six fonts, six state colors, and five sound IDs. Reads preserve extra layers for inspection; writes reject more than the native three-layer capacity.
- Older `ItemsXX` and informal semantic section properties are deprecated compatibility views.
- Runtime reader tracing now names the shared menu helpers and MIB item/section readers. `0x2F` is a four-int rectangle, `0x2E` is a nine-float scene transform payload, and layout token `0x32` sets a low runtime flag bit on the loaded layout record.
- Runtime-populated references remain valid unresolved slots: `DRVRLICE.MIB: cam`, `EDITDRVR.MIB: cbset`, `GARAGE.MIB: racer`, `MAINMENU.MIB: tt`, and `PICKRCR.MIB: racer`.
- Installed corpus has both `0x43` and `0x46` records. Matched source identifies them as distinct text-field and text-button bindings; visual testing also confirms the `0x46` records are live menu items.
- Visual testing found no noticeable menu behavior change from removing or editing layout token `0x32` in the tested path.
- Visual testing confirms `0x43` is the selectable driver-license field with distinct font behavior.

Still needs menu-level testing before rename:

- layout token `0x32`: visibility, enablement, focus, z-order, or anchoring behavior. First-pass testing found no visible change in the tested path, so this needs targeted trace rather than a name.
- text-button metrics/state fields such as `Unknown_2B`, `Unknown_32`, and `Unknown_33`
- text clipping, input length, focus behavior, navigation behavior, and item stacking/anchoring

### MSB

Current evidence:

- Runtime reader tracing names the shared MSB dispatch, layout record reader, style reference lookup, and many record/section readers.
- The menu-object virtual token handler at `004529c0` (`+0x14`) routes ordinary style sections to `0048c540`, and special-cases top-level `0x3E` button records to `00452b90` / per-record body reader `004529e0`.
- Installed corpus has `Images=38`, `Icons=5`, `Scenes=2`, `PieceSets=2`, `PartContainers=5`, `TextEdits=1`, `TextStyles=5`, `ImageBoxes=3`, `Buttons=5`, and `Sliders=2`.
- `0x36` IconGroups are native-supported and synthetically validated but still have zero shipped uses, so they remain dormant.
- Text-style `0x2E` / `0x2F` are now load/storage bounded through `004529c0` -> `0048c540` -> `0048c670`, but their visible draw consumer is still pending.

Still needs menu-level testing before rename:

- text style alignment/parameter draw behavior
- shared layout dimensions, offsets, scale, and color behavior
- button style records in `GSTYLES.MSB`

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

- `Unknown2B` now has non-breaking `ChassisTag` alias
- `Unknown29` now has non-breaking `ModelCode` alias
- `Unknown28` / `Unknown2A` -> extra asset refs
- `Unknown2D` -> offset/position vector
- `Unknown2C` -> tuning float or scale-like value

### CDB

Follow-up:

- Directional light `Unknown3C` is a two-int token `0x3C` payload. Installed corpus has 3 uses across 37 directional lights, all `2,4`. The actual fixture is `MENUDATA\CIRCUIT7\FR.CDB`, cutscene `FR`, three colliding `Direct0` directional-light entries with `Unknown3C=(2,4)`.
- Runtime RE traces the payload being stored and a presence bit being set, but current evidence does not prove the visual effect name. Do not expose active strobe/blink editor behavior until a focused RE/debug session or fixture proves the effect.
- `Unknown36` -> repeated 5-int model payload, still unresolved

### CMB

Likely:

- `Unknown32`
- `Unknown33`

are chassis behavior/config ints, not arbitrary values.

2026-07-08 Ghidra note: `cmb_read_part_name_slots` now has saved parameter names (`reader`, `chassisIndex`, `slotSetIndex`). The pass did not find consumers for `Unknown32` / `Unknown33`; shipped values remain zero. First-pass visual/gameplay testing found no noticeable effect from changing or removing `Unknown32`; `Unknown33` is still untested, so both stay raw pending a nonzero sample or runtime consumer.

### GCB

2026-07-08 Ghidra rename batch saved structural helper names for the compact geometry path:

- `gcb_construct_compact_vertex_table` (`0x004b8040`)
- `gcb_read_compact_vertex_table` (`0x004b80d0`)
- `gcb_read_model_set_dictionary` (`0x004a8c70`)
- `gcb_read_model_set_record` (`0x004b8a60`)
- `gcb_read_model_record` (`0x004b8d90`)

This proves GCB compact vertex records are 0x0e-byte entries and that model-set token `0x2D` is stored at model-set offset `+0x08`. First-pass visual testing changed `helmet2` from `0.015625` to `0.02` without an obvious driver builder/editor change. It does not prove coordinate basis, scale, byte-attribute roles, or the model-set float's visual behavior, so `GCB_Vertex.a`-`h` and `GCB_ModelSet.Unknown2D` remain raw.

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

- `GDB_Meta_Vertices.UnknownByte` now has the non-breaking alias `VertexIndexOffset`; LR1Tools uses it to resolve encoded polygon vertex indices within a vertex meta range
- `Meta 0x2F` and `0x30` are supported by LibLR1 but unobserved in the installed corpus (`0` shipped records across 812 GDB files); keep them structural until a synthetic fixture or non-installed sample proves payload behavior

### GHB

Likely:

- `Unknown2A` and `Unknown2B` are ghost/session metadata, not path geometry. Cross-reference with RRB `0x2A` / `0x2B` and path playback setup before naming.

### PCB

Likely:

- `Unknown1` on chest/leg entries is a category/type/hook id

## Test Plan

### 1. Rename-Ready Review Pass

Review first, then rename in `LibLR1` once approved:

- ~~`BDB`~~ — **done** (Tree, VisibleRegions, node fields)
- ~~`RAB`~~ — **done** (`7945ee4`)
- ~~`FDB`~~ — **done** (Spacing)
- ~~`EMB`, `EVB`, `MIB` top level, `RRB`, `SDB`, `SKB`, `TIB`, `TRB` matched fields~~ — **done** in the source-reconciliation pass
- WDB visual-only leftovers: `Unknown42`, `Unknown4C`, billboard `Unknown2B_A/B`, billboard `Unknown3E_A/B`

### 2. Corpus Dump Pass

Add or run tooling that prints unknown-field values across the install corpus for:

- `MDB`
- `DDB`

Record:

- field presence frequency
- value ranges
- whether values are constant, sparse, enum-like, or per-object varying

### 3. Test Track Behavioral Pass

Use `GAMEDATA\TEST` or another minimal track and change one field at a time for:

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

The source-backed rename queue is complete. Next work should target only the residual fields listed above, using matched declarations first and isolated runtime or visual evidence where the source does not name a behavior. Editor migrations should consume the canonical properties while treating the obsolete names as a temporary downstream bridge.
