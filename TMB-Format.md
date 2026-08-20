# TMB - Track Material Physics

Track material physics sidecar referenced from RAB `TrackMaterial` strings such as `racec0r0.tmt`, which resolve to `.TMB` files on disk.

## Top-Level Blocks

| Block ID | Hex | Type | Description |
|---|---|---|---|
| Materials | `0x27` | `Dict<string, TMB_Material>` | Named material records |

## Material Properties

The parser preserves property order and original integer token widths. Most properties remain token-based, but runtime contact tracing confirms one non-breaking alias:

- `0x2A` is `ContactEventId`: when a car contacts a material whose MDB material record is attached to a TMB record, the contact dispatcher passes this value to EVB-style event activation/clear helpers.
- `0x38` is exposed as `HasProjectilePassThroughFlag`: the projectile/world collision query treats materials with this flag as projectile-transparent / pass-through. This does not make the material nonblocking for racers by itself.
- `0x39` is exposed as `HasContactStateFlag`: the material contact dispatcher checks this flag and copies a vehicle state byte. The final gameplay meaning of that state byte is still unresolved, so this stays a conservative flag alias.

| Property | Hex | Type |
|---|---|---|
| Property28 | `0x28` | int |
| Property29 | `0x29` | int |
| Property2A / ContactEventId | `0x2A` | int |
| Property2B | `0x2B` | int |
| Property2C | `0x2C` | LRVector3 |
| Property2D | `0x2D` | LRVector3 |
| Property2E | `0x2E` | int |
| Property2F | `0x2F` | int |
| Property30 | `0x30` | int |
| Property31 | `0x31` | string |
| Property32 | `0x32` | float |
| Property33 | `0x33` | float |
| Property34 | `0x34` | float |
| Property35 | `0x35` | float |
| Property36 | `0x36` | float |
| Flag37 | `0x37` | flag |
| Flag38 / HasProjectilePassThroughFlag | `0x38` | flag |
| Flag39 / HasContactStateFlag | `0x39` | flag |

Runtime details:

- RAB `TrackMaterial` strings load a `.TMB` table during race setup.
- Track material names are matched against mesh/material names and the matching TMB record is stored on the material runtime object.
- The projectile collision path uses `HasProjectilePassThroughFlag` (`0x38`).
- The contact path uses `ContactEventId` (`0x2A`) and `HasContactStateFlag` (`0x39`).
- Vectors `0x2C` and `0x2D` are Y-mirrored by the native loader when the mirrored-load flag is set, but their final gameplay role is not named yet.

Observed material-name roles:

- `startfin` is the usual start/finish contact material; `RACEC0R0` uses `rkstan` for that same role, matching `STARTFIN.BVB` / `STARTFIN.MDB`.
- `in` and `out` are checkpoint contact materials.
- `RACEC0R3` `mmcolas1`-`mmcolas6` are shield-effect contacts in the asteroid/magma section. They use `ContactEventId` values `70`-`75` and trigger six different shield effects when the player bumps into them.
- `go_thru` is static projectile transparency / projectile pass-through. It has flag `0x38` only across observed shipped instances and is not the dynamically removed shortcut blocker.
- `RACEC0R1` `shootme` and `RACEC2R3` `doorcol` are generic HZB token `0x34` single-hit destructibles. Their TMB records use token `0x2B` event ids (`7` and `2` respectively), and the destructible runtime makes the registered collision ignored by setting material flags rather than unregistering the collision mesh.
- `RACEC0R0` `good` / `bad` use `ContactEventId` values `150` / `151` and cross-reference to `CHCKPT00.BVB` / `CHCKPT00.MDB`, but their exact event behavior is still unresolved.

Installed-corpus validation currently sees 14 TMB files, 46 `ContactEventId` properties, 49 `HasProjectilePassThroughFlag` properties, and one `HasContactStateFlag` property (`GAMEDATA\TEST\TEST.TMB::exit`). Other property ids remain token-shaped pending stronger consumers or gameplay tests.

## Read/Write Support

Read/write. Verified by the LibLR1 tester across all 14 installed `.TMB` files.

---

*[Back to Home](Home)*
