# CMB - Chassis Model

`CHASSIS.CMB` is a token-binary chassis definition file. Two files exist in the retail install:

| Path | Size | Records | Role |
|---|---:|---:|---|
| `MENUDATA\PIECEDB\CHASSIS.CMB` | 3038 bytes | 12 | Chassis catalog / selection data |
| `GAMEDATA\COMMON\CHASSIS.CMB` | 6706 bytes | 24 | Full runtime chassis definitions |

Both files use top-level block `0x27` with a dictionary of chassis records keyed by chassis tag. The on-disk header begins:

```
27 07 04 <record-count:u32> 08 05 ...
```

`COMMON` is authoritative for chassis-to-brick-set mapping because it carries property `0x39` (`BrickSet`). The `PIECEDB` file contains the same field categories for the 12 catalog-visible chassis, but omits `BrickSet` and speed properties. Some values differ between the two files, so treat PIECEDB as a catalog/selection view rather than a byte-for-byte subset of COMMON.

## Chassis Record Schema

| Property | Type | Field | Present in PIECEDB | Present in COMMON | Notes |
|---:|---|---|---|---|---|
| `0x28` | struct | WheelModels | yes | yes | Five wheel model strings |
| `0x39` | string | BrickSet | no | yes | `*_brks` brick-set reference |
| `0x2B` | vec3 | CenterOfMass | yes | yes | Three floats |
| `0x2C` | float | Mass | yes | yes | All observed records use `2500` |
| `0x2A` | vec3 | Gravity | yes | yes | All observed records use `(-1, 0, -0.5)` |
| `0x2F` | float | Drag | yes | yes | Varies by chassis |
| `0x2D` | float, float | Suspension | yes | yes | Min/max-style pair |
| `0x2E` | float, float | TireGrip | yes | yes | All observed records use `8, 9` |
| `0x30` | 14 floats | WheelPositions | yes | yes | First two floats appear to be wheel radius/scale values, followed by four XYZ positions |
| `0x31` | 12 floats | AxlePositions | yes | yes | Four XYZ positions |
| `0x32` | int32 | Unknown32 | yes | yes | All observed records use `0` |
| `0x33` | int32 | Unknown33 | yes | yes | All observed records use `0` |
| `0x3A` | int32 | SpeedLow | no | yes | Runtime speed stat |
| `0x3B` | int32 | SpeedMid | no | yes | Runtime speed stat |
| `0x3C` | int32 | SpeedHigh | no | yes | Runtime speed stat |

Wheel model sub-properties:

| Property | Field |
|---:|---|
| `0x34` | FrontLeft |
| `0x35` | FrontRight |
| `0x36` | RearLeft |
| `0x37` | RearRight |
| `0x38` | Spare |

Ghidra note: `cmb_read_part_name_slots` reads the wheel/part-name slot subrecord with parameter names `reader`, `chassisIndex`, and `slotSetIndex`. This clarifies the slot-table mechanics but does not change the semantics of `Unknown32` or `Unknown33`.

No numeric LRS `SetTag` byte was observed in either CHASSIS.CMB file. The file resolves chassis tag to brick-set string only.

## Chassis To Brick Set

`GAMEDATA\COMMON\CHASSIS.CMB` records:

| ChassisTag | BrickSet | SpeedLow | SpeedMid | SpeedHigh |
|---|---|---:|---:|---:|
| `achas0` | `al_brks` | 50 | 50 | 80 |
| `apchas0` | `ap_brks` | 50 | 50 | 80 |
| `bbchas0` | `bb_brks` | 70 | 50 | 80 |
| `bhchas0` | `bj_brks` | 50 | 50 | 80 |
| `bkchas0` | `bk_brks` | 50 | 50 | 80 |
| `bvbcha0` | `vb_brks` | 60 | 50 | 100 |
| `ccchas0` | `cc_brks` | 50 | 50 | 80 |
| `crchas0` | `cr_brks` | 50 | 50 | 80 |
| `dachas0` | `c1_brks` | 30 | 40 | 80 |
| `dbchas0` | `c2_brks` | 30 | 50 | 70 |
| `dcchas0` | `c3_brks` | 40 | 60 | 60 |
| `ddchas0` | `c4_brks` | 30 | 70 | 70 |
| `gbchas0` | `gb_brks` | 50 | 50 | 80 |
| `gm_chas0` | `gm_brks` | 60 | 60 | 100 |
| `jtchas0` | `jt_brks` | 50 | 70 | 80 |
| `kkchas0` | `kk_brks` | 60 | 50 | 80 |
| `nhchas0` | `nh_brks` | 50 | 50 | 80 |
| `phchas0` | `vb_brks` | 50 | 50 | 80 |
| `rhchas0` | `rh_brks` | 50 | 50 | 80 |
| `rkchas0` | `rk_brks` | 50 | 50 | 80 |
| `rrchas0` | `rr_brks` | 70 | 70 | 100 |
| `sbchas0` | `sb_brks` | 50 | 50 | 80 |
| `tcchas0` | `tc_brks` | 50 | 50 | 80 |
| `vvchas0` | `vv_brks` | 60 | 70 | 100 |

`MENUDATA\PIECEDB\CHASSIS.CMB` contains these 12 chassis records: `bbchas0`, `bvbcha0`, `crchas0`, `dachas0`, `dbchas0`, `dcchas0`, `ddchas0`, `gm_chas0`, `jtchas0`, `kkchas0`, `rrchas0`, and `vvchas0`.

## Default Character Sets

The four non-boss default character chassis map to the player-facing default sets used by LRS `SET##` QuickBuild templates. See also [LRS Set Tags](LRS-Format#Set-Tags).

| ChassisTag | Default set | Default racers |
|---|---|---|
| `ddchas0` | Set 1 | Turbo Charger, Ken Eivel |
| `dbchas0` | Set 2 | Scooter |
| `dcchas0` | Set 3 | Roboracer |
| `dachas0` | Set 4 | Joan of Kart, Wagon Dragon |

## Boss Set Resolution

`COMMON` resolves the previously ambiguous Johnny Thunder / King Kahuka mapping:

| ChassisTag | BrickSet |
|---|---|
| `jtchas0` | `jt_brks` |
| `kkchas0` | `kk_brks` |

Combined with the QBUILD LRS corpus, this resolves:

| LRS SetTag | BrickSet | ChassisTag |
|---:|---|---|
| `0x0B` | `jt_brks` | `jtchas0` |
| `0x0C` | `gm_brks` | `gm_chas0` |
| `0x0D` | `vb_brks` | `bvbcha0` |
| `0x0E` | `bb_brks` | `bbchas0` |
| `0x0F` | `cr_brks` | `crchas0` |
| `0x10` | `kk_brks` | `kkchas0` |
| `0x15` | `rr_brks` | `rrchas0` |
| `0x16` | `vv_brks` | `vvchas0` |

## Boss Characters

| ChassisTag | Character | Notes |
|---|---|---|
| `bvbcha0` | Baron Von Barron | Adventurers-theme boss. The `VB` shorthand in the `0x0005` / `0x0006` boss-bit documentation refers to the same Von Barron character; the chassis tag uses `bvb`. |

## Foundation Grid

No foundation-grid topology was identified in either CHASSIS.CMB file.

The files contain physics vectors, wheel models, wheel positions, axle positions, drag/suspension/grip values, and COMMON-only speed stats. They do not contain observed brick IDs, receiver/snap-grid tokens, 2D cell arrays, vertex/face build-surface geometry, or LEB/PIECEDB references tied to chassis attachment cells.

The closest foundation-adjacent data is:

| Property | Data | Why it is not enough for placement validation |
|---:|---|---|
| `0x30` | WheelPositions | Vehicle wheel geometry, not brick receiver cells |
| `0x31` | AxlePositions | Axle geometry, not a layer-0 placement map |
| `0x39` | BrickSet | Names the brick-set library, but does not encode the chassis snap grid |

An external racer editor still needs another source for per-chassis layer-0 attachment validation.

## Open Items

| Issue | What would close it |
|---|---|
| Chassis foundation-grid source | Locate the runtime data that maps chassis surfaces to valid layer-0 brick placements |
| `0x32` / `0x33` semantics | First-pass visual/gameplay testing found no noticeable effect from changing or removing `0x32`; `0x33` remains untested. Find samples with non-zero values or correlate with engine reads before naming either field. |
| Hidden chassis use | Determine where non-QBUILD COMMON chassis such as `achas0`, `apchas0`, `bhchas0`, `bkchas0`, `ccchas0`, `gbchas0`, `nhchas0`, `phchas0`, `rhchas0`, `rkchas0`, `sbchas0`, and `tcchas0` are referenced |

## Read/Write Support

Read/write. Path-loaded files preserve original bytes on no-change save; edited files use the LibLR1 semantic writer.

Installed validation: `--small-family-formats` covers both shipped CMB files and 36 chassis records.

---

*[Back to Home](Home)*
