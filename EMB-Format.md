# EMB — Particle Emitter List

EMB is the visual particle-emitter format referenced by `RAB.EmitterFiles`. Its token names and runtime meanings below come from the matched 1999 `CutsceneAnimation::Emitter` loader and particle-system consumers.

## Top-Level Block

| Token | LibLR1 property | Type |
|---|---|---|
| `0x27` | `Emitters` | `Dictionary<string, EMB_Emitter>` |

Emitter and material names are limited to eight characters by the matched loader. LibLR1 enforces that native limit on edited output.

## Emitter Properties

| Token | Canonical property | Type | Runtime effect |
|---|---|---|---|
| `0x28` | `EmitInterval` | float | Frequency value; the runtime interval is `1000 / value` milliseconds. |
| `0x29` | `EmitChance` | float | Inverted rejection threshold. A particle emits when the random byte is at least `value * 256`, so larger values emit less often. |
| `0x2A` | `Origin` | `LRVector3` | Emitter-local origin. |
| `0x2B` | `Points` | `LRVector3[]` | Control or emission points consumed by the source vector interpolation path. |
| `0x2C` | `StartSizeUp` | float | Initial quad size on the particle's up axis. |
| `0x2D` | `StartSizeForward` | float | Initial quad size on its forward axis. |
| `0x2E` | `MaterialAnimationItemIndex` | int | Item selected from the material animation. |
| `0x2F` | `ParticleLifeMs` | int | Individual particle lifetime in milliseconds. |
| `0x30` | `DurationMs` | int | Emitter lifetime; `-1` is persistent. |
| `0x31` | `SizeGrowthUp` | float | Up-axis size change over normalized particle lifetime. |
| `0x32` | `SizeGrowthForward` | float | Forward-axis size change over normalized particle lifetime. |
| `0x33` | `Radius` | float | Particle-system draw-distance culling radius, not spawn spread. |
| `0x34` | `MaterialName` | string | Material used to draw emitted quads. |
| `0x35` | `Priority` | int | Particle-pool replacement priority; a new system replaces an occupied slot only when its priority is strictly higher. |

`StartSizeUp` and `StartSizeForward` are the two dimensions of the camera-facing particle quad. The matching growth values are applied across normalized lifetime, allowing the axes to widen or lengthen independently.

## Compatibility Names

The earlier API interpreted these tokens speculatively as particle count/type, direction/positions, scale ranges, speed ranges, texture, color, and loop count. Those properties remain available for downstream source compatibility but are marked `[Obsolete]`; new code should use the canonical names above. The aliases do not describe the matched runtime behavior.

## Read/Write Support

LibLR1 preserves sparse-property presence and original property order. An unchanged path-loaded file is reproduced byte-identically; an edited file is written from the canonical semantic model. Runtime helper properties expose the converted interval, chance threshold, approximate emission probability, and byte-sized priority.

The ten-corpus reconciliation matrix discovered, parsed, and wrote 90 EMB files. All 90 were byte-identical and model-equivalent, with zero failures. Every matched property branch also has synthetic coverage.

---

*[Back to Home](Home)*
