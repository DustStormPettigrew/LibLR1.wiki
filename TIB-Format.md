# TIB — Timer Binary

Timer data (confirmed name: Timer Binary per ben221199/LR1). Contains an array of structs with integer properties.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Unknown 27 | `0x27` | `TIB_Unknown27[]` (struct array) |

## TIB_Unknown27 Properties

| Property | Hex | Type |
|---|---|---|
| Int28 | `0x28` | int |
| Int29 / ScheduleThreshold | `0x29` | int |
| Int2A | `0x2A` | int |
| Int2D / SchedulerRegistrationGate | `0x2D` | int |

`0x28` and `0x29` may be bare properties with no value, or may carry an explicit value introduced by inline sub-marker `0x2B`. `0x2B` is not a top-level property ID in TIB.

Installed corpus validation (`--timer-formats`, 2026-07-02): 14 `TIMER.TIB` files, 9 records, `explicit28=1`, `explicit29=3`.

## Runtime Mapping

Live Ghidra trace of `lr_load_tib_texture_index` / `tib_init_entry` maps fields as:

| Property | Runtime offset | Notes |
|---|---|---|
| Int28 | `+0x10` | Stored directly. |
| Int29 / ScheduleThreshold | `+0x14` | Passed into the runtime scheduler object as its threshold. If explicit marker `0x2B` sets flag bit `0x4`, the file value is a random upper bound and the runtime stores a PRNG-derived threshold. |
| Int2D / SchedulerRegistrationGate | `+0x18` | If zero, `FUN_00446880` creates/registers a runtime scheduler object using the `ScheduleThreshold` value after any randomization. Nonzero behavior still needs testing. |
| Int2A | `+0x20` | Stored directly. |

`ScheduleThreshold` and `SchedulerRegistrationGate` are non-breaking LibLR1 aliases for the raw `Int29` and `Int2D` fields. `Int28` and `Int2A` remain raw names until behavior testing proves their in-game effect.

## Read/Write Support

Read/write. LibLR1 preserves original property order and round-trips all installed `TIMER.TIB` files byte-identically.

---

*[Back to Home](Home)*
