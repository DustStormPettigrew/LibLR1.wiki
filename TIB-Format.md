# TIB — Race Timer List

TIB stores timers that alternate between on and off durations and dispatch EVB event IDs. The canonical names come from the matched 1999 `RaceTimerList` loader and timer update path.

## Top-Level Block

| Token | Canonical LibLR1 property | Type |
|---|---|---|
| `0x27` | `Timers` | `TIB_Unknown27[]` |

## Timer Properties

| Token | Canonical property | Meaning |
|---|---|---|
| `0x28` | `OnDurationMs` | On-phase duration |
| `0x29` | `OffDurationMs` | Off-phase duration |
| `0x2A` | `EventId` | EVB event ID dispatched by the timer; `-1` suppresses dispatch |
| `0x2D` | `InitialDelayMs` | Delay before timer registration |

Tokens `0x28` and `0x29` may be bare or carry a value. When token `0x2B` appears immediately beneath one of them, it marks that duration for runtime randomization and introduces the integer upper bound. `0x2B` is not an independent timer property.

LibLR1 exposes the distinction through `HasOnDuration`, `HasOnDurationValue`, `RandomizeOnDuration`, and the corresponding off-duration properties. It preserves the original property order and bare/explicit shape.

The former `Unknown27`, `Entries`, `IntXX`, `ScheduleThreshold`, `EventIndex`, and `SchedulerRegistrationGate` views remain for source compatibility; the public compatibility aliases are marked `[Obsolete]`. Raw public storage fields remain only where replacing them would break binary compatibility.

## Runtime Behavior

The timer alternates between the on and off durations. Randomized phases derive a fresh value from the stored upper bound. A nonzero initial delay counts down before registration; the callback then sends `EventId` through the EVB activation path.

## Read/Write Support

The ten-corpus matrix discovered, parsed, wrote, and byte-identically reproduced 71 TIB files with zero failures. The matched executable demonstrates the reader and runtime semantics but contains no original TIB writer.

---

*[Back to Home](Home)*
