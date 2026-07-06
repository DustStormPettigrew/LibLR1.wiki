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
| Int2A / EventId | `0x2A` | int |
| Int2D / SchedulerRegistrationGate | `0x2D` | int |

`0x28` and `0x29` may be bare properties with no value, or may carry an explicit value introduced by inline sub-marker `0x2B`. `0x2B` is not a top-level property ID in TIB.

Installed corpus validation (`--timer-formats`, 2026-07-02): 14 `TIMER.TIB` files, 9 records, `explicit28=1`, `explicit29=3`.

## Runtime Mapping

Live Ghidra trace of `lr_load_tib_texture_index` / `tib_init_entry` maps fields as:

| Property | Runtime offset | Notes |
|---|---|---|
| Int28 | `+0x10` | Stored directly and later used as one side of the alternating scheduler interval. If explicit marker `0x2B` sets flag bit `0x2`, the value is randomized before rescheduling. The actual in-game effect still depends on the event/action callback, so the raw name remains conservative. |
| Int29 / ScheduleThreshold | `+0x14` | Passed into the initial runtime scheduler object as its threshold when `Int2D` is zero, and later used as the other side of the alternating scheduler interval. If explicit marker `0x2B` sets flag bit `0x4`, the file value is a random upper bound and the runtime stores a PRNG-derived threshold. |
| Int2D / SchedulerRegistrationGate | `+0x18` | Initial delay/gate. If zero, `FUN_00446880` creates/registers a runtime scheduler object immediately using `ScheduleThreshold` after any randomization. If nonzero, `lr_race_tick` decrements the value by frame/race delta and registers the object with `Int28` after the countdown reaches zero. |
| Int2A / EventId | `+0x20` | Stored directly. The scheduler callback passes it to the EVB event/action helpers; `-1` skips this dispatch. |

`ScheduleThreshold`, `SchedulerRegistrationGate`, and `EventId` are non-breaking LibLR1 aliases for the raw `Int29`, `Int2D`, and `Int2A` fields. `Int28` remains raw because the trace proves scheduler interval behavior, not a final visual or gameplay-effect name.

Runtime callback notes:

- `FUN_00446c40`, called from `lr_race_tick`, decrements nonzero `SchedulerRegistrationGate` values and registers delayed entries when the countdown expires.
- `FUN_00446710`, reached through the scheduler object vtable, alternates between the `Int28` and `ScheduleThreshold` intervals.
- The callback calls `00443a80` / `00443cd0` with `EventId` when the value is not `-1`; those helpers scan EVB record arrays for matching ids and invoke the matching record action/clear paths.

## Read/Write Support

Read/write. LibLR1 preserves original property order and round-trips all installed `TIMER.TIB` files byte-identically.

---

*[Back to Home](Home)*
