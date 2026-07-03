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
| Unknown34 | `0x34` | `Unknown34` | int | AI speed/class input; drives racer class/effect index path, not proven to be a physics speed multiplier |
| HatIndex | `0x35` | `HatIndex` | int | Index into PCB block `0x29` (hat body part) |
| HeadIndex | `0x36` | `HeadIndex` | int | Index into PCB block `0x2A` (head body part) |
| BodyIndex | `0x37` | `BodyIndex` | int | Index into PCB block `0x2B` (torso body part) |
| LegsIndex | `0x38` | `LegsIndex` | int | Index into PCB block `0x2C` (legs body part) |
| BossData | `0x3A` | `HasBossData`, `BossCircuit`, `BossTrack` | flag + int × 2 | Present only for bosses; circuit and track number for the boss encounter |

Property `0x32` is absent from all known driver entries.

## Stat Fields

`Stat1–Stat6` are AI action tuning parameters. Runtime tracing shows the game parser narrows them to bytes, applies a shared difficulty-scale normalization, and writes them to racer bytes `+0xD10` through `+0xD15`.

| DDB field | Runtime byte | Observed consumer | Conservative semantic name |
|---|---:|---|---|
| `Stat1` | `+0xD10` | AI action state 1 threshold | `AiActionGroup1Chance` |
| `Stat2` | `+0xD11` | AI action state 4 threshold, higher-special powerup path | `AiSpecialPowerupChance` |
| `Stat3` | `+0xD12` | AI action state 3 threshold; turbo effect path | `AiTurboChance` |
| `Stat4` | `+0xD13` | AI action state 2 threshold; shield effect path | `AiShieldChance` |
| `Stat5` | `+0xD14` | Initialized; no read site found in executable scan | `AiReservedStat5` |
| `Stat6` | `+0xD15` | Initialized; no read site found in executable scan | `AiReservedStat6` |

The normalization is:

```text
normalized = min(1.0, 0.20 + (stat * g_ai_stat_scale * 0.01))
runtimeByte = ftol(255.0 * normalized) & 0xFF
```

Do not label these fields as engine power, steering, grip, or other vehicle physics values without new runtime evidence.

## Body-Part Indices

`HatIndex`, `HeadIndex`, `BodyIndex`, and `LegsIndex` reference entries within BODYPART.PCB. PCB groups body parts into four typed blocks (`0x29` = hat, `0x2A` = head, `0x2B` = body, `0x2C` = legs); the index selects within the relevant block.

## Unknown34

Property `0x34` is present on every driver entry. Runtime tracing shows it feeds:

```text
racer[+0xD34] = 0x44C + (12 * Unknown34)
```

That value is converted into racer byte `+0xD17`, which is passed to the racer class/effect dispatcher. This supports a tentative `AiSpeedClass` or racer-class interpretation, but it is not direct evidence of a physics speed multiplier. The installed DDB contains values `1..6`; value `6` falls through the observed mapping table and needs runtime testing before tools rely on the apparent behavior.

## Read/Write Support

Read/write support is byte-identical for the 2 installed `.DDB` fixtures, covering 48 driver records.

---

*[Back to Home](Home)*
