# Extension Reference

File extensions used by LEGO Racers binary formats and the RAB loading convention.

## Source/Binary Extension Convention

RAB string references use a "source/header" extension rather than the on-disk compiled extension. The pattern is consistent: the source extension ends in a letter other than `B`, and the compiled on-disk file ends in `B`.

In the `*F` / `*B` shorthand, `*F` is the human-readable text source form emitted by the dormant text writer, while `*B` is the offline-compiled binary consumed by the reader. See [Token Reader Architecture](Token-Reader-Architecture).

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
| `.tmt` | `.TMB` | `TMB` | Track material physics. Confirmed via RAB corpus: `racecXrY.tmt` → `TMB` across all 14 tracks. |
| `.tgf` | `.TGB` | `TGB` | Track gameplay sidecar. Present in 5 of 14 race folders; TGB load confirmed in ProcMon trace (RACEC0R1). |
| `.pth` | `.PTB` | *(no class)* | Path data. Referenced in RAB strings across all 14 tracks (`castle.pth`, `space.pth`, etc.) but never observed on disk, in the extracted JAM, or in retail load traces. Suspected vestigial dev-pipeline reference — source-side format name frozen into the RAB, no longer dispatched by retail code. RE confirmation pending. No parser class. |
| `.tob` | `.TOB` | *(no class)* | Track objects. Referenced in RAB strings across all 14 tracks (`racecXrY.tob`) but never observed on disk, in the extracted JAM, or in retail load traces. Suspected vestigial dev-pipeline reference — source-side format name frozen into the RAB, no longer dispatched by retail code. RE confirmation pending. No parser class. |

### Implicit Extension References

Some RAB string refs carry no extension at all (e.g. `collide`, `chckpt00`, `general`). The game resolves these by trying both the `*F` and `*B` forms of a context-specific extension.

### PWF/PWB and MAF/MAB

The powerup files use the same `*F` / `*B` split for `.pwf` → `.PWB` and `.maf` → `.MAB`, extending the pattern to all format families.

## Extensions by Category

The counts below describe one logical install inventory used during the earlier extension survey. They are not version labels and should not be summed as the current multi-corpus matrix. The repository reconciliation artifacts identify each corpus separately and report every discovered file outcome.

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
| `.CMB` | Chassis Definitions | 2 |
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
| `.JAM` | Archive Container | 2 |
| `.LEB` | LEGO Piece Lists | 16 |
| `.LSB` | Loading Screen | 14 |
| `.MAB` | Material Animations | 42 |
| `.MDB` | Material List | 208 |
| `.MIB` | Menu Interface | 31 |
| `.MSB` | Menu Style | 9 |
| `.PCB` | *(unknown)* | 1 |
| `.PWB` | Powerup Layout | 26 |
| `.RAB` | Track Header | 14 |
| `.RCB` | Race Listing | 1 |
| `.RRB` | NPC Path | 215 |
| `.SDB` | Skeleton Structure | 417 |
| `.SKB` | Skybox Gradient | 14 |
| `.SBK` | Sound Bank | 63 |
| `.SPB` | Start Positions | 14 |
| `.LRS` | [Save / Leaderboard](LRS-Format) - [ConfigBytes mapping](ConfigBytes-Mapping) resolved | 12 |
| `.SRF` | String Resources | 199 |
| `.TDB` | Texture List | 162 |
| `.TGB` | Track Gameplay | 5 |
| `.TIB` | Timer Data | 14 |
| `.TMB` | Material Physics | 14 |
| `.TRB` | Trigger Data | 28 |
| `.WDB` | 3D Scene | 133 |

### In install, no LibLR1 class

| Ext / Name | Count | Notes |
|---|---|---|
| `.IMA` | 2 | Unknown |
| `.GZF` | 1 | Unknown |
| `.PLY` | 4 | Possibly an export/mesh format |
| `.TUN` | 51 | Audio sequence/timing files (IMA ADPCM). Referenced from LEGOMSC playlists. |
| `LEGOMSC` | 15+ | ASCII playlist manifest (no extension). Plain text, CRLF, positional TUN list. One per track folder + one in MENUDATA. No LibLR1 parser class — trivial to read with `File.ReadAllLines`. See [Music-System](Music-System). |

### Standard/non-game formats

`.PCM`, `.FLAC`, `.WAV`, `.TGA`, `.AVI`, `.DLL`, `.EXE`, `.TXT`, `.PDF`, `.C`, `.H`, `.CONF`, `.DAT`, `.ICO`, `.JAM` (archive container)

---

*[Back to Home](Home)*
