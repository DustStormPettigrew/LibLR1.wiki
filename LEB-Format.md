# LEB - LEGO Piece Lists

`.LEB` files are racer-builder LEGO piece list files. The known `MENUDATA\PIECEDB` files fall into four roles:

| File family | Role |
|---|---|
| `LPIECEHI.LEB`, `LPIECELO.LEB` | Visual piece geometry catalogs, high/low detail |
| `*_CSET.LEB` | Per-set/per-chassis piece rosters, stored as piece-name/color strings |
| `L_COLORS.LEB` | Builder color-name palette |
| `CRSTMGR.LEB` | Crest manager / CSET load list |

The LPIECE descriptor metadata resolves the LRS `(BrickTypeToken, BrickId)` pair to a piece name; CSET files supply the per-set color rosters. LEB still does not expose snap footprints, top receiver maps, vertical height, or chassis foundation grids required for placement validation.

## Top-Level Blocks

| Block | Hex | Observed type | Notes |
|---|---:|---|---|
| PieceDescriptors | `0x27` | mixed array | Observed in `LPIECEHI/LO`; LibLR1 currently preserves as `ExtraBlocks[0x27]` |
| PieceGeometry | `0x28` | int mixed array | Visual geometry data |
| PieceNormals | `0x29` | int mixed array | Visual normal data |
| PieceColors | `0x2A` | int mixed array | Visual color data |
| PieceUVs | `0x2B` | int mixed array | Visual UV data |
| UnknownRenderData | `0x2C` | int mixed array | Observed in `LPIECEHI/LO`; semantics not decoded |
| Colors | `0x2D` | string array | Observed in `L_COLORS.LEB` |
| PieceCount | `0x2E` | int | Observed in CSET files |
| CrestManager | `0x2F` | string array | Observed in `CRSTMGR.LEB` |
| Pieces | `0x30` | string array | Observed in CSET files; alternates piece name and color |
| ChassisName | `0x31` | string | Observed in CSET files |

## LPIECEHI / LPIECELO

`LPIECEHI.LEB` and `LPIECELO.LEB` carry the visual piece catalog. Both files have 161 piece descriptor records in block `0x27`, plus large geometry, normal, color, UV, and unknown render-data arrays.

Observed block sizes:

| File | `0x27` descriptors | Geometry `0x28` | Normals `0x29` | Colors `0x2A` | UVs `0x2B` | Unknown `0x2C` |
|---|---:|---:|---:|---:|---:|---:|
| `LPIECEHI.LEB` | 161 records / 805 items | 40790 ints | 8193 ints | 4050 ints | 1538 ints | 3660 ints |
| `LPIECELO.LEB` | 161 records / 805 items | 29057 ints | 6000 ints | 2937 ints | 1094 ints | 3660 ints |

Descriptor block `0x27` is a repeating 5-item record:

| Field | Type | Notes |
|---|---|---|
| Name | string | Piece/model name, e.g. `L304000`, `sFlag`, `sprt_flg` |
| RawA | int | Usually `5000+`; exact semantics unknown |
| RawB | int | Render-data index/offset candidate |
| RawC | int | Render-data count/length candidate; differs between HI/LO for some pieces |
| RawD | int | Render-data index/offset candidate; differs between HI/LO for many pieces |

Examples:

| File | Name | RawA | RawB | RawC | RawD |
|---|---|---:|---:|---:|---:|
| `LPIECEHI.LEB` | `Cylinder` | 2048 | 0 | 16 | 0 |
| `LPIECEHI.LEB` | `L304000` | 5015 | 61 | 16 | 1193 |
| `LPIECEHI.LEB` | `sFlag` | 5118 | 370 | 80 | 9178 |
| `LPIECEHI.LEB` | `sprt_flg` | 5210 | 989 | 68 | 26853 |
| `LPIECEHI.LEB` | `L656500` | 5036 | 140 | 28 | 3437 |
| `LPIECELO.LEB` | `L304000` | 5015 | 61 | 16 | 985 |
| `LPIECELO.LEB` | `sFlag` | 5118 | 370 | 48 | 7079 |
| `LPIECELO.LEB` | `sprt_flg` | 5210 | 989 | 27 | 20153 |

## CSET Files

`*_CSET.LEB` files bind a chassis tag to a roster of piece-name/color string pairs. They do not include LRS `SetTag` bytes or LRS `BrickId` bytes.

| File | ChassisName | PieceCount | Notes |
|---|---|---:|---|
| `DA_CSET.LEB` | `dbchas0` | 18 | Default chassis roster |
| `DC_CSET.LEB` | `dachas0` | 17 | Contains `sflag` in blue/red/yellow/white/black |
| `DP_CSET.LEB` | `ddchas0` | 20 | Default chassis roster |
| `DS_CSET.LEB` | `dcchas0` | 19 | Default chassis roster |
| `CR_CSET.LEB` | `crchas0` | 15 | Captain Redbeard roster; contains `sprt_flg`, `sadm_flg` |
| `KK_CSET.LEB` | `kkchas0` | 16 | King Kahuka roster |
| `BB_CSET.LEB` | `bbchas0` | 14 | Basil roster |
| `JT_CSET.LEB` | `jtchas0` | 11 | Johnny Thunder roster |
| `BVB_CSET.LEB` | `bvbcha0` | 13 | Baron von Barron roster |
| `GM_CSET.LEB` | `gm_chas0` | 12 | Gypsy Moth roster |
| `RR_CSET.LEB` | `rrchas0` | 21 | Rocket Racer roster |
| `VV_CSET.LEB` | `vvchas0` | 22 | Veronica Voltage roster |

`CRSTMGR.LEB` lists CSET files in this order:

`dp_cset.leg`, `da_cset.leg`, `ds_cset.leg`, `dc_cset.leg`, `cr_cset.leg`, `kk_cset.leg`, `bb_cset.leg`, `jt_cset.leg`, `bvb_cset.leg`, `gm_cset.leg`, `rr_cset.leg`, `vv_cset.leg`.

## Color List

`L_COLORS.LEB` contains 10 color names:

`black`, `white`, `biege`, `ltgray`, `dkgray`, `red`, `brown`, `yellow`, `green`, `blue`.

The spelling `biege` is stored in the file.

## Read/Write Support

Generic `LEB` files load and write. Unchanged path-loaded files preserve original bytes; edited files fall back to the semantic writer. Installed validation covers all 16 shipped `.LEB` files in `MENUDATA\PIECEDB` byte-identically for unchanged path-loaded files.

## Open Questions

| Issue | What would close it |
|---|---|
| Per-set availability proof | Confirm the engine's authoritative `(SetTag, BrickTypeToken, BrickId)` allow-list beyond descriptor lookup and CSET-name/color validation |
| Snap footprint / top receivers / height | Decode a topology source, possibly LPIECE block `0x2C`, executable builder tables, or runtime-computed geometry rules |
| Descriptor field names | Correlate `RawA`-`RawD` with geometry offsets/counts by decoding the LPIECE render arrays |
| Chassis foundation grid | Locate layer-0 receiver topology; not present in LEB or CHASSIS.CMB |

---

*[Back to Home](Home)*
