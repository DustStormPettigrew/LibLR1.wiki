# PCB - Body Part Catalog

`BODYPART.PCB` defines minifig body-part registries used by racer configuration bytes and driver/body-part references.

## Top-Level Blocks

| Block ID | Hex | Type |
|---|---:|---|
| WdfFiles | `0x27` | `string[]` |
| Paths | `0x28` | `string[]` |
| Hats | `0x29` | `PCB_PartEntry[]` |
| Heads | `0x2A` | Header string + `PCB_PartEntry[]` |
| Chests | `0x2B` | Category/hook strings + `PCB_BodyEntry[]` |
| Legs | `0x2C` | Category/hook strings + `PCB_BodyEntry[]` |
| HatModels | `0x2D` | `string[]` |
| Selectors | `0x2E` | `string[]` |
| BodyParts | `0x2F` | `string[]` |

## Entry Types

`PCB_PartEntry` stores a name and set index. `PCB_BodyEntry` stores a name, unresolved `Unknown1`, and set index.

`ConfigBytes` in LRS records are direct zero-based indices into the ordered body-part arrays. See [ConfigBytes mapping](ConfigBytes-Mapping).

## Read/Write Support

Read/write. Path-loaded files preserve original bytes on no-change save; edited files use the LibLR1 semantic writer.

Installed validation: `--small-family-formats` covers `MENUDATA\PARTDB\BODYPART.PCB` with 115 body-part entries.

---

*[Back to Home](Home)*
