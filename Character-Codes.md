# Character Codes

Master abbreviation reference for internal character codes used across DDB, CRB, CMB, LRS, and PCB files.

---

## Table 1 — Character Code Master List

| Code | Character Name | Theme | Role | Model Prefix | Notes |
|---|---|---|---|---|---|
| AD | Ann Droid | Exploriens | CPU racer | `ad` | |
| AL | Admiral | Imperial Armada | CPU racer | `al` | |
| AP | Alpha Dragonis | UFO | CPU racer | `ap` | |
| BB | Basil the Batlord | Fright Knights | Boss (Circuit 3) | `bb` | |
| BH | Blackjack Hawkins | Pirates | CPU racer | `bj` | Model prefix ≠ code |
| BK | Black Knight | Black Knights | CPU racer | `bk` | |
| BVB | Baron Von Barron | Desert | Boss (Circuit 5) | `vb` | Model prefix ≠ code |
| CC | Commander Cold | Ice Planet 2002 | CPU racer | `cc` | |
| CR | Captain Redbeard | Pirates | Boss (Circuit 1) | `cr` | |
| GB | Governor Broadside | Imperial Guards | CPU racer | `gb` | |
| GM | Gypsy Moth | Insectoids | Boss (Circuit 6) | `gm` | |
| GS | Gail Storm | Adventurers | CPU racer | `gs` | |
| IL | Islander | Islanders | CPU racer | `il` | |
| JT | Johnny Thunder | Adventurers | Boss (Circuit 4) | `jt` | |
| KK | King Kahuka | Islanders | Boss (Circuit 2) | `kk` | |
| NH | Nova Hunter | Exploriens | CPU racer | `nh` | |
| PH | Pharaoh's Mummy | Desert | CPU racer | `pm` | Model prefix ≠ code |
| RH | Rob-N-Hood | Dark Forest | CPU racer | `rh` | |
| RK | Royal King | Royal Knights | CPU racer | `rk` | |
| RR | Rocket Racer | Racers | Boss (Circuit 7) | `rr` | |
| SB | Sam Sinister | Desert | CPU racer | `sb` | AKA Slyboots |
| TC | Achu | Jungle | CPU racer | `tc` | Code ≠ character name |
| VV | Veronica Voltage | Racers | Time Race host | `vv` | |
| WW | Willa the Witch | Fright Knights | CPU racer | `ww` | |

**Codes that diverge from the obvious abbreviation:**

| Code | Character | Expected | Actual | Reason |
|---|---|---|---|---|
| BH | Blackjack Hawkins | `bh` | `bj` | Model prefix uses "BJ" (Blackjack) |
| BVB | Baron Von Barron | `bvb` | `vb` | Model/brick-set prefix drops "B" |
| PH | Pharaoh's Mummy | `ph` | `pm` | Model prefix uses "PM" (Pharaoh's Mummy) |
| TC | Achu | `ac` | `tc` | Code refers to the track theme ("TC" = Tribal/Chieftain?), not the character name |

---

## Table 2 — Circuit Rosters

Source: `MENUDATA\LEGORACE.CRB`

| Circuit | Internal ID | Boss | CPU Racers | Notes |
|---|---|---|---|---|
| 1 | `c0` | CR (Captain Redbeard) | KK, GB, RH, AD, PH | Circuit 1 uniquely includes KK as a non-boss CPU racer |
| 2 | `c1` | KK (King Kahuka) | IL, RK, CC, TC | |
| 3 | `c2` | BB (Basil the Batlord) | WW, BH, SB, AP | |
| 4 | `c3` | JT (Johnny Thunder) | GB, RH, AD, PH | Mirrored circuits; same CPU pool as Circuit 1 (minus KK) |
| 5 | `c4` | BVB (Baron Von Barron) | IL, RK, CC, TC | Mirrored circuits; same CPU pool as Circuit 2 |
| 6 | `c5` | GM (Gypsy Moth) | WW, BH, SB, AP | Mirrored circuits; same CPU pool as Circuit 3 |
| 7 | `c6` | RR (Rocket Racer) | BK, AL, GS, NH | Single-track final circuit |

Circuits 1 & 4, 2 & 5, and 3 & 6 share CPU racer pools. The mirrored circuits (4–6) replay the same physical tracks in reverse order.

---

## Table 3 — Chassis Codes

Source: `GAMEDATA\COMMON\CHASSIS.CMB` (24 records). See [CMB-Format](CMB-Format) for full schema.

| ChassisTag | Code | Character | BrickSet |
|---|---|---|---|
| `achas0` | AL | Admiral | `al_brks` |
| `apchas0` | AP | Alpha Dragonis | `ap_brks` |
| `bbchas0` | BB | Basil the Batlord | `bb_brks` |
| `bhchas0` | BH | Blackjack Hawkins | `bj_brks` |
| `bkchas0` | BK | Black Knight | `bk_brks` |
| `bvbcha0` | BVB | Baron Von Barron | `vb_brks` |
| `ccchas0` | CC | Commander Cold | `cc_brks` |
| `crchas0` | CR | Captain Redbeard | `cr_brks` |
| `dachas0` | — | Player default (Set 4) | `c1_brks` |
| `dbchas0` | — | Player default (Set 2) | `c2_brks` |
| `dcchas0` | — | Player default (Set 3) | `c3_brks` |
| `ddchas0` | — | Player default (Set 1) | `c4_brks` |
| `gbchas0` | GB | Governor Broadside | `gb_brks` |
| `gm_chas0` | GM | Gypsy Moth | `gm_brks` |
| `jtchas0` | JT | Johnny Thunder | `jt_brks` |
| `kkchas0` | KK | King Kahuka | `kk_brks` |
| `nhchas0` | NH | Nova Hunter | `nh_brks` |
| `phchas0` | PH | Pharaoh's Mummy | `vb_brks` |
| `rhchas0` | RH | Rob-N-Hood | `rh_brks` |
| `rkchas0` | RK | Royal King | `rk_brks` |
| `rrchas0` | RR | Rocket Racer | `rr_brks` |
| `sbchas0` | SB | Sam Sinister | `sb_brks` |
| `tcchas0` | TC | Achu | `tc_brks` |
| `vvchas0` | VV | Veronica Voltage | `vv_brks` |

**Anomaly:** `phchas0` (Pharaoh's Mummy) uses `vb_brks` — the same brick set as `bvbcha0` (Baron Von Barron). Both characters are Desert-theme, and PH appears to borrow BVB's brick geometry.

**Missing chassis:** GS (Gail Storm), IL (Islander), and WW (Willa the Witch) appear as CPU racers in DDB but have no corresponding chassis tag in either CHASSIS.CMB file. Their chassis assignment is unresolved.

---

## Table 4 — Boss Set Tags

Source: `LRS` QBUILD blocks. These `SetTag` bytes identify which boss brick set is loaded for a boss encounter. See [LRS-Format](LRS-Format) for full context.

| SetTag | BrickSet | ChassisTag | Character |
|---|---|---|---|
| `0x0B` | `jt_brks` | `jtchas0` | Johnny Thunder |
| `0x0C` | `gm_brks` | `gm_chas0` | Gypsy Moth |
| `0x0D` | `vb_brks` | `bvbcha0` | Baron Von Barron |
| `0x0E` | `bb_brks` | `bbchas0` | Basil the Batlord |
| `0x0F` | `cr_brks` | `crchas0` | Captain Redbeard |
| `0x10` | `kk_brks` | `kkchas0` | King Kahuka |
| `0x15` | `rr_brks` | `rrchas0` | Rocket Racer |
| `0x16` | `vv_brks` | `vvchas0` | Veronica Voltage |

---

## Table 5 — Racetracks

Source: `MENUDATA\LEGORACE.RCB`, `MENUDATA\ENGLISH\CIRCUIT.SRF`. See [Circuit-and-Track-Reference](../LR1TrackEditor.wiki/Circuit-and-Track-Reference) for full derivation.

13 physical race folders exist under `GAMEDATA\`. Circuits 4–6 reuse the same folders as Circuits 1–3 with the mirror flag set; no separate `RACEC4R*` folders exist.

| Track ID | Folder | Circuit | Position | Track Name | Mirrored |
|---|---|---|---|---|---|
| `igp` | `RACEC0R1` | 1 (`c0`) | R0 | Imperial Grand Prix | |
| `dfd` | `RACEC1R0` | 1 (`c0`) | R1 | Dark Forest Dash | |
| `mmm` | `RACEC0R3` | 1 (`c0`) | R2 | Magma Moon Marathon | |
| `dad` | `RACEC0R2` | 1 (`c0`) | R3 | Desert Adventure Dragway | |
| `tit` | `RACEC1R1` | 2 (`c1`) | R0 | Tribal Island Trail | |
| `rkr` | `RACEC0R0` | 2 (`c1`) | R1 | Royal Knights Raceway | |
| `ipp` | `RACEC1R3` | 2 (`c1`) | R2 | Ice Planet Pathway | |
| `ama` | `RACEC1R2` | 2 (`c1`) | R3 | Amazon Adventure Alley | |
| `frk` | `RACEC2R0` | 3 (`c2`) | R0 | Knightmare-Athon | |
| `psp` | `RACEC2R1` | 3 (`c2`) | R1 | Pirate Skull Pass | |
| `att` | `RACEC2R2` | 3 (`c2`) | R2 | Adventure Temple Trail | |
| `aar` | `RACEC2R3` | 3 (`c2`) | R3 | Alien Rally Asteroid | |
| `dad2` | `RACEC0R2` | 4 (`c3`) | R0 | Desert Adventure Dragway | yes |
| `mmm2` | `RACEC0R3` | 4 (`c3`) | R1 | Magma Moon Marathon | yes |
| `dfd2` | `RACEC1R0` | 4 (`c3`) | R2 | Dark Forest Dash | yes |
| `igp2` | `RACEC0R1` | 4 (`c3`) | R3 | Imperial Grand Prix | yes |
| `ama2` | `RACEC1R2` | 5 (`c4`) | R0 | Amazon Adventure Alley | yes |
| `ipp2` | `RACEC1R3` | 5 (`c4`) | R1 | Ice Planet Pathway | yes |
| `rkr2` | `RACEC0R0` | 5 (`c4`) | R2 | Royal Knights Raceway | yes |
| `tit2` | `RACEC1R1` | 5 (`c4`) | R3 | Tribal Island Trail | yes |
| `aar2` | `RACEC2R3` | 6 (`c5`) | R0 | Alien Rally Asteroid | yes |
| `att2` | `RACEC2R2` | 6 (`c5`) | R1 | Adventure Temple Trail | yes |
| `psp2` | `RACEC2R1` | 6 (`c5`) | R2 | Pirate Skull Pass | yes |
| `frk2` | `RACEC2R0` | 6 (`c5`) | R3 | Knightmare-Athon | yes |
| `rr` | `RACEC3R0` | 7 (`c6`) | R0 | Rocket Racer Run | |

**Non-circuit entries** also present in `LEGORACE.RCB`:

| Track ID | Folder | Notes |
|---|---|---|
| `rr2` | `RACEC3R0` | Mirrored variant of Rocket Racer Run; no circuit assignment |
| `test` | `test` | Uses Royal Knights Raceway string; no circuit assignment |

Track display names (`Imperial Grand Prix`, etc.) are stored in `MENUDATA\ENGLISH\CIRCUIT.SRF` and referenced by string-table index from the RCB record.

---

*[Back to Home](Home)*
