# TGB — Track Gameplay

Optional track gameplay sidecar referenced from RAB `TrackGameplayRef` strings such as `racec0r1.tgf`, which resolve to installed `.TGB` files.

`_decompilation/LegoRacers_exe/analysis/binary_format_load_sites.md` identifies `.tgb` at `0043dd50 lr_load_tgb`. The loader is optional and gated by a nonzero byte at race context offset `0x1e2`.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Triggers | `0x27` | `TGB_Trigger` records |

## TGB_Trigger

| Property | Hex | Type |
|---|---|---|
| Position | `0x28` | `LRVector3` |
| CheckpointId | `0x29` | optional int |

## Encoding Note

Installed `.TGB` files use a compact token struct definition for the position payload. LibLR1 writes this compact layout so unmodified files round-trip byte-identically instead of expanding the decompressed token stream.

## Installed Coverage

`TrackGameplayRef` / `.TGB` is present in 5 of 14 installed race folders: `RACEC0R1`, `RACEC0R2`, `RACEC2R0`, `RACEC2R3`, and `RACEC3R0`.

## Read/Write Support

Read/write. Verified by the LibLR1 `--track-formats` tester across all 5 installed `.TGB` files: 6 trigger records round-trip byte-identically.

---

*[Back to Home](Home)*
