# LPIECEHI / LPIECELO

`MENUDATA\PIECEDB\LPIECEHI.LEB` and `LPIECELO.LEB` are token-encoded high- and low-detail mesh databases. They share the same 161-name descriptor table but contain different opaque mesh payload data.

The header is file token `0x28`, bracketed `INT32` declared geometry count, then `LEFT_CURLY` (`0x05`). The observed counts are `0x9F56` for HI and `0x7181` for LO; these are geometry-element counts, not the number of names.

The terminal `0x27` descriptor table has 161 ordered entries. Each entry is a STRING name followed by a 20-byte metadata block:

| Offset | Bytes | Meaning |
|---|---:|---|
| 0 | 4 | `14 04 00 04` array/INT32 prefix |
| 4 | 4 | `int1 = (Token << 8) | BrickId` |
| 8 | 4 | vertex count |
| 12 | 4 | face/index count |
| 16 | 4 | geometry offset into the earlier geometry section |

Entries 0-148 are piece names; 149-160 are chassis names. `LPiece` exposes decoded entries while retaining each metadata block as `OpaqueBytes`, so saves remain byte-identical. The geometry payload itself remains opaque, but its section can be slice-extracted from this offset through the next entry's offset.

| Token | Category | Meaning |
|---:|---|---|
| `0x00` | chassis | Chassis component; not a placeable brick |
| `0x08` | primitive | Built-in `Cylinder` primitive |
| `0x13` | regular | Standard regular brick |
| `0x14` | compound | Compound or decorated piece |
