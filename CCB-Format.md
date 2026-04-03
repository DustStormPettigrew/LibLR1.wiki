# CCB — NPC Car List

AI opponent car definitions.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Cars | `0x27` | `Dict<string, CCB_Car>` |

## CCB_Car Properties

| Property | Hex | Type | Description |
|---|---|---|---|
| Unknown 28–2B | `0x28`–`0x2B` | string | 4 string references (likely model/texture/etc.) |
| Unknown 2C | `0x2C` | float | Unknown |
| Unknown 2D | `0x2D` | LRVector3 | Unknown (position offset?) |

## Read/Write Support

Full round-trip.

---

*[Back to Home](Home)*
