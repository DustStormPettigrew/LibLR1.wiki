# DDB — NPC Driver List

AI opponent driver definitions. Each driver entry is keyed by a name string and carries model/asset references, AI stat integers, body-part indices for PCB lookup, and an optional boss data block.

## Top-Level Block

| Block ID | Hex | Type | Field |
|---|---|---|---|
| Drivers | `0x27` | `Dict<string, DDB_Driver>` | `Drivers` |

## DDB_Driver Properties

| Property | Hex | Field | Type | Description |
|---|---|---|---|---|
| ModelRef1 | `0x28` | `ModelRef1` | string | First model reference (purpose unresolved) |
| SkeletonModel | `0x29` | `SkeletonModel` | string | Driver skeleton / animation model |
| ModelRef2 | `0x2A` | `ModelRef2` | string | Second model reference (purpose unresolved) |
| AssetPrefix | `0x2B` | `AssetPrefix` | string | Directory / filename prefix for driver assets |
| Stat1 | `0x2C` | `Stat1` | int | AI stat integer (see below) |
| Stat2 | `0x2D` | `Stat2` | int | AI stat integer |
| Stat3 | `0x2E` | `Stat3` | int | AI stat integer |
| Stat4 | `0x2F` | `Stat4` | int | AI stat integer |
| Stat5 | `0x30` | `Stat5` | int | AI stat integer |
| Stat6 | `0x31` | `Stat6` | int | AI stat integer |
| DriverId | `0x33` | `DriverId` | int | Identity index used by other formats to reference this driver |
| Unknown34 | `0x34` | `Unknown34` | int | Integer property; does not cleanly map to circuit number; semantics unresolved |
| HatIndex | `0x35` | `HatIndex` | int | Index into PCB block `0x29` (hat body part) |
| HeadIndex | `0x36` | `HeadIndex` | int | Index into PCB block `0x2A` (head body part) |
| BodyIndex | `0x37` | `BodyIndex` | int | Index into PCB block `0x2B` (torso body part) |
| LegsIndex | `0x38` | `LegsIndex` | int | Index into PCB block `0x2C` (legs body part) |
| BossData | `0x3A` | `HasBossData`, `BossCircuit`, `BossTrack` | flag + int × 2 | Present only for bosses; circuit and track number for the boss encounter |

Property `0x32` is absent from all known driver entries.

## Stat Fields

`Stat1–Stat6` are AI tuning parameters. Exact semantics (speed, aggression, difficulty multiplier, rubber-banding, etc.) require runtime mutation testing to resolve. The TODO note in `DDB.cs` is intentional.

## Body-Part Indices

`HatIndex`, `HeadIndex`, `BodyIndex`, and `LegsIndex` reference entries within BODYPART.PCB. PCB groups body parts into four typed blocks (`0x29` = hat, `0x2A` = head, `0x2B` = body, `0x2C` = legs); the index selects within the relevant block.

## Unknown34

Property `0x34` is present on every driver entry but the value does not cleanly match circuit number (1–6). Semantics are unresolved.

## Read/Write Support

Full round-trip.

---

*[Back to Home](Home)*
