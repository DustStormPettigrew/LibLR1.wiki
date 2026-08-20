# TRB — Trigger List

TRB stores race trigger records. `ENVIRON.TRB` and `MAINTRIG.TRB` use the same on-disk grammar even though the game constructs different runtime record sizes for their ambient and scripted paths. `NEWTRIG.TRB` is a shipped development-era variant used on one track.

## Top-Level Block

| Token | Canonical LibLR1 property | Type |
|---|---|---|
| `0x27` | `Triggers` | `TRB_Unknown27[]` |

The nested class remains token-shaped because three uncommon fields are still unresolved, but its source-backed members have canonical names.

## Trigger Properties

| Token | LibLR1 property | Type | Evidence status |
|---|---|---|---|
| `0x29` | `Position` | `LRVector3` | Matched |
| `0x2A` | `Radius` | float | Matched |
| `0x2B` | `EventId` | int | Matched source name; stored as a full 32-bit value |
| `0x2C` | `UnusedFlag2C` | flag | Loader-tolerated, absent from shipped records; selects a different runtime scheduler request |
| `0x2D` | `Name` | string | Supported by the scripted trigger path; final source role remains unresolved in LibLR1 |
| `0x2E` | `UnusedInt2E` | int | Present in one previously inventoried `NEWTRIG.TRB` record; final role unresolved |
| `0x2F` | `MirrorRegistration` | flag | Matched source name |

The prior `Int2B` and `Bool2F` members remain as binary-compatible public storage fields but are marked `[Obsolete]`. New code should use `EventId` and `MirrorRegistration`. `Unknown27` is likewise deprecated in favor of `Triggers`.

## Runtime Loading

The matched `TriggerList::Load` and `ParseTrigger` paths parse the shared position, radius, event, and mirror-registration fields. The main scripted path additionally handles the uncommon name and integer fields before delegating common properties.

Mirrored race loading negates the position's Y component while building runtime records. LibLR1 preserves the file-space position rather than baking a runtime load parameter into the document.

`ENVIRON.TRB` is loaded into a lighter ambient runtime structure. `MAINTRIG.TRB` and `NEWTRIG.TRB` use the larger scripted structure, including name-to-dispatcher resolution. This is a runtime distinction, not a second TRB file format.

## Residual Uncertainty

Tokens `0x2C` through `0x2E` remain deliberately conservative. Corpus presence and local runtime tracing show their shapes, but matched source does not yet justify stronger public meanings. They should remain visible in inspection tools and are rejected for novel write combinations that violate the modeled grammar.

## Read/Write Support

Unchanged path-loaded files preserve their original bytes. Edited files use the source-backed semantic writer. Unknown tokens are retained for inspection by the common read-tolerant path, but unknown-bearing documents cannot be written until the token is removed or modeled.

The ten-corpus matrix discovered, parsed, wrote, and byte-identically reproduced 142 TRB files with zero failures.

---

*[Back to Home](Home)*
