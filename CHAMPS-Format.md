# CHAMPS.CCB

`CHAMPS.CCB` has a `0x27` car dictionary containing 20 champion records. Property `0x2B` is the chassis tag; the string properties are model codes. `Champs` exposes these records without modifying the opaque source bytes.

| Champion key | Chassis tag |
|---|---|
| vv | vvchas0 |
| rr | rrchas0 |
| bk | bkchas0 |
| rk | rkchas0 |
| rh | rhchas0 |
| cc | ccchas0 |
| a | achas0 |
| ph | phchas0 |
| gb | gbchas0 |
| bh | bhchas0 |
| sb | sbchas0 |
| tc | tcchas0 |
| nh | nhchas0 |
| ap | apchas0 |
| kk | kkchas0 |
| cr | crchas0 |
| jt | jtchas0 |
| gm | gm_chas0 |
| bvb | bvbcha0 |
| bb | bbchas0 |

Twelve CHAMPS-only chassis (`bk`, `rk`, `rh`, `cc`, `a`, `ph`, `gb`, `bh`, `sb`, `tc`, `nh`, and `ap`) do not appear in `CRSTMGR.LEB`. They also have no discovered `*JMW.*` sibling-file geometry set in `PIECEDB`, so the geometry-resolution mechanism remains open; see [MIB-Format](MIB-Format#open-hidden-chassis-geometry-resolution).
