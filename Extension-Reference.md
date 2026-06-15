# Extension Reference

File extensions used by LEGO Racers binary formats and the RAB loading convention.

## Source/Binary Extension Convention

RAB string references use a "source/header" extension rather than the on-disk compiled extension. The pattern is consistent: the source extension ends in a letter other than `B`, and the compiled on-disk file ends in `B`.

| Source/Logical Ext | On-Disk Binary Ext | Format Class | Notes |
|---|---|---|---|
| `.wdf` | `.WDB` | `WDB` | World / scene data |
| `.emt` | `.EMB` | `EMB` | Particle emitter list |
| `.evt` | `.EVB` | `EVB` | Event script |
| `.trg` | `.TRB` | `TRB` | Trigger data |
| `.tim` | `.TIB` | `TIB` | Timer data |
| `.cpf` | `.CPB` | `CPB` | Checkpoint layout |
| `.sky` | `.SKB` | `SKB` | Skybox gradient |
| `.fdf` | `.FDB` | `FDB` | Font database |
| `.sps` | `.SPB` | `SPB` | Start positions |
| `.hzd` | `.HZB` | `HZB` | Hazard data |
| `.tmt` | `.TMB` | *(no class)* | Track material physics. Confirmed via RAB corpus: `racecXrY.tmt` → `TMB` across all 14 tracks. |
| `.tgf` | `.TGB` | `TGB` | Track gameplay sidecar. Present in a subset of tracks only. |
| `.pth` | `.PTB` | *(no class)* | Path data. **TODO**: no loose `.PTB` found in install; JAM-resident suspected. No parser class exists. Confirmed as a RAB string ref across all 14 tracks via `03-Track-Loading-Graph.md`. |
| `.tob` | `.TOB` | *(no class)* | Track objects. **TODO**: no loose `.TOB` found in install; JAM-resident suspected. No parser class exists. Confirmed as a RAB string ref across all 14 tracks via `03-Track-Loading-Graph.md`. |

### Implicit Extension References

Some RAB string refs carry no extension at all (e.g. `collide`, `chckpt00`, `general`). The game resolves these by trying both the `*F` and `*B` forms of a context-specific extension.

### PWF/PWB and MAF/MAB

The powerup files use the same `*F` / `*B` split for `.pwf` → `.PWB` and `.maf` → `.MAB`, extending the pattern to all format families.

## Extensions by Category

### In install, with LibLR1 class

| Ext | Format | Count in install |
|---|---|---|
| `.ADB` | Skeletal Animation | 421 |
| `.BDB` | Bounding Data | 14 |
| `.BMP` | Bitmap | 1625 |
| `.BVB` | Collision Mesh | 45 |
| `.CCB` | NPC Car List | 2 |
| `.CDB` | Cutscene | 17 |
| `.CEB` | Cutscene Events | 17 |
| `.CMB` | *(unknown)* | 2 |
| `.CPB` | Checkpoint Layout | 13 |
| `.CRB` | Circuit Listing | 1 |
| `.DDB` | NPC Driver List | 2 |
| `.EMB` | Particle Emitters | 17 |
| `.EVB` | Event Script | 14 |
| `.FDB` | Font Database | 22 |
| `.GCB` | Compact Geometry | 2 |
| `.GDB` | 3D Model | 812 |
| `.GHB` | Ghost Path | 12 |
| `.HZB` | Hazard Data | 14 |
| `.IDB` | 2D Image List | 23 |
| `.LEB` | Lego Brick List | 16 |
| `.LSB` | Loading Screen | 14 |
| `.MAB` | Material Animations | 42 |
| `.MDB` | Material List | 208 |
| `.MIB` | Menu Interface | 31 |
| `.MSB` | *(unknown)* | 9 |
| `.PCB` | *(unknown)* | 1 |
| `.PWB` | Powerup Layout | 26 |
| `.RAB` | Track Header | 14 |
| `.RCB` | Race Listing | 1 |
| `.RRB` | NPC Path | 208 |
| `.SDB` | Skeleton Structure | 417 |
| `.SKB` | Skybox Gradient | 14 |
| `.SPB` | Start Positions | 14 |
| `.SRF` | String Resources | 199 |
| `.TDB` | Texture List | 162 |
| `.TGB` | Track Gameplay | 5 |
| `.TIB` | Timer Data | 14 |
| `.TMB` | Material Physics | 14 |
| `.TRB` | Trigger Data | 28 |
| `.WDB` | 3D Scene | 133 |

### In install, no LibLR1 class

| Ext | Count | Notes |
|---|---|---|
| `.LRS` | 12 | Likely save/leaderboard format |
| `.IMA` | 2 | Unknown |
| `.GZF` | 1 | Unknown |
| `.PLY` | 4 | Possibly an export/mesh format |
| `.TUN` | 51 | Audio sequence/timing files |
| `.SBK` | 63 | Sound bank (referenced from RAB; see [Sound Banks](RAB-Format)) |

### Standard/non-game formats

`.PCM`, `.FLAC`, `.WAV`, `.TGA`, `.AVI`, `.DLL`, `.EXE`, `.TXT`, `.PDF`, `.C`, `.H`, `.CONF`, `.DAT`, `.ICO`, `.JAM` (archive container)

---

*[Back to Home](Home)*
