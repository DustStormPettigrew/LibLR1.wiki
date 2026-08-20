# HZB Format

HZB is the track hazard format referenced by `RAB.HazardFile`. Files use the normal tokenized binary encoding and contain one top-level hazard list.

## Installed Coverage

The installed corpus has 14 `HAZARDS.HZB` files. Focused LibLR1 validation loads and byte-identically no-change round-trips all 14, covering 27 entries across the shipped token set:

`0x28`, `0x29`, `0x2A`, `0x2B`, `0x2C`, `0x2D`, `0x2E`, `0x2F`, `0x30`, `0x32`, `0x33`, `0x34`, `0x36`, `0x3D`, `0x3E`, `0x3F`, `0x40`, `0x43`, `0x48`, `0x49`.

## Top-Level Layout

| Token | Field | Type | Notes |
|---|---|---|---|
| `0x27` | Hazards | counted list | Count is followed by a `{ ... }` body containing hazard entries |

## Entry Tokens

| Token | LibLR1 name | Shape |
|---|---|---|
| `0x28` | Pillar objects | Bare token; native loader resolves `piltop` / `pilcol` |
| `0x29` | Sphinx blowup | Bare token; native loader resolves `sphinx` / `blowup` |
| `0x2A` | flag/structural object | Bare token |
| `0x2B` | Ghost trail | Bare token; native loader resolves `ghostly` / `gtrail` |
| `0x2C` | Lava/bubble spinout setup | Bare token; native loader resolves `mmlavbl`; removing it from `RACEC0R3\HAZARDS.HZB` disables the lava bubble spinout hazard effect |
| `0x2D` | Mars Mission coded door setup | Bare token; native loader resolves `mmcode1` / `mmcode2` / `mmcode3`; removing it from `RACEC0R3\HAZARDS.HZB` disables the coded door/control-panel behavior |
| `0x2E` | Shield-access secret passage gate | Bare token; removing it from `RACEC0R3\HAZARDS.HZB` removes the ability to go through the shield-accessible secret passage |
| `0x2F` | flag/structural object | Bare token |
| `0x30` | Default display/particle setup | Bare token; native loader resolves `dp_def` |
| `0x32` | flag/structural object | Bare token |
| `0x33` | Cannon / path struct | Struct with vectors, radius, checkpoint; native loader resolves `cannonb` |
| `0x34` | Destructible hazard | Struct with collision model, model list, checkpoint; `shootme` and `doorcol` are generic single-hit destructibles |
| `0x36` | Surface hazard | String plus two floats |
| `0x3D` | Water zone | Struct with two vertex/index arrays and optional path sub-struct |
| `0x3E` | Rotating hazard | Struct with model, checkpoint, four floats; `RACEC2R2` Adventure Temple Trail stone rollers use the first float as timing offset and the remaining floats as blocking-barrier extents |
| `0x3F` | Mummy hazard | Bare token; observed as the Adventure Temple Trail yellow level 4 mummy hazard in `RACEC2R2` |
| `0x40` | Lightning tower / spinning hazard | Struct with checkpoint, optional position/model, cycle duration, and three lightning-travel floats |
| `0x43` | Animated hazard | Struct with model, checkpoint, duration |
| `0x48` | UFO beam / flying hazard | Struct with checkpoint, model, and three floats; the first float is the UFO beam pull strength |
| `0x49` | flag/structural object | Bare token |

## Native Runtime Notes

`lr_load_hzb` is an object factory. It reads token `0x27`, then allocates a runtime object per hazard token and calls that object's virtual load slot (`+0x10`). Some runtime names are resource-string backed, such as pillar objects (`piltop`/`pilcol`), sphinx blowup (`sphinx`/`blowup`), ghost trail (`ghostly`/`gtrail`), `mmlavbl`, `mmcode1`-`mmcode3`, `dp_def`, and cannon (`cannonb`).

Water zones are confirmed by Ghidra as token `0x3D`: `hzb_load_water_zone` reads vertex/index arrays under tokens `0x37` and `0x38` and accepts the token `0x33` path/cannon sub-struct.

HZB objects participate in EVB event-id dispatch. `hzb_activate_objects_by_event_id`, `hzb_deactivate_objects_by_event_id`, and `hzb_switch_objects_by_event_id` walk the HZB object pointer array, compare each object's event id at runtime offset `+0x08`, and call per-object virtual slots `+0x28` and `+0x2C`. `hzb_switch_objects_by_event_id_with_context` is the contextual variant and passes transformed context vectors into object virtual slots.

Gameplay testing in `RACEC0R3\HAZARDS.HZB` confirms visible behavior for the lava bubble token `0x2C`, coded door token `0x2D`, and shield-access secret passage token `0x2E`. These tests prove object-level behavior for those shipped entries, but not the complete per-object virtual method contract.

Shortcut/destructible tracing confirms token `0x34` is the generic single-hit destructible class used by `RACEC0R1` `shootme` and `RACEC2R3` `doorcol`. The BVB/MDB collision geometry stays registered; the destructible runtime sets TMB material ignore flags so the already-registered collision is bypassed after destruction.

Content taxonomy note: with the exceptions of secret-passage doors and literal blocking hazards, shipped active hazards appear to be derivatives of player power-up behaviors/effects. Use this as a cross-reference guide when comparing HZB objects with `POWERUP.WDB`, PWB placement, and power-up runtime code; do not use the taxonomy alone to promote field names without a field consumer or gameplay/visual confirmation.

Adventure Temple Trail and Alien Rally Asteroid gameplay testing, plus follow-up Ghidra tracing, add behavior evidence for token `0x40` and token `0x48`:

- `RACEC2R3\HAZARDS.HZB` (Alien Rally Asteroid) token `0x40` is the lightning tower. Optional token `0x37` is the emitter position; token `0x46` is the cycle duration in milliseconds; token `0x47` first float is travel radians per cycle, second float is vertical variance, and third float is downward tilt from `1` up to `-1` down. The default `RACEC2R3` travel value is `6.283185` (`2*pi`) and the game traverses half the radian distance during the first half of the cycle, then the remaining half in the opposite direction.
- `RACEC2R2\HAZARDS.HZB` (Adventure Temple Trail) also uses token `0x40`, but omits token `0x37` and uses token `0x42` model/anchor data (`arktp`) with `0x3B = 9`; this supports an anchor/object-reference interpretation for that variant, but does not prove the final name for token `0x3B`.
- `RACEC2R3\HAZARDS.HZB` (Alien Rally Asteroid) token `0x48` is the UFO beam pull hazard. Ghidra shows token `0x42` reads an 8-byte model string, then three floats. The first float is stored at runtime field `+0x50` and multiplied into the pull vector, so LibLR1 exposes it as `FlyingBeamMagnetism`. The second and third floats are stored at `+0x48` and `+0x4C` and are compared as an activation window before the pull is applied; exact coordinate/ordering remains unresolved.
- The UFO `0x48` hazard uses the same yellow magnet visual family as the yellow level 3 power-up (`POWERUP.WDB` assets such as `magnet`, `magring`, and `insd`). `PWB` stores powerup placement/color only, and no common powerup data file currently exposes a matching `800,85,200` gameplay triplet, so the shared behavior appears conceptual/asset-level while the UFO `0x42` floats are HZB-local tuning.
- `RACEC2R2\HAZARDS.HZB` (Adventure Temple Trail) token `0x3E` stone roller hazards use the first float as timing offset, the second as the left blocking-barrier extent, the third as the front/back blocking-barrier extent, and the fourth as the right blocking-barrier extent.

LibLR1 keeps the raw `Type` byte and existing fields intact, but exposes `NativeRole` for evidence-backed roles and non-breaking aliases for confirmed behavior: `CannonData` / `CannonPath`, `RotatingTimingOffset`, `RotatingBarrierLeftExtent`, `RotatingBarrierFrontBackExtent`, `RotatingBarrierRightExtent`, `HZB_SpinningHazard` lightning-cycle aliases, and `FlyingBeamMagnetism`. Tokens and fields without resource-string, runtime-consumer, or runtime/gameplay behavior evidence remain structural.

The event-id dispatch path proves that HZB objects can be activated/deactivated by EVB ids. It does not prove final gameplay names for structural-only token fields or for per-token virtual-method behavior; those still need object-specific tracing or visual/gameplay confirmation. For token `0x40` / `0x48` nested `0x3B`, start in the token-specific subclass virtual-load slot (`+0x10`) rather than the generic HZB reader.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 14 shipped `.HZB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when hazard entries are modified.
