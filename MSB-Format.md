# MSB — Menu Style

Menu style definitions used alongside MIB layout files. MSB records bind named sprites, fonts, colors, rectangles, and shared layout presets used by menu controls.

## Top-Level Blocks

| Block ID | Hex | Type |
|---|---|---|
| StyleId | `0x27` | int |
| Images | `0x32` | `Dict<string, MSB_Image>` |
| TextStyles | `0x33` | `Dict<string, MSB_TextStyle>` |
| ImageBoxes | `0x34` | `Dict<string, MSB_ImageBox>` |
| Icons | `0x35` | `Dict<string, MSB_Icon>` |
| IconGroups | `0x36` | `Dict<string, MSB_IconGroup>`; LibLR1-supported and native/synthetically validated, but unobserved in shipped files |
| Scenes | `0x37` | `Dict<string, MSB_Scene>` |
| PieceSets | `0x38` | `Dict<string, MSB_PieceSet>` |
| PartContainers | `0x39` | `Dict<string, MSB_PartContainer>` |
| Sliders | `0x3B` | `Dict<string, MSB_Slider>` |
| TextEdits | `0x3D` | named `0x3A` layout records |
| Buttons | `0x3E` | `Dict<string, MSB_Button>` |

## Shared Layout Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Colors | `0x2A` | int list | Packed/color values |
| Dimensions | `0x2B` | int list | Layout dimensions |
| Offsets | `0x2C` | int list | Rect/offset data |
| Scale | `0x2D` | int | Scale or spacing parameter |

## Notes

- Text styles use font `0x29`, color `0x2A`, optional alignment `0x2E`, and parameter `0x2F`.
- Buttons use bindings `0x28`, fonts `0x29`, colors `0x2A`, alignment `0x2E`, and layout `0x3A`.
- The installed corpus covers 9 `.MSB` files. The EXE also dispatches a `0x36` section with three binding groups, optional font refs, a rect, and layout. LibLR1 supports this native shape through synthetic validation, but no shipped MSB file uses it.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 9 shipped `.MSB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when style fields are modified. Parser support includes the native `0x36` section shape.

---

*[Back to Home](Home)*
