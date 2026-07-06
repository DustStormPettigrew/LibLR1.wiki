# TRB — Trigger Binary

Trigger volume records. Each TRB file holds an array of `TRB_Unknown27` structs.
Confirmed name: Trigger Binary per ben221199/LR1. Distinct from TGB (also Trigger Binary).

Two filenames appear in the shipped game:

- `ENVIRON.TRB` — environment/ambient triggers (per-track)
- `MAINTRIG.TRB` — main race triggers including start/finish, doors, shortcuts (per-track)

One outlier file (`RACEC0R2\NEWTRIG.TRB`) replaces the MAINTRIG slot on that track and appears to be a dev variant.

## Top-Level Block

| Block ID | Hex | Type |
|---|---|---|
| Unknown 27 | `0x27` | `TRB_Unknown27[]` (struct array) |

## TRB_Unknown27 Properties

| Property | Hex | Type | Handler | Semantic | Presence (corpus, 275 records) |
|---|---|---|---|---|---|
| Position | `0x29` | LRVector3 | base reader | World-space trigger volume center | 100% |
| Radius | `0x2A` | float | base reader | Trigger volume radius (15–1000, often round magic values) | 100% |
| Int2B | `0x2B` | int | base reader | Per-track trigger ID; band correlates with trigger class — see [Trigger Classes](#trigger-classes) | 100% |
| UnusedFlag2C | `0x2C` | flag | `trb_load` | LibLR1-supported and runtime-tolerated, but unobserved in shipped files; gates load-time-only post-processing | 0% |
| Name | `0x2D` | string | `trb_load` | Dispatcher key for named triggers (resolved at load to dispatcher-table index). Must be intercepted by `trb_load` before delegation since the base reader rejects `0x2D` | 6.5% overall; 0% ENVIRON, 18.6% MAINTRIG, 28.6% NEWTRIG |
| UnusedInt2E | `0x2E` | int | `trb_load` | Vestigial; present in 1 of 275 shipped records (NEWTRIG only). Same delegation logic as `0x2D` | 0.4% |
| Bool2F | `0x2F` | flag | base reader | Marks ambient (non-dispatched) triggers; mutually exclusive with `Name` — see [Trigger Classes](#trigger-classes) | 74.5% |

## Runtime Layout

Confirmed via Ghidra trace of `trb_load` (`0x00445b70`), `trigger_base_record_read` (`0x00447210`), and `trigger_load_sibling` (`0x00446e80`). The base reader writes to fixed offsets in a 0x1C-byte staging struct supplied by the caller; both loaders share that staging shape and dispatch the same property IDs (`0x29`..`0x2F`). They differ only in runtime persistence:

- `trb_load` produces 0x58-byte runtime records — used for the scripted, named-dispatch trigger file (MAINTRIG.TRB, path base `this+0x6e4`).
- `trigger_load_sibling` produces 0x3C-byte runtime records via `lr_process_renderer_00446d10` — used for the ambient trigger file (ENVIRON.TRB, path base `this+0x4b4` + extension `this+0x112`).

Both loaders Y-flip the staging-struct float at offset `+0xC` (`Position.Y`) when the mirror flag is set, identical mechanism to `cpb_load_checkpoints`.

The sibling at `0x00446e80` is therefore **not** a separate file format. TIB is loaded by a different function (`lr_process_renderer_004468e0`, the third trigger-file load in `lr_update_game_state_00419b20`); see [Unknowns-Audit § TIB](Unknowns-Audit.md#tib).

### Staging-struct offsets (base reader)

`trigger_base_record_read` writes to fixed offsets in a 0x1C-byte staging struct supplied by the caller. Both `trb_load` and `trigger_load_sibling` allocate this struct on stack and copy into their respective runtime record sizes after the record body terminator. Confirmed offsets:

| Staging offset | Field | Property | C type |
|---|---|---|---|
| `+0x04` | Int2B | `0x2B` | uint32 |
| `+0x08` | Position.X | `0x29` | float |
| `+0x0C` | Position.Y | `0x29` | float (Y-flip target when mirror flag set) |
| `+0x10` | Position.Z | `0x29` | float |
| `+0x14` | Radius | `0x2A` | float |
| `+0x18` | Bool2F | `0x2F` | uint32 (literal `1` when set) |

Staging offset `+0x00` is the caller-supplied context pointer (`uStack_28 = *(undefined4 *)((int)this + 8)` in `trigger_load_sibling`); the base reader does not touch it. `trb_load`'s persistence into the 0x58-byte runtime record presumably extends past `+0x18` with `Name` (resolved-index), `UnusedInt2E`, and dispatcher / callback fields, but that path is not yet decompiled.

| File Property | Runtime Offset | Type | Notes |
|---|---|---|---|
| Int2B (0x2B) | `+0x04` | `uint32` | Stored as full 32-bit int; not narrowed |
| Position.X (0x29) | `+0x08` | `float` | |
| Position.Y (0x29) | `+0x0C` | `float` | Negated when `trb_load`'s last parameter is non-zero |
| Position.Z (0x29) | `+0x10` | `float` | |
| Radius (0x2A) | `+0x14` | `float` | |
| Bool2F (0x2F) | `+0x18` | `uint32` | Presence flag; set to `1` when token present |
| UnusedFlag2C (0x2C) | (load-time only) | flag | Passed as a parameter to a per-record post-process function; not stored in the record |
| Name (0x2D) resolved index | `+0x38` | `uint32` | Resolved at load time to an index into a 100-byte-stride dispatcher table at game-state `+0xA8` |
| HasName flag | `+0x30` | `uint32` | Set to `1` when Name was present in the file |

## Engine Notes

- **`UnusedFlag2C` (property `0x2C`)** is LibLR1-supported and runtime-tolerated, but unobserved in shipped files (verified across 275 records in 28 files). It gates additional per-record post-processing during load. Keep it as structural/tolerance support until behavior testing proves an editor-facing meaning.
- **Trigger dispatch is name-based, not enum-based.** TRB has no type field equivalent to CPB's checkpoint type (0=exit, 1=start/finish, 2=intermediate). Trigger behavior is selected by resolving `Name` to a dispatcher table index at load time. Records without `Name` have no dispatcher binding.
- **Int2B semantics remain unresolved.** Stored as full uint32 at runtime, consistent with the banded categorical ID structure observed in the corpus dump. Resolution requires tracing consumers of records at runtime offset `+0x04`.

## Trigger Classes

`Bool2F` and `Name` are mutually exclusive across the entire corpus (0 of 275 records carry both). Combined with `Int2B`, they partition records into three disjoint classes with non-overlapping `Int2B` bands:

| Class | Count | Bool2F | Name | Int2B range | File distribution |
|---|---|---|---|---|---|
| Ambient | 205 | set | unset | 0..206 | 100% of ENVIRON; ~5% of MAINTRIG |
| Named | 18 | unset | set | 1000..1076 | MAINTRIG and NEWTRIG only |
| Anonymous main | 52 | unset | unset | 1..302 | MAINTRIG and NEWTRIG only |

The shared base reader `trigger_base_record_read` (`0x00447210`) handles only four property IDs: `0x29` (Position), `0x2A` (Radius), `0x2B` (Int2B), and `0x2F` (Bool2F). Any other property byte routes to the reader's error handler. The three trigger classes therefore correspond to a protocol-level capability split:

- **Ambient** records carry only base-reader-supported properties. Both `trb_load` (0x58-byte runtime record) and `trigger_load_sibling` (0x3C-byte runtime record) can persist them. All ENVIRON.TRB records fall here by definition — ENVIRON.TRB is loaded via the lighter `trigger_load_sibling` path which never calls anything beyond the base reader.
- **Named** records require `Name` (`0x2D`). Since the base reader rejects `0x2D`, only `trb_load` (the MAINTRIG.TRB / NEWTRIG.TRB path) can read them.
- **Anonymous-main** records are also `trb_load`-only because they appear in MAINTRIG / NEWTRIG (not ENVIRON); they don't strictly require any non-base property but co-locate with Named records in those files.

Observations:

- **Universal sentinel pair `Int2B = 100` and `Int2B = 102`** appear exactly once each in every MAINTRIG.TRB and in NEWTRIG.TRB, always in the Anonymous-main class. Strong magic-ID signal; likely hardcoded handler bindings (candidates: lap-counter, start-grid).
- **Name values are hand-typed.** The same logical trigger appears with typo variants across tracks (`startfin`, `strtfin`, `starfin`, `start`), and the same `Name` resolves to different `Int2B` values per track (e.g., `startfin` → 1000, 1002, 1021, 1026, 1032, 1033, 1059). `Int2B` is per-track, hand-assigned; `Name` is the dispatcher binding key.
- **Anonymous-main triggers** include track-specific low-ID groups (1..15) and clustered ranges (200..211, 300..302) co-located with the universal 100/102 pair. They are scripted but not name-dispatched — gameplay logic must consume `Int2B` directly.

## Notes

- `Int2B` is **not** a trigger-type enum. A prior hypothesis mapping it to the runtime `LR_CheckpointTrigger[+0x20]` type field (0=exit, 1=start/finish, 2=intermediate) is disproven by both the value distribution (75 distinct values, 0–1076) and by Ghidra: that runtime field belongs to CPB-derived structures, not TRB. See `reconciliation-notes.md`.
- Runtime trigger type at `LR_CheckpointTrigger[+0x20]` is set elsewhere — its construction site is not in `trb_load` or `cpb_load_checkpoints`. Open Ghidra task.
- `Vec29` → `Position`, `Float2A` → `Radius`, `String2D` → `Name`, and `Int2E` → `UnusedInt2E` renames are all corpus-validated.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 28 shipped `.TRB` files covering 275 trigger records. LibLR1 now writes trigger records and preserves original bytes for unchanged path-loaded files. Trigger class semantics remain conservative where runtime behavior is not fully traced.

Track Editor consumes the confirmed fields for display: the Triggers tab lists source file, class, name, position, and radius, and the 3D view draws radius rings from `Position`/`Radius`. `UnusedFlag2C` remains hidden structural compatibility support.

---

*[Back to Home](Home)*
