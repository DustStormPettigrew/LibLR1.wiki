# MIB — Menu Input Bindings

MIB files define menu input and visual bindings. They are UI scaffold: dynamic racer-builder content comes from `CRSTMGR.LEB`, the active CSET, and `BODYPART.PCB` at runtime.

## File Grammar

Token `0x27` carries `ItemCount`. Each following section is a counted dictionary keyed by binding name:

```text
<section> [ <count> ] { <section> "name" { <binding body> } ... }
```

The canonical section names come from the matched 1999 `MenuBindingToken` enum and `MenuInputBindingTable` parser.

| Token | Canonical LibLR1 property | Record model |
|---|---|---|
| `0x37` | `RegionBindings` | `MIB_Item_37` |
| `0x38` | `ImageBindings` | `MIB_ImageItem_38` |
| `0x39` | `TextLabelBindings` | `MIB_TextItem_39` |
| `0x3A` | `FrameBindings` | `MIB_Item_3A` |
| `0x3B` | `ButtonBindings` | `MIB_Item_3B` |
| `0x3C` | `MultiStateBindings` | `MIB_MultiStateBinding` |
| `0x3D` | `HotspotBindings` | `MIB_Item_3D` |
| `0x3E` | `SelectorBindings` | `MIB_Item_3E` |
| `0x3F` | `ModelCarouselBindings` | `MIB_Item_3F` |
| `0x40` | `CompositeBindings` | `MIB_Item_40` |
| `0x42` | `SceneBindings` | `MIB_SceneItem_42` |
| `0x43` | `TextFieldBindings` | `MIB_TextFieldItem_43` |
| `0x45` | `SceneRefBindings` | `MIB_SceneItem_45` |
| `0x46` | `TextButtonBindings` | `MIB_TextButtonItem_46` |

Tokens through `0x45` are in the matched base parser. `0x46` is handled by the matched derived game-screen button-binding parser and remains a distinct model from `TextFieldBindings`.

## Multi-State Binding (`0x3C`)

The matched native record has six visual states. A multi-state binding may contain:

- up to three token-`0x28` image layers, each with exactly six image names;
- one token-`0x29` set of exactly six font names;
- the shared icon fields, including six state colors and five sound IDs.

LibLR1 reads more than three image layers so a malformed or extended file remains inspectable, but writing rejects more than the native three-layer capacity. This is the project-wide read-tolerant/write-strict policy.

## Shared Layout and Icon Fields

Token `0x36` opens the common position/layout body. Confirmed shared fields include the `0x2F` four-integer rectangle and `0x31` parent reference. Token `0x32` sets a runtime layout flag, but its visible behavior remains unresolved and its nested field name stays conservative.

Icon-derived records share six ARGB state colors, five sound IDs, a help-string ID, a name/reference, and attachment fields. Longer descriptions of fields whose visible behavior is not proven remain in [Unknowns Audit](Unknowns-Audit).

## Runtime-Populated References

Not every reference must resolve to another binding in the same file. These shipped slots are populated by game code and are exposed through `MIB.UnresolvedReferences` rather than treated as parser errors:

- `DRVRLICE.MIB: cam`
- `EDITDRVR.MIB: cbset`
- `GARAGE.MIB: racer`
- `MAINMENU.MIB: tt`
- `PICKRCR.MIB: racer`

## Compatibility Names

The prior `ItemsXX`, `ImageItems`, `TextItems`, `Scene42Items`, `Scene45Items`, and `TextButtonItems` properties remain available but are marked `[Obsolete]`. New consumers should use `ItemCount` and the source-named binding properties. Several nested record class names remain token-shaped where the matched source has not yet justified a safe public-type migration.

## Read/Write Support

LibLR1 preserves unchanged path-loaded files byte-identically and semantically writes edited bindings. The ten-corpus reconciliation matrix discovered, parsed, wrote, and byte-identically reproduced 173 MIB files with zero failures. Synthetic coverage exercises the otherwise absent `0x3C` multi-state branch and its writer limits.

---

*[Back to Home](Home)*
