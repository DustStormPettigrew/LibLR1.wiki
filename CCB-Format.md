# CCB — NPC Car List

AI opponent car definitions.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Cars | `0x27` | `Dict<string, CCB_Car>` |

## CCB_Car Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Unknown 28 | `0x28` | string | Extra model/resource code; unresolved |
| Model code | `0x29` | string | Champion model/resource code. LibLR1 also keeps `Unknown29` as the raw token alias. |
| Unknown 2A | `0x2A` | string | Extra model/resource code; unresolved |
| Chassis tag | `0x2B` | string | Hidden champion chassis tag. LibLR1 also keeps `Unknown2B` as the raw token alias. |
| Unknown 2C | `0x2C` | float | Unknown |
| Unknown 2D | `0x2D` | LRVector3 | Unknown (position offset?) |

## Known Files

### `CHAMPS.CCB`

`CHAMPS.CCB` exists in both `GAMEDATA\COMMON` and `MENUDATA\PIECEDB`. The two copies parse as 20 `CCB_Car` records and directly reference the hidden/non-selectable chassis tags found in `GAMEDATA\COMMON\CHASSIS.CMB`.

For this file, property `0x2B` is the chassis tag and property `0x29` is the model code exposed by the `Champs` wrapper:

| Key | Property `0x2B` |
|---|---|
| `a` | `achas0` |
| `ap` | `apchas0` |
| `bb` | `bbchas0` |
| `bh` | `bhchas0` |
| `bk` | `bkchas0` |
| `bvb` | `bvbcha0` |
| `cc` | `ccchas0` |
| `cr` | `crchas0` |
| `gb` | `gbchas0` |
| `gm` | `gm_chas0` |
| `jt` | `jtchas0` |
| `kk` | `kkchas0` |
| `nh` | `nhchas0` |
| `ph` | `phchas0` |
| `rh` | `rhchas0` |
| `rk` | `rkchas0` |
| `rr` | `rrchas0` |
| `sb` | `sbchas0` |
| `tc` | `tcchas0` |
| `vv` | `vvchas0` |

This identifies the hidden chassis as NPC/champion car bindings, but it does not provide brick placement or chassis foundation-grid topology.

## Read/Write Support

Full read/write support. Generic `CCB` installed validation round-trips both shipped `CHAMPS.CCB` copies byte-identically for unchanged path-loaded files: `CCB=2 cars=40`.

---

*[Back to Home](Home)*
