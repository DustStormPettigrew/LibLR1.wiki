# CDB — Cutscene

Cutscene sequence data. References WDB scenes and defines frame-based camera, model, event, and light sequences.

## Top-Level Blocks

| Block ID | Hex | Type |
|---|---|---|
| WDB refs | `0x28` | `string[]` |
| Cutscenes | `0x27` | `Dict<string, CDB_Cutscene>` |

## CDB_Cutscene Properties

| Property | Hex | Type |
|---|---|---|
| Speed | `0x3B` | int |
| Duration | `0x2C` | int |
| Cameras | `0x29` | `CDB_Camera[]` (collidable dict) |
| Models | `0x2E` | `CDB_Model[]` (collidable dict) |
| Events | `0x37` | `CDB_Event[]` (collidable dict) |
| Ambient Lights | `0x35` | `CDB_AmbientLight[]` (collidable dict) |
| Directional Lights | `0x3A` | `CDB_DirectionalLight[]` (collidable dict) |

Each sub-object has `StartFrame` (`0x2B`) and `Duration` (`0x2C`) properties for frame-based timing.

Uses `ReadCollidableDictionaryBlock` — keys may collide (same name used multiple times).

## Directional Light Unknown3C

Directional-light token `0x3C` is parsed as `Unknown3C`, a two-int payload. Installed validation sees 37 directional lights across the shipped CDB corpus; 3 carry `Unknown3C`, all with values `2,4`. The actual shipped fixture is `MENUDATA\CIRCUIT7\FR.CDB`: cutscene `FR` contains three colliding `Direct0` directional-light records with `Unknown3C=(2,4)`.

Keep this field conservative. Runtime RE shows the executable stores the two ints and marks the directional-light record as having the payload, but current evidence does not prove a visual name such as strobe or blink timing. Treat visual behavior as a follow-up RE/debug task before exposing editor behavior.

## Read/Write Support

Read/write. Path-loaded files preserve original bytes on no-change save; edited files use the LibLR1 semantic writer.

Installed validation: `--small-family-formats` covers 17 CDB files, 29 cutscene records, 37 directional lights, and 3 directional-light `Unknown3C` payloads.

---

*[Back to Home](Home)*
