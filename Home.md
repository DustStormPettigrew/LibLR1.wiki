# LibLR1 Wiki — Binary Format Reference

A consolidated reference for the **binary keyword-encoded data formats** used by LEGO Racers (1999, High Voltage Software).

LibLR1 is the C# parsing library that reads and writes these formats. Originally created by Will Kirkby (origamiguy), forked and maintained at [DustStormPettigrew/LibLR1](https://github.com/DustStormPettigrew/LibLR1).

## Scope

This wiki documents formats that use LibLR1's **token-based binary encoding** — the shared serialization layer where data is prefixed by single-byte type tokens. If a file can be loaded by `BinaryFileHelper.Decompress()` and parsed via `LRBinaryReader`, it belongs here.

Formats with independent encodings (SRF string tables, BMP image data) are also documented here since their parsers live in LibLR1, but their encoding sections note the differences.

## Core Architecture

- [Binary Encoding](Binary-Encoding) — The token-based serialization format (Token enum, type system, compression)
- [Primitive Types](Primitive-Types) — LRVector2, LRVector3, LRQuaternion, LRColor, LRRect, Fract8Bit, Fract16Bit
- [Extension Reference](Extension-Reference) — Source/binary extension mapping (`*F`→`*B` convention) and install inventory by format

## Format Reference

### 3D Geometry & Scene

| Ext | Name | R/W | Description |
|---|---|---|---|
| [GDB](GDB-Format) | 3D Model | R/W | Mesh geometry — vertices (normal or colored), polygons, materials, meta |
| [WDB](WDB-Format) | 3D Scene | R/W | Scene graph — references TDB/MDB/ADB/GDB/SDB/BDB/MAB/BVB; defines static models, animated models, cameras, lights, billboards |
| [BVB](BVB-Format) | Collision Mesh | R/W | Physics collision geometry — vertices, polygons with material index, polygon ranges |
| [TDB](TDB-Format) | Texture List | R/W | Named texture entries with bitmap/color flags |
| [MDB](MDB-Format) | Material List | R/W | Named materials — ambient/diffuse color, texture name, alpha, boolean flags |
| [TMB](TMB-Format) | Material Physics | R/W | Named track material physics properties; semantic names still token-based |
| [MAB](MAB-Format) | Material Animations | R/W | Material frame sequences and animation definitions (offset, length, speed) |
| [BDB](BDB-Format) | Bounding Data | R/W | Bounding hierarchy and visible-region data referenced by WDB |

### Skeleton & Animation

| Ext | Name | R/W | Description |
|---|---|---|---|
| [SDB](SDB-Format) | Scene Nodes | R/W | Named node hierarchy — position, quaternion rotation, and optional parent-node reference |
| [ADB](ADB-Format) | Skeletal Animation | R/W | Animation data — position offsets, quaternion transforms, time offsets, pointer table, named animation meta; unchanged path-loaded files preserve compact array shape |

### Track & Racing

| Ext | Name | R/W | Description |
|---|---|---|---|
| [RAB](RAB-Format) | Track Header | R/W | Track manifest — references to scene, collision, powerups, skybox, hazards, checkpoints, sounds, and emitters |
| [CPB](CPB-Format) | Checkpoint Layout | R/W | Checkpoint array — direction normal, timing data, location |
| [PWB](PWB-Format) | Powerup Layout | R/W | Color bricks (position + color) and white bricks (position only) |
| [HZB](HZB-Format) | Hazards | R/W | Polymorphic track-hazard objects, including destructibles, doors, water, lightning, rollers, and UFO-beam behavior |
| [EVB](EVB-Format) | Event Script | R/W | Thirteen source-named event-resource families with duplicate event IDs and nested start/active/end links preserved |
| [SKB](SKB-Format) | Sky States | R/W | Named sky states with timed top/middle/bottom color keyframes, initial state, and optional height offset |
| [EMB](EMB-Format) | Particle Emitters | R/W | Named visual particle emitter configurations |
| [SPB](SPB-Format) | Start Positions | R/W | Racer starting positions — indexed positions for all racers |
| [TGB](TGB-Format) | Track Gameplay | R/W | Optional trigger boxes — trigger/teleport positions with checkpoint IDs |

### AI & Pathing

| Ext | Name | R/W | Description |
|---|---|---|---|
| [RRB](RRB-Format) | NPC Path | R/W | AI path nodes using Fract16Bit/Fract8Bit delta positions and quaternion rotations |
| [GHB](GHB-Format) | Ghost Path | R/W | Time-trial ghost — initial position/rotation + Fract16Bit/Fract8Bit node array |
| [GCB](GCB-Format) | Unknown (Geometry?) | R/W | Compact vertex data (Fract16/8) + named model sets with polygon arrays |

### Race Structure & NPC

| Ext | Name | R/W | Description |
|---|---|---|---|
| [CRB](CRB-Format) | Circuit Listing | R/W | Named circuits — player list, circuit number, unlock condition |
| [RCB](RCB-Format) | Race Listing | R/W | Named tracks — folder, circuit, position, mirror flag, theme, mascot |
| [CCB](CCB-Format) | NPC Car List | R/W | Named cars with string refs and a position vector |
| [DDB](DDB-Format) | NPC Driver List | R/W | Named drivers with string refs and many integer properties |

### Cutscenes

| Ext | Name | R/W | Description |
|---|---|---|---|
| [CDB](CDB-Format) | Cutscene | R/W | Scene references + named cutscenes with cameras, models, events, lights (frame-based timing) |
| [CEB](CEB-Format) | Cutscene Events | R/W | Scene/event resources, effects, sounds, text displays, and start/end event sequences |

### Menu & UI

| Ext | Name | R/W | Description |
|---|---|---|---|
| [FDB](FDB-Format) | Font Database | R/W | Named font definitions with RGB color, character order, and small spacing-like integer |
| [IDB](IDB-Format) | 2D Image List | R/W | Named image render flags and optional RGB key/color values |
| [LEB](LEB-Format) | LEGO Piece Lists | R/W | Racer-builder piece rosters, color list, and visual piece geometry catalog |
| [MIB](MIB-Format) | Menu Interface | R/W | UI layout — image items, text items, scene views, text buttons; hierarchical positioning |
| [MSB](MSB-Format) | Menu Style | R/W | Menu sprite, font, color, layout, button, slider, and scene style records |
| [LSB](LSB-Format) | Loading Screen | R/W | Loading screen — image name, icon positions, ordinal |

### Racer Builder & Save Data

| Reference | Description |
|---|---|
| [LRS](LRS-Format) | Fixed-struct save and leaderboard files, including the verified LRS SetTag namespace |
| [LEB](LEB-Format) | Builder palettes, CSET rosters, and piece databases |
| [CSET / CRSTMGR / L_COLORS](CSET-Format) | Per-piece color validation and registry roles |
| [LPIECE](LPIECE-Format) | `(BrickTypeToken, BrickId)` descriptor mapping |
| [PCB](PCB-Format) | Minifig body-part catalog used by LRS config bytes and driver body-part indices |
| [Chassis CMB](CMB-Format) | Chassis model schema and brick-set references |
| [CHAMPS](CHAMPS-Format) | Champion and hidden-chassis catalog |
| [ConfigBytes mapping](ConfigBytes-Mapping) | Minifig part-index decoding |

### Independent Encodings (non-token formats)

| Ext | Name | R/W | Description |
|---|---|---|---|
| [LRS](LRS-Format) | Save / Leaderboard | R/W | Fixed-struct save data wrapped in 127+1 checksum blocks; decoded header/leaderboards plus N × 557-byte car records; [ConfigBytes minifig mapping](ConfigBytes-Mapping) resolved |
| [SRF](SRF-Format) | String Resources | R/W | UCS-2 string table with offset array — does NOT use token encoding |
| [BMP](BMP-Format) | Bitmap | R/W | Reads LR packed 4/8/24/32-bit images and uncompressed Windows BMP variants; unchanged files preserve original bytes; edited output normalizes to packed direct BGR |
| [JAM](JAM-Format) | Archive Container | R/W | `LJAM` recursive directory and raw-payload container; extract, rebuild, and targeted replacement support |
| [SBK](SBK-Format) | Sound Bank | R/W | ASCII PCM sound list with optional directory prefix |

## Relationship Notes

- [BMP, TDB, and MDB Transparency Relationship](BMP-TDB-MDB-Transparency) — Practical transparency split across bitmap, texture, and material formats

### Structurally Reconciled, With Residual Fields

| Ext | Name | Notes |
|---|---|---|
| [TIB](TIB-Format) | Timer Binary | Timers with on/off durations, event IDs, initial delays, and an inline duration-randomization marker |
| [TRB](TRB-Format) | Trigger Binary | Trigger position, radius, event ID, and mirror-registration flag; uncommon tokens `0x2C`–`0x2E` remain conservative |

### Documented Elsewhere

| Format | Repo | Notes |
|---|---|---|
| ALP / TUN | TUN tool (planned) | Audio formats |
| TGA | N/A | Standard Targa |
| PLY | TBD | Export format |

## Game Versions

- **1999 release** — Original with SafeDisc DRM; contains dev code for extracted-file loading
- **2001 release** (Valusoft) — Removed extracted-file loading; can be patched with empty `LEGO.JAM`

## Community Credits

| Contributor | Key Contributions |
|---|---|
| **Will Kirkby** (origamiguy / dead_name) | Created LibLR1 and LR1BinaryEditor; decoded the binary keyword format |
| **Cyrem** | Founded LR1 modding research on RRU; SRF Editor |
| **[JrMasterModelBuilder](https://github.com/JrMasterModelBuilder)** | Created the [JAM Extractor](https://github.com/JrMasterModelBuilder/JAM-Extractor), the community tool that established practical LEGO Racers JAM extraction. |
| **grappigegovert** | GDB to PLY converter; GDB File Viewer; track editor |
| **Fluffy Cupcake** | Empty JAM discovery; vertex color tools |
| **Jimbob** | MDB material research |
| **Laupetin** | [Lego-Racers-Mod](https://github.com/Laupetin/Lego-Racers-Mod) with format dumping |
| **Sluicer** | BMP RLE decompression algorithm |

## External Resources

- [Rock Raiders United — Modding Research](https://rockraidersunited.com/forum/281-modding-research/)
- [Rock Raiders United — Modding Tools](https://rockraidersunited.com/forum/136-modding-tools/)
- [The Cutting Room Floor — LEGO Racers](https://tcrf.net/LEGO_Racers_(Windows,_Nintendo_64,_PlayStation))
- [Laupetin/Lego-Racers-Mod](https://github.com/Laupetin/Lego-Racers-Mod)
