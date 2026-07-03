# CEB - Cutscene Events

Cutscene event data. CEB files bind cutscene scene names, language/image/movie/sound/effect resources, and start/end event sequences.

## Top-Level Blocks

| Block ID | Hex | Type |
|---|---:|---|
| SceneNames | `0x27` | `string[]` |
| Languages | `0x28` | `string[]` |
| Images | `0x2A` | `string[]` |
| VertexColors | `0x2B` | `Dict<string, CEB_VertexColor>` |
| Sounds | `0x2F` | `Dict<string, CEB_Sound>` |
| Particles | `0x3C` | `Dict<string, CEB_Particle>` |
| TextDisplays | `0x3F` | `Dict<string, CEB_TextDisplay>` |
| Movies | `0x4D` | `Dict<string, CEB_Movie>` |
| StartEvents | `0x56` | Collidable dictionary of `CEB_Sequence` |
| EndEvents | `0x57` | Collidable dictionary of `CEB_Sequence` |
| CutsceneNames | `0x5C` | `string[]` |
| Effects | `0x60` | `Dict<string, CEB_Effect>` |

## Notes

Engine analysis shows support for an additional dormant token `0x36`, but the installed corpus has no structural shipped use of it. LibLR1 intentionally does not model token `0x36` yet because the payload shape is unproven. Treat it as unsupported for editor UI until a real or synthetic sample proves the payload shape.

## Read/Write Support

Read/write. Path-loaded files preserve original bytes on no-change save; edited files use the LibLR1 semantic writer.

Installed validation: `--small-family-formats` covers all 17 shipped CEB files and 451 start/end sequences.

---

*[Back to Home](Home)*
