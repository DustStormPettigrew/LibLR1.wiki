# CDB Frame Events

This page records the matched 1999 `CutsceneDefinition::Frame` grammar. It is the source-facing companion to the general CDB page.

## Root shape

| Token | Source name | Binary shape |
|---|---|---|
| `0x28` | `worlds` / `WorldNames` | Non-empty counted array of world database names |
| `0x27` | `frames` / `Frames` | Non-empty counted collection of named `Frame` records |

Token `0x27` has two structural roles. At the root it begins the counted Frames collection. Inside that collection, every named entry begins with another `0x27`, followed by the Frame name and its property block. The outer count is the number of Frame records, not a separate cutscene-count property.

World, Frame, event, camera, and named model references are limited to eight characters by `ReadStringWithMaxLength(8)` in the matched loader.

## Frame properties

| Token | Source-shaped LibLR1 name | Meaning |
|---|---|---|
| `0x3B` | `FrameRate` | Initializes both runtime frame rate and playback rate; defaults to 30 when absent |
| `0x2C` | `FrameCount` | Total Frame length; if zero or absent, the runtime derives it from the greatest camera-event end frame |
| `0x29` | `CameraEvents` | Non-empty counted named `CameraEvent` records |
| `0x2E` | `ModelEvents` | Non-empty counted named `ModelEvent` records |
| `0x37` | `TransformEvents` | Non-empty counted named `TransformEvent` records |
| `0x35` | `AmbientLightEvents` | Non-empty counted named `AmbientLightEvent` records |
| `0x3A` | `DirectionalLightEvents` | Non-empty counted named `DirectionalLightEvent` records |

All Frame properties are independently optional and token-order independent. LibLR1 records explicit presence and original property order. A new document uses a deterministic canonical order, while a parsed sparse/reordered document keeps its existing shape after semantic write.

No identified corpus contains a token outside the matched grammar. LibLR1 fails the read when it encounters one rather than guessing its payload shape and risking a destructive rewrite.

## Shared event timing

Every event family uses:

| Token | Name | Runtime behavior |
|---|---|---|
| `0x2B` | `StartFrame` | Event start frame; defaults to zero |
| `0x2C` | `Duration` | Stored duration; defaults to zero |

The matched parser computes `EndFrame = StartFrame + Duration` for every event family. The former LibLR1 light property named `EndFrame` represented the raw `0x2C` value and was therefore mislabeled. `Duration` is now canonical; compatibility aliases preserve the former raw-value behavior where possible.

## CameraEvent

| Token | Field |
|---|---|
| `0x2A` | `CameraName` |
| `0x2B` | `StartFrame` |
| `0x2C` | `Duration` |
| `0x2D` | `AnimationIndex` |

`AnimationIndex` defaults to `-1`. When non-negative, the runtime starts that animation on the camera's tracked entity.

## ModelEvent

The model reference is a tagged union. The last model-reference token parsed selects the active variant.

| Token | `ModelRefType` | Payload |
|---|---|---|
| `0x2F` | `StaticModel` | Eight-character model name |
| `0x30` | `JointedModel` | Eight-character jointed-model name |
| `0x31` | `BspModel` | Eight-character BSP-model name |
| `0x32` | `IndexedModel` | Resource index, model index |

Other ModelEvent properties are:

| Token | Field | Shape |
|---|---|---|
| `0x2B` | `StartFrame` | Integer |
| `0x2C` | `Duration` | Integer |
| `0x2D` | `AnimationIndex` | Integer; defaults to `-1` |
| `0x33` | `Location` | Three floats; runtime default `(0, 0, 0)` |
| `0x34` | `Direction`, `Up` | Six floats; runtime defaults `(1, 0, 0)` and `(0, 0, 1)` |
| `0x36` | `MaterialAnimationRefs` | Non-empty counted array of five-integer records |

Each material-animation reference contains `ResourceIndex`, `AnimationIndex`, `ItemIndex`, `StartParameter0x14`, and `MaterialTableIndex`. The fourth source field is only known by its structure offset, so the name deliberately retains `0x14` rather than assigning speculative semantics.

## TransformEvent

| Token | Field | Shape |
|---|---|---|
| `0x2B` | `StartFrame` | Integer |
| `0x2C` | `Duration` | Integer |
| `0x33` | `Position` | Three floats; runtime default `(0, 0, 0)` |
| `0x34` | `Direction`, `Up` | Six floats; runtime defaults `(1, 0, 0)` and `(0, 0, 1)` |

## Light events

Both light families accept `StartFrame`, `Duration`, RGB color (`0x38`), and blink timing (`0x3C`). Directional lights additionally accept a three-float direction (`0x39`).

The RGB values are stored as integers but narrowed to bytes by the runtime. LibLR1 preserves the disk integers and exposes a byte-narrowed `RuntimeColor` projection.

Blink timing is a pair of integers: on frames and off frames. The runtime multiplies each by approximately `33.333328` to obtain milliseconds. The former `Unknown3C` name is retained as an obsolete compatibility view.

## Evidence and coverage

The authoritative functions are matched in `LEGORacers/src/menu/runtime/cutscenedefinition.cpp`: ModelEvent parse at lines 77–159, CameraEvent at 328–370, directional light at 407–472, ambient light at 608–665, Frame parsing and event collections at 710–972, root loading at 1366–1523, and TransformEvent at 1643–1688. The matched declarations and token enum are in `LEGORacers/include/menu/runtime/cutscenedefinition.h`.

The durable corpus matrix validates 89 CDB files: 34 in the installed unidentified tree, 17 each in the identified 1999, 2001, and portable JAM corpora, and 4 in the demo JAM corpus. All 89 parse, write, reload, compare byte-identically, and compare model-equivalently.

The installed tree contains 58 Frames, 82 camera events, 918 model events, 394 transform events, 230 ambient-light events, and 74 directional-light events. Model references comprise 194 static, 716 jointed, and 8 indexed references. No identified corpus contains a BSP reference; the matched BSP branch is covered by a focused synthetic fixture. Six installed light events contain blink timing.

No original CDB writer path or verified 2001 loader delta has been demonstrated.

---

*[Back to CDB](CDB-Format)*
