# ConfigBytes Minifig-Part Mapping

`ConfigBytes` in an LRS car record is four direct, zero-based indices into the part lists in `MENUDATA\PARTDB\BODYPART.PCB`.

For the containing LRS record and header layout, see [LRS-Format](LRS-Format).

| ConfigBytes offset | Slot | `BODYPART.PCB` block | LibLR1 property | Valid catalog indices |
|---:|---|---:|---|---|
| `+0x1C` / byte 0 | Head | `0x2A` | `PCB.Heads` | `0x00..0x1D` (30) |
| `+0x1D` / byte 1 | Hat | `0x29` | `PCB.Hats` | `0x00..0x23` (36) |
| `+0x1E` / byte 2 | Legs | `0x2C` | `PCB.Legs` | `0x00..0x13` (20) |
| `+0x1F` / byte 3 | Body | `0x2B` | `PCB.Chests` | `0x00..0x1C` (29) |

The byte is the array ordinal itself. It is **not** a packed `(major_id * K) + variant` value. The Quick Build picker has its own selection/filter order, so adjacent UI choices need not have adjacent byte values. Readers and writers should continue preserving out-of-range raw bytes rather than imposing these observed catalog bounds.

`PCB_PartEntry.SetIndex` and `PCB_BodyEntry.SetIndex` are copied below as registry metadata. Their full semantics are not needed to decode `ConfigBytes`. `PCB_BodyEntry.Unknown1` remains unresolved; it is `1` only for `vb_chst`, `cr_chst`, and `leg_peg` in this catalog.

## Registry Evidence

`BODYPART.PCB` is the authoritative ordered registry. It also names the model/scene resources needed for the menu and in-game part assemblies.

`MENUDATA\PARTDB\DRIVERS.DDB` independently stores per-driver values in the same namespaces:

| DDB property | Slot | Example: Rocket Racer (`RR`) | Resolved registry entry |
|---:|---|---:|---|
| `0x35` | Hat | `1` | `helmtrr` |
| `0x36` | Head | `28` | `rr_` |
| `0x37` | Body | `15` | `rr_chst` |
| `0x38` | Legs | `18` | `rr_leg` |

Johnny Thunder (`JT`) resolves as hat `6` / `jt_hats`, head `2` / `jt_`, body `3` / `jt_chst`, legs `0` / `leg_blck`. Veronica Voltage (`VV`) resolves as hat `35` / `helmtvvs`, head `29` / `vv_`, body `28` / `vv_chst`, legs `19` / `vv_leg`.

The `MENUDATA\PIECEDB\*_CSET.LEB` files are brick-set rosters: their alternating strings are brick-name/color pairs and do not encode the four minifig slot registries. No duplicate master list was found in `GAMEDATA\COMMON`.

## Head Registry

| Byte | Part asset | SetIndex |
|---:|---|---:|
| `00` | `lh_` | 0 |
| `01` | `kk_` | 4 |
| `02` | `jt_` | 6 |
| `03` | `gm_` | 8 |
| `04` | `cr_` | 3 |
| `05` | `bb_` | 5 |
| `06` | `gb_` | 3 |
| `07` | `sb_` | 7 |
| `08` | `tc_` | 7 |
| `09` | `ap_` | 8 |
| `0A` | `cc_` | 2 |
| `0B` | `nh_` | 2 |
| `0C` | `ww_` | 5 |
| `0D` | `il_` | 4 |
| `0E` | `rh_` | 1 |
| `0F` | `rk_` | 1 |
| `10` | `al_` | 3 |
| `11` | `bk_` | 1 |
| `12` | `pm_` | 6 |
| `13` | `bj_` | 3 |
| `14` | `ad_` | 2 |
| `15` | `vb_` | 7 |
| `16` | `lg_` | 0 |
| `17` | `lm_` | 0 |
| `18` | `ls_` | 0 |
| `19` | `wc_` | 2 |
| `1A` | `sk_` | 1 |
| `1B` | `gs_` | 6 |
| `1C` | `rr_` | 9 |
| `1D` | `vv_` | 128 |

## Hat Registry

| Byte | Part asset | SetIndex |
|---:|---|---:|
| `00` | `nohat` | 0 |
| `01` | `helmtrr` | 9 |
| `02` | `helmet2s` | 1 |
| `03` | `bb_hats` | 5 |
| `04` | `cr_hats` | 3 |
| `05` | `gb_hats` | 3 |
| `06` | `jt_hats` | 6 |
| `07` | `kk_hats` | 4 |
| `08` | `sb_hats` | 7 |
| `09` | `vb_hats` | 6 |
| `0A` | `tc_hats` | 7 |
| `0B` | `ap_hats` | 8 |
| `0C` | `cc_hats` | 2 |
| `0D` | `ch_hats` | 0 |
| `0E` | `nh_hats` | 2 |
| `0F` | `gh_hai1s` | 0 |
| `10` | `gh_hai2s` | 0 |
| `11` | `gh_hairs` | 0 |
| `12` | `ww_hats` | 5 |
| `13` | `il_hairs` | 4 |
| `14` | `mh_hairs` | 0 |
| `15` | `mh_hai1s` | 0 |
| `16` | `mh_hai2s` | 0 |
| `17` | `rk_hats` | 1 |
| `18` | `al_hats` | 3 |
| `19` | `bk_hats` | 1 |
| `1A` | `pm_hats` | 6 |
| `1B` | `bj_hats` | 3 |
| `1C` | `helmt03` | 0 |
| `1D` | `helmt02` | 0 |
| `1E` | `helmt01` | 0 |
| `1F` | `ad_hats` | 2 |
| `20` | `mm_hats` | 0 |
| `21` | `mj_hats` | 1 |
| `22` | `rh_hats` | 1 |
| `23` | `helmtvvs` | 128 |

## Leg Registry

| Byte | Part asset | SetIndex | Unknown1 |
|---:|---|---:|---:|
| `00` | `leg_blck` | 0 | 0 |
| `01` | `leg_bkrd` | 1 | 0 |
| `02` | `leg_bkbl` | 2 | 0 |
| `03` | `leg_blue` | 0 | 0 |
| `04` | `leg_brwn` | 1 | 0 |
| `05` | `leg_dgbk` | 1 | 0 |
| `06` | `leg_dgbl` | 8 | 0 |
| `07` | `leg_grn` | 1 | 0 |
| `08` | `leg_dkgr` | 0 | 0 |
| `09` | `leg_ltgr` | 0 | 0 |
| `0A` | `leg_peg` | 3 | 1 |
| `0B` | `leg_red` | 0 | 0 |
| `0C` | `leg_wht` | 0 | 0 |
| `0D` | `tc_leg` | 7 | 0 |
| `0E` | `pm_leg` | 6 | 0 |
| `0F` | `ad_leg` | 2 | 0 |
| `10` | `ap_leg` | 8 | 0 |
| `11` | `kk_leg` | 4 | 0 |
| `12` | `rr_leg` | 9 | 0 |
| `13` | `vv_leg` | 128 | 0 |

## Body Registry

| Byte | Part asset | SetIndex | Unknown1 |
|---:|---|---:|---:|
| `00` | `tu_chst` | 0 | 0 |
| `01` | `kk_chst` | 4 | 0 |
| `02` | `bb_chst` | 5 | 0 |
| `03` | `jt_chst` | 6 | 0 |
| `04` | `vb_chst` | 7 | 1 |
| `05` | `gm_chst` | 8 | 0 |
| `06` | `rk_chst` | 1 | 0 |
| `07` | `nh_chst` | 2 | 0 |
| `08` | `al_chst` | 3 | 0 |
| `09` | `rh_chst` | 1 | 0 |
| `0A` | `bj_chst` | 3 | 0 |
| `0B` | `cc_chst` | 2 | 0 |
| `0C` | `ap_chst` | 8 | 0 |
| `0D` | `tc_chst` | 7 | 0 |
| `0E` | `sb_chst` | 7 | 0 |
| `0F` | `rr_chst` | 9 | 0 |
| `10` | `gb_chst` | 3 | 0 |
| `11` | `ad_chst` | 2 | 0 |
| `12` | `il_chst` | 4 | 0 |
| `13` | `gs_chst` | 6 | 0 |
| `14` | `ww_chst` | 5 | 0 |
| `15` | `eo_chst` | 0 | 0 |
| `16` | `mm_chst` | 0 | 0 |
| `17` | `in_chst` | 0 | 0 |
| `18` | `cr_chst` | 3 | 1 |
| `19` | `bk_chst` | 1 | 0 |
| `1A` | `mj_chst` | 1 | 0 |
| `1B` | `pm_chst` | 6 | 0 |
| `1C` | `vv_chst` | 128 | 0 |

## LRS Verification

All six supplied `DEFAULT.LRS` signatures resolve by direct index:

| Racer | Head | Hat | Legs | Body |
|---|---|---|---|---|
| JOAN OF KART | `16` `lg_` | `02` `helmet2s` | `05` `leg_dgbk` | `19` `bk_chst` |
| TURBO CHARGER | `17` `lm_` | `30` `helmt01` | `09` `leg_ltgr` | `23` `in_chst` |
| SCOOTER | `25` `wc_` | `21` `mh_hai1s` | `12` `leg_wht` | `21` `eo_chst` |
| ROBORACER | `20` `ad_` | `14` `nh_hats` | `15` `ad_leg` | `11` `cc_chst` |
| KEN EIVEL | `11` `nh_` | `28` `helmt03` | `12` `leg_wht` | `21` `eo_chst` |
| WAGON DRAGON | `17` `bk_` | `34` `rh_hats` | `4` `leg_brwn` | `9` `rh_chst` |

The controlled picker changes also resolve exactly: position 1 is head `10` / `cc_`, hat `2` / `helmet2s`, legs `1` / `leg_bkrd`, body `6` / `rk_chst`; position 2 is head `11` / `nh_`, hat `12` / `cc_hats`, legs `2` / `leg_bkbl`, body `7` / `nh_chst`.

## Open Items

- Human-facing names for generic/internal part assets such as `lh_`, `lg_`, `tu_chst`, and `in_chst` are not present in the registry. Preserve the exact asset identifier until a localized label source is found.
- `SetIndex` and `Unknown1` semantics are not required for LRS decoding and remain open.

---

*[Back to Home](Home)*
