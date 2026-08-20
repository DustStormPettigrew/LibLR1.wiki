# WDB — 3D Scene

Scene graph format. The central composition file that ties together all other 3D assets. Marked as "WORK IN PROGRESS" in source.

## Top-Level Blocks (Asset References)

These are string arrays referencing other files by name:

| Block ID | Hex | Type | Referenced Format |
|---|---|---|---|
| TDB refs | `0x27` | `string[]` | Texture databases |
| MDB refs | `0x28` | `string[]` | Material databases |
| ADB refs | `0x29` | `string[]` | Animation databases |
| GDB refs | `0x2A` | `string[]` | 3D models |
| GDB2 refs | `0x2B` | `string[]` | 3D models (secondary set) |
| SDB refs | `0x2C` | `string[]` | Skeleton structures |
| BDB refs | `0x2D` | `string[]` | Bounding data |
| MAB refs | `0x3D` | `string[]` | Material animations |
| BVB refs | `0x40` | `string[]` | Collision meshes |

## Top-Level Blocks (Scene Objects)

| Block ID | Hex | Type | Description |
|---|---|---|---|
| Static Models | `0x2E` | `Dict<string, WDB_StaticModel>` | Positioned GDB models |
| Animated Models | `0x2F` | `Dict<string, WDB_AnimatedModel>` | Models with ADB/SDB animation |
| BDB Models | `0x30` | `Dict<string, WDB_BDBModel>` | Models with bounding data |
| Billboard Sprites | `0x37` | `WDB_Billboard[]` | Camera-facing sprites |
| BVB Models | `0x41` | `Dict<string, WDB_BVBModel>` | Collision mesh instances |
| Cameras | `0x43` | `Dict<string, WDB_Camera>` | Camera definitions |
| Ambient Lights | `0x48` | `Dict<string, WDB_AmbientLight>` | Ambient lighting |
| Directional Lights | `0x49` | `Dict<string, WDB_DirectionalLight>` | Directional lighting |

## WDB_Billboard

Billboard sprites are camera-facing textured sprites. LibLR1 keeps the original token-shaped fields and exposes conservative aliases for editor-facing size and culling behavior.

| Property | Hex | LibLR1 Raw Field | Alias | Type | Notes |
|---|---|---|---|---|---|
| Position | `0x31` | `Position` | — | LRVector3 | World position |
| Axis / pivot vector | `0x38` | `Unknown38` | `PivotAxis` | LRVector3 | Shipped values are usually `0,0,1`; absent on 7 / 139 installed billboards. |
| Texture | `0x39` | `TextureName` | — | string | Texture/material name |
| Width | `0x3A` | `Unknown3A` | `Width` | float | Non-zero for all 139 installed billboards. |
| Height | `0x3B` | `Unknown3B` | `Height` | float | Non-zero for all 139 installed billboards. |
| Cull radius | `0x3C` | `Unknown3C` | `CullRadius` | float | Installed range is 300-2000. |
| Extra int pair | `0x2B` | `Unknown2B_A/B` | — | 2 x int | Structural only. Runtime reader stages the pair as two shorts with a presence flag; shipped validation has zero non-zero uses across 139 installed billboards. A synthetic first-pass edit showed the first value can trigger the fatal popup `Illegal mat assign reference` when changed away from `0`; the second value had no obvious effect. Trace that error path before naming. |
| Extra int pair | `0x3E` | `Unknown3E_A/B` | — | 2 x int | Structural only. Runtime reader stages the pair as two shorts with a presence word; shipped validation has one non-zero use in `GAMEDATA\RACEC0R3\MGMMN.WDB` billboard index `3`, values `(0, 1)`, with no traced consumer. First-pass visual testing on the driller / `LEGO0.BMP` billboard found no animation or visible state change when removing the token or editing values; `(0,1)` was the only valid observed combination. |

## Common Object Properties

Most scene objects share these properties:

| Property ID | Hex | Type | Description |
|---|---|---|---|
| Position | `0x31` | LRVector3 | World position |
| Rotation | `0x32` | 2 × LRVector3 | Forward vector + up vector |

Track Editor derives the missing right axis from `RotationUp x RotationFwd`. When the forward/up vectors are longer than unit length, their length is treated as object placement scale; this preserves scaled shipped objects such as `RACEC1R1\TITTRK.WDB` entries with vector lengths `3.5`, `4.5`, and `5.25`.

## Model Reference Switch Distance

Static, animated, and BDB model reference records keep raw `Unknown` floats and expose a non-breaking `ModelSwitchDistance` alias. Runtime post-load squares this file value into a render-object switch threshold and stores it beside the referenced model runtime pointer. Alternate references are inserted in sorted threshold order.

Negative shipped values are treated as an effectively unlimited switch threshold at runtime. This names the shared switch-distance field, not a value-specific visual LOD policy.

## WDB_StaticModel

References a GDB by index + `ModelSwitchDistance`. Properties: Position, Rotation, material animation bindings, texture scroll rates, Unknown_42 (bool flag).

LibLR1 accepts token `0x35` as raw `Unknown_35` for compatibility, but the traced runtime static-model loader does not consume this token. No shipped static model has a non-zero value.

## Object Material Animation Bindings

Static, animated, and BDB model records may carry token `0x3E`. LibLR1 keeps the raw `Unknown_3E` array and exposes the non-breaking `MaterialAnimationBindings` alias. Each `WDB_Unknown3E` entry also keeps raw `Unknown1`-`Unknown4` fields with these aliases:

| Raw Field | Alias | Evidence |
|---|---|---|
| `Unknown1` | `IndexMAB` | Bounds-checked against the WDB MAB reference count and used to fetch the runtime MAB resource. |
| `Unknown2` | `AnimationIndex` | Selects a 0x18-byte animation record inside the chosen MAB resource. |
| `Unknown3` | `MaterialIndex` | Stored as the target material index used when the MAB update writes a material-frame value. |
| `Unknown4` | `MaterialTargetSlot` | Selects the per-model material target slot; all shipped bindings currently use slot `0`. |

Installed validation sees 28 shipped bindings: 15 static, 11 animated, and 2 BDB model entries. No visual value-specific behavior is inferred beyond the runtime material-animation binding path.

## Object Texture Scroll Rates

Static and animated model records may carry token `0x3F`. LibLR1 keeps raw `Unknown_3F` / `Unknown1` / `Unknown2` and exposes non-breaking aliases:

| Raw Field | Alias | Evidence |
|---|---|---|
| `Unknown_3F` | `TextureScrollRates` | WDB post-load passes token `0x3F` floats to render-object texture scroll-rate setters. |
| `Unknown1` | `TextureScrollRateU` | Stored as the render-object U scroll rate and accumulated into the U texture offset each tick. |
| `Unknown2` | `TextureScrollRateV` | Stored as the render-object V scroll rate and accumulated into the V texture offset each tick. |

The render-object draw path uses the accumulated U/V offsets when non-zero. Installed validation sees 141 shipped texture-scroll records: 68 static and 73 animated model entries. Shipped names include water, lava, flags, beams, warp, turbo, shield, and powerup effects. This supports U/V texture scroll rates, not value-specific material or effect names.

## WDB_AnimatedModel

References GDB+ADB+SDB (or ADB+SDB without GDB) plus `ModelSwitchDistance`.

| Property | Hex | LibLR1 Raw Field | Alias | Type | Notes |
|---|---|---|---|---|---|
| Initial animation selector | `0x35` | `Unknown_35` | `AnimationSelector` | int | Runtime accepts an int or string payload and resolves it to an animation index, then calls `lr_process_renderer_0047fcb0` and sets runtime animation flag `0x10000`. LibLR1 currently preserves the shipped int form. Only one shipped non-zero int is known: `adshtct1` in `RACEC0R2\TEST.WDB` uses value `3`, observed downstream as shot-counter shortcut behavior. Other values are not named. |

Token `0x35` is not proven as a generic interaction mode, weapon-hit callback selector, or shortcut-trigger enum. Do not add value-specific enums without stronger runtime/debug evidence.

`WDB_Camera` also uses token `0x35` as `AnimationSelector` for the linked animated model, but all installed camera values are zero. `WDB_BDBModel` and `WDB_BVBModel` keep raw `Unknown_35` compatibility support in LibLR1; their traced runtime loaders do not consume token `0x35`.

Animated token `0x4C` remains raw `Unknown_4C`. Runtime post-load copies it to render-object flag bit `0x4`; the traced draw method selects renderer slot `0xA4` instead of normal slot `0x94` when texture offsets are zero. Only two shipped award-menu objects use it (`MENUDATA\C_AWARD1\1STPLACE.WDB` `gold` and `MENUDATA\C_AWARD2\TWO.WDB` `silver`), so the final visual behavior name is not promoted.

Model token `0x42` remains raw `Unknown_42`. Runtime post-load copies it to render-object flag bit `0x2`, but this pass did not find a concrete render/update branch for that bit. Installed corpus uses it 59 times: 17 static models, 28 animated models, and all 14 BDB models. First-pass visual testing found no visible change when removing a tested `k_42` token, so this remains a Ghidra trace target rather than a name-promotion candidate.

## Remaining Visual Checks

WDB is closed for Ghidra/corpus evidence. These fields stay raw until a visual fixture proves behavior:

| Raw field | Fixture | Hypothesis | Expected visual outcome |
|---|---|---|---|
| `Unknown_42` | Toggle on representative BDB track entries plus static/animated examples such as `MGMMN.WDB` `mmlava`, `RACEC1R2\TEST.WDB` `pool`/`wtrfall`, and `RACEC3R0\BACKGRD.WDB` `planet`. | Renderer hint consumed inside the normal renderer slot, possibly lighting, sorting, fog, culling, or material state. | First-pass removal showed no visible difference on the tested target. Keep raw unless a later target shows object-local rendering change or Ghidra isolates bit `0x2` behavior. |
| `Unknown_4C` | Toggle on award `gold` and `silver`. | Special zero-offset draw path for award models. | Gold/silver should lose or gain sheen, overlay, blending, or sorting differences. If pixels are identical, keep raw. |
| `Unknown3E_A/B` | Toggle the one shipped `(0, 1)` billboard in `RACEC0R3\MGMMN.WDB`, index `3`. | Billboard variant/frame/orientation hint. | First-pass removal/value edits showed no visible animation or state change. Keep raw as staged-only unless Ghidra finds a later consumer. |
| `Unknown2B_A/B` | Approved synthetic visible billboard with non-zero pair. | Dormant extra billboard mode pair. | First-pass synthetic edit showed the first value can trigger `Illegal mat assign reference`; the second value had no obvious effect. Trace the material-assignment error/reference path before naming. |

Follow-up: token `0x35` should get a focused RE/debug pass before any value-specific enum names are surfaced. The observed value `3` should remain a shipped-object behavior note, not a named enum member.

## WDB_Camera

| Property | Hex | Type |
|---|---|---|
| Near Plane | `0x45` | float |
| Far Plane | `0x46` | float |
| FOV | `0x47` | float |
| Model ref | `0x2F` | AnimatedModelId + BoneId |

## WDB_AmbientLight / WDB_DirectionalLight

| Property | Hex | Type |
|---|---|---|
| Light Color | `0x4A` | LRColor (RGB, no alpha) |
| Light Direction | `0x4B` | LRVector3 (directional only) |

## Read/Write Support

Read/write. Path-loaded files preserve original bytes on no-change save; edited files use the LibLR1 semantic writer.

Installed validation: `--scene-geometry-formats` covers all 133 shipped WDB files, including 527 static models, 394 animated models, 139 billboards, and 46 cameras.

---

*[Back to Home](Home)*
