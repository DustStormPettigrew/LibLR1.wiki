# SKB — Race Sky States

SKB defines named sky states and their timed color keyframes. The names below come from the matched 1999 `RaceSkyState` loader and color evaluator.

## Top-Level Blocks

| Token | Canonical LibLR1 property | Type | Meaning |
|---|---|---|---|
| `0x2C` | `States` | `Dictionary<string, SKB_Gradient>[]` | Ordered state dictionaries |
| `0x2D` | `InitialState` | string | State selected after loading |
| `0x2E` | `HeightOffset` | nullable float | Optional vertical sky-material offset |

Each state contains one or more keyed color keyframes:

| Token | Canonical keyframe property | Type |
|---|---|---|
| `0x28` | `DurationMs` | nullable int |
| `0x29` | `TopColor` | RGB `LRColor` |
| `0x2A` | `MiddleColor` | RGB `LRColor` |
| `0x2B` | `BottomColor` | RGB `LRColor` |

The runtime interpolates the three colors across `DurationMs` and applies them to the sky material. `HeightOffset` is not merely an editor-preview horizon guess; it is the matched source field name.

The former `Gradients`, `PreferredSet`, `UnknownFloat`, `HorizonOffset`, `UnknownInt`, and numbered `Color1`–`Color3` members remain available but are marked `[Obsolete]`.

## Read/Write Support

The ten-corpus matrix discovered, parsed, wrote, and byte-identically reproduced 71 SKB files with zero failures. The matched executable demonstrates loading and runtime defaults but contains no original SKB writer.

---

*[Back to Home](Home)*
