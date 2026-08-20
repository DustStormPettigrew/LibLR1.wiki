# EVB — Race Event Table

EVB is the race event-resource table referenced by `RAB.EventScriptFile`. The matched 1999 loader defines thirteen independent resource families. LibLR1 models each as an ordered list because event IDs may be duplicated.

## Top-Level Sections

| Token | Canonical LibLR1 property | Record type |
|---|---|---|
| `0x28` | `PartAnimations` | `EVB_PartAnimationResource` |
| `0x29` | `MaterialAnimations` | `EVB_MaterialAnimationResource` |
| `0x2A` | `Sounds` | `EVB_SoundResource` |
| `0x39` | `EventLinks` | `EVB_EventLink` |
| `0x3D` | `Particles` | `EVB_ParticleResource` |
| `0x42` | `SkyStates` | `EVB_SkyStateResource` |
| `0x4B` | `Timers` | `EVB_TimerResource` |
| `0x4D` | `ColorTransforms` | `EVB_ColorTransformResource` |
| `0x51` | `LapZones` | `EVB_LapZoneResource` |
| `0x52` | `NodeTransforms` | `EVB_NodeTransformResource` |
| `0x53` | `ModelDistances` | `EVB_ModelDistanceResource` |
| `0x55` | `LookTargets` | `EVB_LookTargetResource` |
| `0x59` | `ExternalForces` | `EVB_ExternalForceResource` |

Each section is counted and each record begins with token `0x27` plus its integer event ID. The same ID can occur more than once, so dictionary key uniqueness is not part of the file grammar.

## State-Link Grammar

Several resource bodies contain nested event links. Inside that context, token `0x27` introduces one link and must be followed by exactly one state subtoken:

| State token | Meaning |
|---|---|
| `0x36` | start |
| `0x34` | active |
| `0x37` | end |

Those bytes also have family-specific meanings at other grammar levels. They are not global property names. LibLR1 enforces the subtoken dependency and rejects invalid edited combinations.

Marker `0x3C` means `TriggerOnEnd` only in resource families whose matched parser accepts it. Other family-specific flags and payloads remain attached to their source-shaped record classes rather than being flattened into a generic event record.

## Mirroring

Mirroring is a runtime load parameter. It transforms selected coordinates while the game constructs runtime objects; it does not alter the EVB bytes. LibLR1 therefore preserves raw file coordinates.

## Compatibility Names

The older `Animations`, `Events`, `Models`, `Effects`, `Triggers`, `Checkpoints`, `AIPaths`, `Actions`, and `SoundActions` dictionary views were speculative cross-family interpretations. They remain as `[Obsolete]` compatibility projections for downstream code, but they can collapse duplicate event IDs and should not be used for new editing work.

## Read/Write Support

LibLR1 reads and writes all thirteen source-shaped families, preserves record order and duplicate IDs, and uses a read-tolerant/write-strict grammar. Unknown-bearing documents remain inspectable but cannot be written until the unknown token is removed or modeled.

The ten-corpus matrix discovered, parsed, and wrote 71 EVB files. All 71 were byte-identical and model-equivalent with zero failures. The corpora exercise nine families; complete synthetic records cover `MaterialAnimations`, `EventLinks`, `LookTargets`, and `ExternalForces`.

---

*[Back to Home](Home)*
