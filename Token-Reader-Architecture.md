# Token Reader Architecture

Most LEGO Racers token formats share one native file-backed reader. This page describes that substrate and the loader shapes built on it; use the linked format pages for each format's token grammar and fields. For token values and on-disk encoding, see [Binary Encoding](Binary-Encoding).

## Shared reader

The concrete file-backed reader uses vtable `0x004DBBF8`. Its load-bearing read-path slots are:

| Slot | Native entry | Role |
|---|---|---|
| `+0x38` | `0x0047B0F0` (`lr_token_file_reader_open`) | Resolves and opens the token file, then resets reader state. |
| `+0x40` | `0x0047B9B0` (`lr_token_file_reader_report_error`) | Reports a fatal token or expectation error. |
| `+0x44` | `0x0047B350` (`lr_token_file_reader_next_token`) | Produces the next logical token; this is the loop used by token-format loaders. |

Loaders first configure their expected extension with `lr_reader_set_extension` (`0x00478F10`), then use `+0x38` to resolve/open the matching token file. The reader, rather than every individual format loader, owns pathname handling, primitive token decoding, and compression expansion. `lr_reader_read_integral` (`0x00479220`) is a direct helper, not another reader vtable slot.

## Lazy, transparent decompression

Expansion happens inside `+0x44`, not as a whole-file pre-pass. The next-token state machine handles `0x14` as an inline-array repeat and `0x16` as a struct-template definition, then continues until it can return a logical token to the format loader.

This path is unconditional: it has no extension or header gate. Raw files simply do not encounter those controls, while compressed files expand them lazily. Compression is therefore **per file, not per format**; the same format can ship raw and compressed members. A reader or tool that accepts raw tokens remains compatible with the game's input path. See [Binary Encoding](Binary-Encoding) for the control-token encoding.

## Loader archetypes

The archetype describes **parse-time construction dispatch**, not whether the resulting runtime object is polymorphic.

| Archetype | Construction path | Formats |
|---|---|---|
| **A — direct switch** | Reader `+0x44` feeds direct token switches and fixed/keyed record readers. | [ADB](ADB-Format), [BDB](BDB-Format), [BVB](BVB-Format), [CCB](CCB-Format), [CDB](CDB-Format), [CEB](CEB-Format), [CMB](CMB-Format), [CPB](CPB-Format), [CRB](CRB-Format), [DDB](DDB-Format), [EMB](EMB-Format), [EVB](EVB-Format), [GCB](GCB-Format), [GDB](GDB-Format), [GHB](GHB-Format), [LEB](LEB-Format), [LSB](LSB-Format), [MAB](MAB-Format), [MDB](MDB-Format), [PCB](PCB-Format), [PWB](PWB-Format), [RAB](RAB-Format), [RCB](RCB-Format), [RRB](RRB-Format), [SDB](SDB-Format), [SKB](SKB-Format), [SPB](SPB-Format), [TDB](TDB-Format), [TGB](TGB-Format), [TIB](TIB-Format), [TMB](TMB-Format), [TRB](TRB-Format), [WDB](WDB-Format) |
| **B — polymorphic factory** | A subclass tag selects a constructor; the selected HZB object then loads through its own virtual `+0x10` slot. | [HZB](HZB-Format) only |
| **C — menu/dictionary** | A wrapper reads through reader `+0x44`, then passes each token to the menu/resource object's virtual `+0x14` handler. | [MSB](MSB-Format), [MIB](MIB-Format), [IDB](IDB-Format), [FDB](FDB-Format) |
| **D — raw/media** | Format-specific raw or media loading; no shared token-reader open. | [BMP](BMP-Format), [LRS](LRS-Format), [SBK](SBK-Format), [SRF](SRF-Format), [JAM](JAM-Format) |

For C, the concrete token handlers are MSB `0x004529C0` and MIB `0x004A29D0`, both at their respective menu-object `+0x14` slots. For B, the `+0x10` load slot belongs to the already-selected HZB object, not to the shared reader.

[CRSTMGR](CRSTMGR-Format), [LCOLORS](LCOLORS-Format), and [LPIECE](LPIECE-Format) are not separate reader-facing formats: they are logical abstractions over collections held **inside** [LEB](LEB-Format) files, so they inherit LEB's archetype-A load path rather than opening the reader independently. Their format pages document those collections; the reader substrate reaches them only through LEB.

> **Tagged is not polymorphic.** A tagged element on disk is not evidence of factory construction. [EVB](EVB-Format) and [CEB](CEB-Format) have tagged sections, but both are A: their loaders use direct top-level switches and typed sub-loaders. HZB is the sole B factory. Likewise, an A loader may still create runtime objects with virtual behavior; the classification only describes how parsing constructs the object graph.

## Dormant writers and tooling implications

The executable retains two compiled writer families, but neither has a runtime caller:

- The text writer, vtable `0x004DBA60`, emits the human-readable `.??F` source form: punctuation, decimal values, quoted strings, and layout whitespace. Its three text serializers—[GHB](GHB-Format), [GCB](GCB-Format), and [GDB](GDB-Format)—are compiled in but have zero incoming call references, so they are offline-only entrypoints.
- The raw binary writer is the output side retained on the reader table, `0x004DBBF8 +0x4C..+0x74`. It can emit raw token bytes but has no code callers and no compression construction path.

Neither writer emits `0x14`/`0x16` compression records, and the shipped executable contains no compressor. Shipped compression is offline-tool output. For tooling, the faithful in-game-compatible writer target is therefore a raw token stream: the reader accepts it transparently, but an in-game path cannot byte-identically reproduce a compressed original. See [Binary Encoding](Binary-Encoding) for the raw primitive encoding details.

## Count-cap allowlist

Hard native count caps are an allowlist, not general validation:

| Scope | Native cap |
|---|---|
| [CPB](CPB-Format) checkpoints | `254` |
| [PCB](PCB-Format) hats, faces, torsos, legs, head-hats | `40`, `30`, `30`, `30`, `40` respectively |
| [JAM](JAM-Format) raw archive directory | Each directory count is `<= 100000` |

For shared-reader formats, CPB plus the five PCB table caps are the six hard count caps. Every other shared-reader loader trusts its count and allocates the usual `count * stride + 4` shape without a count bound. This stream-trusting profile is why malformed files can silently exit or crash rather than producing a clean validation error. JAM is the separate raw/container case listed above.

## Reading order

Start here to choose the correct loader model, then use the linked format page for the grammar and field inventory. Refer to [Binary Encoding](Binary-Encoding) for token and compression controls, and [Extension Reference](Extension-Reference) for the source/binary extension convention.

---

*[Back to Home](Home)*
