# RAB — Track Header

The track manifest file. Must be at `/GAMEDATA/<level>/<level>.RAB` for the game to load it. This is the hub that references virtually every other file type needed for a track.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Track | `0x35` | string (title) + `RAB_Track` struct |

The track title string is read first (e.g. "Magma Moon") but is not used by the game at runtime. Only `RACEC0R0` carries a distinct title (`Royal Knights Raceway`); all others carry `Magma Moon`.

## RAB_Track Properties

### Scene & Geometry

| Property | Hex | Field | Type | Description |
|---|---|---|---|---|
| Background Scene | `0x27` | `BackgroundScene` | string | Logical `.wdf` ref; resolves to a background WDB scene. Evidence: `backgrd.wdf` → WDB across all 14 tracks. |
| Collision Meshes | `0x2B` | `CollisionMeshes` | string[3] | [0] primary (explicit WDF/WDB ext), [1] secondary (implicit BVB/MDB), [2] start/finish (implicit BVB/MDB) |
| Track Scene | `0x2E` | `TrackScene` | string | Logical `.wdf` ref; the primary scene WDB |
| Bounding XZ | `0x46` | `BoundingXY_A/B` | 2 × LRVector2 | Track bounding rectangle |
| Camera Rig Basename | `0x49` | `CameraRigBasename` | string | Basename for companion `ADB` / `SDB` camera rig assets |
| Blended Scene | `0x3B` | `BlendedScene` | string | Logical `.wdf` ref; resolves to a blended/alpha-object WDB scene. Evidence: `blended.wdf` → WDB across all 14 tracks. |
| Projected Shadow Scene | `0x34` | `ProjectedShadowScene` | string | Logical `.wdf` ref for a projected shadow WDB. File absent from loose install (JAM-resident suspected). Evidence: `pshadow.wdf` across all 14 tracks. |

### Gameplay

| Property | Hex | Field | Type | Description |
|---|---|---|---|---|
| Start Positions | `0x41` | `StartPosFile` | string | Logical `.sps` ref; resolves to `SPB` |
| Checkpoint Files | `0x48` | `CheckpointFiles` | string[2] | [0] checkpoint data (logical `.cpf` → `CPB`), [1] collision mesh (implicit BVB/MDB) |
| Powerup Files | `0x33` | `PowerupFiles` | string[3] | [0] PWB layout, [1] MAB from /COMMON, [2] WDB from /COMMON |
| Hazard File | `0x44` | `HazardFile` | string | Logical `.hzd` ref; resolves to `HZB` |
| Skybox | `0x42` | `SkyBoxFile` | string | Logical `.sky` ref; resolves to `SKB` |
| Emitter Files | `0x3A` | `EmitterFiles` | string[2] | [0] global from /COMMON, [1] track-specific; logical `.emt` → `EMB` |
| Event Script | `0x2C` | `EventScriptFile` | string | Logical `.evt` ref; resolves to `EVB` |
| Environment Triggers | `0x37` | `EnvironmentTriggerFileRef` | string | Logical `.trg` ref; resolves to `TRB` |
| Timer | `0x38` | `TimerFileRef` | string | Logical `.tim` ref; resolves to `TIB` |
| Main Triggers | `0x39` | `MainTriggerFileRef` | string | Logical `.trg` ref; resolves to `TRB` |
| Global Scene | `0x40` | `GlobalWdfRef` | string | Logical `.wdf` ref; resolves to `/COMMON/global.WDB` |
| Local Scene | `0x45` | `LocalWdfRef` | string | Logical `.wdf` ref; resolves to the track-local `WDB` |
| Track Gameplay | `0x4A` | `TrackGameplayRef` | string | Logical `.tgf` ref; resolves to `TGB` on disk. Present in 5 of 14 race folders (RACEC0R1, RACEC0R2, RACEC2R0, RACEC2R3, RACEC3R0). TGB load confirmed in ProcMon trace for RACEC0R1; not restricted to RACEC3R0. |
| Track Material | `0x43` | `TrackMaterial` | string | Logical `.tmt` ref; resolves to `TMB` material physics sidecar. Evidence: `racecXrY.tmt` → `TMB` across all 14 tracks. |
| Track Objects | `0x31` | `TrackObjectsFile` | string | Logical `.tob` ref. String preserved in RAB but no observed CreateFile dispatch in retail load trace. Suspected vestigial dev-pipeline reference; RE confirmation pending. Evidence: `racecXrY.tob` across all 14 tracks. |
| Path File | `0x32` | `PathFile` | string | Logical `.pth` ref. String preserved in RAB but no observed CreateFile dispatch in retail load trace. Suspected vestigial dev-pipeline reference; RE confirmation pending. Evidence: theme-named `.pth` across all 14 tracks. |

### Audio

| Property | Hex | Field | Type | Description |
|---|---|---|---|---|
| Music List | `0x30` | `MusicListFile` | string | Track music playlist. The string `"legomsc"` resolves to `GAMEDATA/<folder>/legomsc` at race start. Distinct from `MENUDATA/legomsc`, which is the menu playlist loaded at boot and on return-to-menu. Two separate files for two separate scenes; not alternate resolutions of the same reference. |
| Sound List | `0x3F` | `SoundListFile` | string | Per-track sound effects list |
| Common Sounds | `0x3C` | `CommonSoundsFile` | string | Shared sound bank (resolves to `COMMON/general.SBK`) |
| Voice Bank | `0x3D` | `VoiceBank` | string | Circuit-level voice SBK (e.g. `voiceC0` → `VOICES/voiceC0.SBK`). Evidence across all 14 tracks. |

### UI

| Property | Hex | Field | Type | Description |
|---|---|---|---|---|
| HUD Images | `0x2F` | `HudImagesFile` | string | Logical `.idf` ref; resolves to `IDB` HUD image database |
| Font File | `0x2D` | `FontFileRef` | string | Logical `.fdf` ref; resolves to localized `FDB` files under `COMMON/<lang>/` |

### Unresolved

| Property | Hex | Field | Type | Notes |
|---|---|---|---|---|
| Unknown 0x28 | `0x28` | `Unknown28_A`, `Unknown28_B` | 2 × LRVector3 | Likely orientation/camera vectors |
| Unknown 0x29 | `0x29` | `Unknown29` | LRVector3 | Likely a position or camera reference point |

## Logical Extension Mapping

RAB string references typically use a "source/header" extension that the game resolves to a compiled binary on disk. The full convention is documented in [Extension Reference](Extension-Reference).

| Logical Ref | On-Disk Format | Notes |
|---|---|---|
| `.wdf` | `.WDB` | Scene / world data |
| `.fdf` | `.FDB` | Font database; localized |
| `.trg` | `.TRB` | Trigger binary |
| `.tim` | `.TIB` | Timer binary |
| `.tgf` | `.TGB` | Track gameplay binary (not all tracks) |
| `.tmt` | `.TMB` | Track material physics (all tracks) |
| `.emt` | `.EMB` | Particle emitter list |
| `.evt` | `.EVB` | Event script |
| `.cpf` | `.CPB` | Checkpoint layout |
| `.sps` | `.SPB` | Start positions |
| `.sky` | `.SKB` | Skybox gradient |
| `.hzd` | `.HZB` | Hazard data |
| `.pth` | `.PTB` | Path data. String appears vestigial — see Vestigial Dev-Format References below. |
| `.tob` | `.TOB` | Track objects. String appears vestigial — see Vestigial Dev-Format References below. |

## Vestigial Dev-Format References

Three RAB string properties carry source-side extension names that match the H/F→B convention (e.g. `.tob` → `.TOB`, `.pth` → `.PTB`) but have no corresponding dispatch in the retail engine:

- **`TrackObjectsFile`** (`.tob` → `.TOB`): no `.TOB` in the loose install; not present in the extracted JAM (which contains only `*B` binaries); zero CreateFile attempts observed in a full ProcMon race-load trace.
- **`PathFile`** (`.pth` → `.PTB`): same — no loose `.PTB`, not in JAM, no observed dispatch.

The `.tgf` extension used by `TrackGameplayRef` follows the same convention (`.tgf` → `.TGB`) but **is** dispatched: `RACEC0R1.TGB` was observed loading in a ProcMon trace.

**Likely explanation for `.tob` and `.pth`**: these are source-side intermediate format names frozen into the RAB during the dev/build pipeline and no longer dispatched by retail loader code. Status: strong hypothesis — RE confirmation of the RAB dispatch table is pending.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 14 shipped `.RAB` files. LibLR1 now writes the track manifest and preserves original bytes for unchanged path-loaded files. Vestigial dev-pipeline references remain intentionally named conservatively.

---

*[Back to Home](Home)*
