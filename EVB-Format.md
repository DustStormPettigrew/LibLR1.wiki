# EVB Format

EVB is the track event script format referenced by `RAB.EventScriptFile`. Files use the normal tokenized binary encoding and contain counted keyed record sections.

## Installed Coverage

The installed corpus has 14 `EVENT.EVB` files. Focused LibLR1 validation loads and byte-identically no-change round-trips all 14 and covers 352 records across the modeled shipped sections. Token `0x41` secondary-resource lookup coverage is 1 animation record and 7 sound-action records.

## Top-Level Sections

| Token | LibLR1 property | Native reader | Notes |
|---|---|---|---|
| `0x28` | `Animations` | `evb_read_animations` | Link records with model/resource refs and flags |
| `0x2A` | `Events` | `evb_read_events` | Transform/event records with optional position, model, floats, flags |
| `0x3D` | `Models` | `evb_read_models` | Transform/name records with optional vector and six-float transform |
| `0x42` | `Effects` | `evb_read_effects` | Name, value, and flags |
| `0x4B` | `Triggers` | `evb_read_triggers` | Type, duration, target |
| `0x4D` | `Checkpoints` | `evb_read_checkpoints` | Start/end integer groups and flags |
| `0x51` | `AIPaths` | `evb_read_ai_paths` | Small mode selected by token `0x36` or `0x37` |
| `0x52` | `Actions` | `evb_read_actions` | Model and collision/action refs |
| `0x53` | `SoundActions` | `evb_read_sound_actions` | Model refs and secondary-resource flag |

Ghidra also shows native readers for top-level tokens `0x29`, `0x39`, `0x55`, and `0x59`. These are kept as native-mapped semantics for now because the installed corpus covered by LibLR1 does not require them.

## Resource Lookup Flags

Token `0x41` is exposed through non-breaking `UsesSecondaryResourceLookup` aliases on `EVB_Animation` and `EVB_SoundAction`, while the raw `HasUnknown41` fields remain available. Runtime evidence from `evb_read_animations` and `evb_read_sound_actions` shows this token selecting the secondary resource/model lookup path for token `0x33` references.

Installed coverage:

- `EVB_Animation`: 1 of 8 animation records uses `0x41` (`GAMEDATA\RACEC0R3\EVENT.EVB`, id 19, model `lftdor1`).
- `EVB_SoundAction`: 7 of 7 sound-action records use `0x41` (`mmlaser1`-`mmlaser6` in `RACEC0R3`, and `beamdumy` in `RACEC2R3`).

## Record Wrapper

Each modeled section is a counted dictionary:

1. Section token
2. `[` count `]`
3. `{`
4. Repeated records:
   - token `0x27`
   - integer record id
   - optional marker such as `0x3C`
   - `{ ... }` record body
5. `}`

LibLR1 preserves record ids as dictionary keys and stores the record body in the matching section class.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 14 shipped `.EVB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when event records are modified.
