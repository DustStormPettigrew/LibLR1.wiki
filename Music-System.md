# Music System

Reference for the LEGO Racers music and playlist architecture. Evidence source is cited for each claim; inference-only claims are marked.

## TUN File Locations

Music sequence files (`.TUN`) live in the **game install root** (`D:\Games\LEGO Racers\*.TUN`), not in a `Music\` subfolder. A `Music\` directory present in some re-release distributions contains FLAC or WAV rips of the soundtrack and is not used by the game engine during normal play.

## Engine-Default TUNs

Some TUN files are loaded directly by the engine without going through a LEGOMSC playlist:

| TUN | Scene | Evidence |
|---|---|---|
| `theme.tun` | Main menu / attract screen | Binary reference (game binary inspection) |
| `Circuit1.tun` | Circuit 1 boss intro cutscene | Trace #2 (full c0 circuit run) |
| `1st.tun` | 1st place podium (C_AWARD1 cutscene) | Trace #2 |
| `2nd.tun`, `3rd.tun`, `lose_place.tun` | Other podium outcomes | **Inferred by symmetry with `1st.tun`; not directly traced.** |
| `Circuit2.tun`–`Circuit7.tun` | Boss intro cutscenes for circuits 2–7 | **Inferred from `Circuit1.tun` pattern; not yet traced.** |

## LEGOMSC Playlist Format

`LEGOMSC` is an **extensionless plain ASCII text file** with CRLF line terminators. There is no LibLR1 parser class — the format is trivial (`File.ReadAllLines`).

### Structure

```
(blank line)
N
slot1.tun
slot2.tun
...
slotN.tun
```

- **Line 1**: blank
- **Line 2**: decimal count N (number of TUN entries)
- **Lines 3..N+2**: TUN filenames, one per line

TUN filename references in LEGOMSC can differ in case from the on-disk filename. The game relies on NTFS case-insensitive resolution (e.g., `lose.tun` in LEGOMSC resolves to `Lose.tun` on disk).

### Slot Semantics (positional)

| Slot | Role | Retail value (universal) | Evidence |
|---|---|---|---|
| 1 | Race start fanfare | `start.tun` | Trace #1 (IGP single race); mod-test confirmed dispatched |
| 2 | Circuit-mode in-race music | Track-themed (e.g. `royal.tun` for RACEC0R0, `sphinx.tun` for RACEC0R2) | Trace #2 (circuit run) — confirmed dispatched |
| 3 | Race lose music | `lose.tun` / `Lose.tun` | **Inferred by symmetry; not directly mod-tested.** |
| 4 | Race win music | `win.tun` | **Inferred by symmetry; not directly mod-tested.** |
| 5..N | Per-track SFX TUNs | Track-themed (e.g. `knight.tun`, `moat.tun`, `armor.tun` on RACEC0R0) | File analysis |

### Confirmed Sample Data

**RACEC0R0** (`GAMEDATA\RACEC0R0\LEGOMSC`, 79 bytes, N=7):

| Slot | Filename |
|---|---|
| 1 | `start.tun` |
| 2 | `royal.tun` |
| 3 | `lose.tun` |
| 4 | `win.tun` |
| 5 | `knight.tun` |
| 6 | `moat.tun` |
| 7 | `armor.tun` |

**RACEC0R2** (`GAMEDATA\RACEC0R2\LEGOMSC`, 67 bytes, N=6):

| Slot | Filename |
|---|---|
| 1 | `start.tun` |
| 2 | `sphinx.tun` |
| 3 | `Lose.tun` |
| 4 | `win.tun` |
| 5 | `whip.tun` |
| 6 | `gold.tun` |

## Per-Mode Music Selection

| Mode | Music selection |
|---|---|
| **Circuit mode** | Deterministic: slot 2 of the current track's `GAMEDATA/<folder>/LEGOMSC`. Source: trace #2 confirmed `royal.tun` played during RACEC0R0 in a c0 circuit run. |
| **Single race / Time trial** | Random from an uncharacterized TUN pool. Pool composition not yet enumerated; would require systematic LEGOMSC sampling across all tracks. |
| **Attract-mode demo** | Random from the same or a similar uncharacterized TUN pool. Example: demo on RACEC0R1 (IGP) played `cannon.tun`, which is **not** RACEC0R1's slot-2 TUN (`docks.tun`). Source: trace #3. |

## Two LEGOMSCs Per Session

| File | Scene | When loaded |
|---|---|---|
| `MENUDATA\LEGOMSC` | Menu / frontend | At cold boot; again on return-to-menu |
| `GAMEDATA\<folder>\LEGOMSC` | In-race | At race start, alongside the track RAB |

These are two distinct files for two distinct scenes. Source: traces #1 and #2 (both files observed in separate phases).

## Modding Notes

- **Slot 1** (race start fanfare): confirmed dispatched — replacing the referenced TUN caused the replacement to play (mod test, trace #1).
- **Slot 2** (circuit in-race music): confirmed dispatched in circuit mode (trace #2).
- **Slots 3–4** (lose/win): inferred dispatched by symmetry with slots 1–2; not independently mod-tested.
- **Slots 5..N** (per-track SFX): loaded from LEGOMSC but dispatch timing not confirmed.
- The format permits per-track custom start/lose/win fanfares by modifying the LEGOMSC file.

## Open Questions

- Full TUN pool composition for non-circuit modes (single race, time trial, demo) — would require more LEGOMSC samples and trace coverage.
- Slots 3–4 dispatch confirmation (currently inferred only).
- Whether `MENUDATA\LEGOMSC` uses the same slot semantics as per-track LEGOMSCs (not yet analyzed).

---

*[Back to Home](Home)*
