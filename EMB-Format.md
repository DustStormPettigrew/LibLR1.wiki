# EMB — Particle Emitter List

EMB is the visual particle emitter format referenced by `RAB.EmitterFiles`. It uses the normal tokenized binary encoding and stores named emitter configurations.

The "emitter" name here is visual particle-system terminology. Ghidra evidence shows texture lookup, color, scale, speed, lifetime, range, direction, and spawn positions; it is not a spatial audio format.

## Top-Level Block

| Block ID | Hex | Type | Field |
|---|---|---|---|
| Emitters | `0x27` | `Dict<string, EMB_Emitter>` | `Emitters` |

Emitter names are copied by the engine with an 8-character limit before insertion into the runtime hash table. Longer keys should be treated cautiously even if LibLR1 preserves the source string.

## EMB_Emitter Properties

| Property | Hex | Field | Type | Runtime note |
|---|---|---|---|---|
| ParticleCount | `0x28` | `ParticleCount` | float | Engine converts with `__ftol` and stores as `int32` at emitter `+0x14` |
| ParticleType | `0x29` | `ParticleType` | float | Engine converts to a single byte at emitter `+0x18`; likely small mode enum |
| Direction | `0x2A` | `Direction` | `LRVector3` | Emission direction |
| Positions | `0x2B` | `Positions` | `LRVector3[]` | Spawn point array |
| ScaleMin | `0x2C` | `ScaleMin` | float | Minimum particle scale |
| ScaleMax | `0x2D` | `ScaleMax` | float | Maximum particle scale |
| Variant | `0x2E` | `HasVariant`, `Variant` | int | Runtime resolves index to texture-variant pointer |
| Lifetime | `0x2F` | `Lifetime` | int | Particle lifetime in ticks |
| Loop | `0x30` | `Loop` | int | Default is `-1` / `0xFFFFFFFF`, meaning no explicit finite loop count |
| SpeedMin | `0x31` | `SpeedMin` | float | Minimum particle speed |
| SpeedMax | `0x32` | `SpeedMax` | float | Maximum particle speed |
| Range | `0x33` | `Range` | float | Spawn/emission spread, not audio attenuation |
| Texture | `0x34` | `Texture` | string | Resolved through texture lookup at runtime |
| Color | `0x35` | `HasColor`, `Color` | int | Engine narrows to one byte |

## Runtime Layout Notes

The native emitter record is 0x44 bytes. The outer EMB block allocates one emitter array and supporting particle/texture buffers. The cinema/event path can also load EMB blocks through the CEB loader, but the record layout is the same.

`Variant` is stored as an index in the file. The game resolves it to a pointer into a texture variant table at load time. LibLR1 correctly preserves the raw index.

## Read/Write Support

Full installed-corpus no-change round-trip. Validation covers 17 shipped `.EMB` files and 50 emitter entries.

LibLR1 preserves the original bytes for unchanged path-loaded files and falls back to semantic writing when emitter fields are modified.

---

*[Back to Home](Home)*
