# LRS — Save / Leaderboard Format

> 2026-06 LRS correction: the input, SetTag, and color sections below are superseded by the following canonical model. Older tables remain as historical investigation notes only.

## Save-Slot Storage Layout

The game's save manager exposes **16 slots** (indices `0..15`), each backed by a numbered subdirectory under `<install>\Save\` (e.g., `Save\0\`, `Save\1\`, ...). The manager constructor at `lr_save_manager_construct` (`0x00497b50`) allocates all 16 child slot objects, and each slot's `ensure_directory` step (`0x004b2fe0`) calls `CreateDirectoryA` on first access — which is why fresh PC installs end up with `Save\0..Save\15` precreated.

On PC the active slot count is **immediately capped to 1** in `lr_save_manager_init_pc` (`0x0042a4e0`): the manager reports `0x10`, the init wrapper clamps to `1` if greater, and only slot index `0` is requested thereafter. The save filename inside any slot is hard-coded as `LEGORac1` (`0x0042aa00`, `0x0042aa30`).

Folders `Save\1\` through `Save\15\` are **vestigial console-era infrastructure** with no PC entry point. There is no hidden multi-save selector in the shipped PC build.

## Input Devices and Keyboard Layouts

`0x036A` and `0x036E` select the input device for player 1 and player 2 respectively: `0x00` gamepad, `0x02` keyboard layout 1, `0x03` layout 2, and `0x04` layout 3. Preserve unknown `0x01` unchanged. The keyboard data is three shared layouts, not P1/P2 binding data. `0x0438-0x047F` is reserved/unused header padding and must be preserved unchanged.

| Layout | Binding offsets | Default controls |
|---|---|---|
| 1 | `0x03C1-0x03E1` | Left, Right, Up, Down, Enter, Right Ctrl, M, Space, Right Alt |
| 2 | `0x03E8-0x0409` | A, D, W, X, Left Alt, Q, E, Left Shift, Z |
| 3 | `0x0410-0x0430` | Num4, Num6, Num8, Num2, Right Shift, Num3, Num7, Num Enter, Num9 |

Each row is Turn Left, Turn Right, Accelerate, Brake, Power Up, Camera View, Toggle Display, Power Slide, Look Backwards; each value is a DIK scancode in a 4-byte slot.

### Gamepad Bindings (Partial)

The controlled P2 mapping is: Accelerate `0x037A`, Brake `0x037E`, Power Up `0x0383`, Camera View `0x0387`, Toggle Display `0x038B`, Power Slide `0x038F`, Look Backwards `0x0393`. Turn left/right are locked X-axis bindings at `0x0375`/`0x0379` with `0x40` axis markers. `0x30` marks a button, `0x40` an axis, and `0x10` an empty/separator slot. P1 gamepad location and full axis/device encoding remain open.

## Canonical SetTag and Color Validation

`Color` is an index into `L_COLORS.LEB`, not a freely valid enum. The ten exact names are `black`, `white`, `biege`, `ltgray`, `dkgray`, `red`, `brown`, `yellow`, `green`, `blue`. The game validates the selected color against the resolved piece's CSET entry; invalid `(piece_name, color_name)` combinations corrupt the record on load. See [CSET-Format](CSET-Format).

| SetTag | CSET | Chassis | Set |
|---:|---|---|---|
| `0x00` | — | any | Chassis-built-in pieces |
| `0x0B` | `jt_cset.leg` | `jtchas0` | Johnny Thunder |
| `0x0C` | `gm_cset.leg` | `gm_chas0` | Gypsy Moth |
| `0x0D` | `bvb_cset.leg` | `bvbcha0` | Baron Von Barron |
| `0x0E` | `bb_cset.leg` | `bbchas0` | Basil the Bat |
| `0x0F` | `cr_cset.leg` | `crchas0` | Captain Redbeard |
| `0x10` | `kk_cset.leg` | `kkchas0` | King Kahuka |
| `0x11` | `dp_cset.leg` | `ddchas0` | Default Set 1 |
| `0x12` | `da_cset.leg` | `dbchas0` | Default Set 2 |
| `0x13` | `ds_cset.leg` | `dcchas0` | Default Set 3 |
| `0x14` | `dc_cset.leg` | `dachas0` | Default Set 4 |
| `0x15` | `rr_cset.leg` | `rrchas0` | Rocket Racer |
| `0x16` | `vv_cset.leg` | `vvchas0` | Veronica Voltage |

The `.LRS` extension is used by LEGO Racers for three distinct file types that share an identical on-disk structure:

| File | Role |
|---|---|
| `Save\<slot>\LEGORac<N>` | Player save slot — one per save directory |
| `MENUDATA\DEFAULT.LRS` | Default racer roster (14 records) |
| `MENUDATA\QBUILD.LRS` | Quick Build racer roster (25 records) |

Also present: `MENUDATA\<lang>\QBUILD.LRS` (one per language subdirectory, 11 copies). Behavioral differences live at the engine layer. The on-disk format is identical across all three.

**Does NOT use the token-based binary encoding.** `BinaryFileHelper.Decompress()` is not applicable. The file is fixed-record data wrapped in the save block codec: each 128-byte file block stores 127 data bytes followed by a one-byte arithmetic checksum.

## File-Level Layout

```
Offset   Encoded size   Decoded size   Field
0x0000   1152           1143           Header / progression / leaderboard data (see Header Structure)
0x0480   N × 640        N × 557        Car record array
```

- **Physical record count** is NOT stored in the file. Derive on read: `N = (fileSize - 1152) / 640`.
- The checksum wrapper is the only encoding layer: `1143 / 127 = 9` header blocks and `ceil(557 / 127) = 5` blocks per racer record. Checksum bytes are not part of the decoded header or car payload.
- The formula is exact for known samples:
  - `DEFAULT.LRS` (10 112 bytes): 14 records
  - `QBUILD.LRS` (17 152 bytes): 25 records
  - `LEGORac1 / Save\0\` (1 792 bytes): 1 record

## Header Structure

The on-disk header is exactly `0x480` (1152) encoded bytes and decodes to `0x477` (1143) data bytes. The decoded portions below were verified against `DEFAULT.LRS`, `QBUILD.LRS`, controlled progression saves (`100/110/111/112_LEGORac1`), and `ALL_LEGORac1`.

### File Flags And Counters

| Offset | Size | Field | Notes |
|---|---:|---|---|
| `0x0000-0x0001` | 2 | Magic | Constant ASCII `"LR"` (`4C 52`) |
| `0x0002` | 1 | Active racer count | `uint8`. Active roster entries, not physical record-array length. Verified: DEFAULT=`4`, QBUILD=`24`, one-racer save=`1`, six-racer save=`6`, fully-unlocked save=`25` (`0x19`). |
| `0x0003-0x0004` | 2 | Encoded header size | Constant `80 04`; big-endian `0x0480`, the encoded header length. |
| `0x0005` | 1 | Boss-set unlock flags | `uint8` bitmask. `00` = none unlocked; `FF` = all unlocked. Fully mapped below. |
| `0x0006` | 1 | Circuit-cleared flags | `uint8` bitmask. Bits 1-6 are mapped below; bits 0 and 7 remain open. |
| `0x0007` | 1 | VV time-trial flags, low byte | Bits 0-7 correspond to leaderboard blocks 0-7. |
| `0x0008` | 1 | VV time-trial flags, high byte | Bits 0-3 correspond to leaderboard blocks 8-11. |

### Boss-Set Unlock Flags

`0x0005` unlocks the themed brick set associated with each boss:

| Bit | Boss | Brick set | Evidence |
|---:|---|---|---|
| 0 | Captain Redbeard | `cr_brks` | Direct C0-C7 progression diff |
| 1 | Gypsy Moth | `gm_brks` | Direct C0-C7 progression diff |
| 2 | Basil | `bb_brks` | Direct C0-C7 progression diff |
| 3 | Johnny Thunder | `jt_brks` | Direct C0-C7 progression diff |
| 4 | King Kahuka | `kk_brks` | Direct C0-C7 progression diff |
| 5 | Baron von Barron | `vb_brks` | Direct C0-C7 progression diff |
| 6 | Rocket Racer | `rr_brks` | Direct C0-C7 progression diff |
| 7 | Veronica Voltage | `vv_brks` | Inferred from `ALL_LEGORac1`: bit 7 sets with all 12 VV trials complete, not campaign progression |

### Circuit-Cleared Flags

`0x0006` tracks advancement past normal championship circuits, not clean/gold completion. The C2 test save advanced past Gypsy Moth after a non-clean run and still set bit 2. Rocket Racer is the final boss race rather than a championship circuit: beating Rocket Racer sets boss bit 6 at `0x0005` but does not change `0x0006`.

| Bit | Semantics | Status |
|---:|---|---|
| 0 | Unknown; never set in the controlled or fully-unlocked saves | Open |
| 1 | Captain Redbeard's circuit cleared | Resolved |
| 2 | Gypsy Moth's circuit cleared | Resolved |
| 3 | Basil's circuit cleared | Resolved |
| 4 | Johnny Thunder's circuit cleared | Resolved |
| 5 | King Kahuka's circuit cleared | Resolved |
| 6 | Baron von Barron's circuit cleared | Resolved |
| 7 | Unknown; not set by Rocket Racer | Open |

### Track Block And Time-Trial Mapping

`0x0007` and `0x0008` form a 12-bit time-trial completion mask. A set bit means that the associated leaderboard block's track has been beaten in time trial.

| Block | Flag bit | Track | Abbrev |
|---:|---|---|---|
| 0 | `0x0007`, bit 0 | Imperial Grand Prix | IGP |
| 1 | `0x0007`, bit 1 | Dark Forest Dash | DFD |
| 2 | `0x0007`, bit 2 | Magma Moon Marathon | MMM |
| 3 | `0x0007`, bit 3 | Desert Adventure Dragway | DAD |
| 4 | `0x0007`, bit 4 | Tribal Island Trail | TIT |
| 5 | `0x0007`, bit 5 | Royal Knights Raceway | RKR |
| 6 | `0x0007`, bit 6 | Ice Planet Pathway | IPP |
| 7 | `0x0007`, bit 7 | Amazon Adventure Alley | AAA |
| 8 | `0x0008`, bit 0 | Knightmare-Athon | KNA |
| 9 | `0x0008`, bit 1 | Pirate Skull Pass | PSP |
| 10 | `0x0008`, bit 2 | Adventure Temple Trail | ATT |
| 11 | `0x0008`, bit 3 | Alien Rally Asteroid | ARA |

### Leaderboard Table

`0x0009-0x030D` contains 12 fixed track blocks. Each block is 64 bytes: a 32-byte lap record followed by a 32-byte race record.

| Record offset | Size | Field | Notes |
|---:|---|---|---|
| `0x00-0x03` | 4 | Time | Little-endian `uint32`, milliseconds |
| `0x04-0x1F` | 28 | Driver name | UTF-16LE, up to 14 code units, zero-padded |

An unplayed record has zero time and an all-zero name field. Structural `00` padding appears after every two track blocks at `0x0089`, `0x010A`, `0x018B`, `0x020C`, and `0x028D`. All twelve observed saves (C0-C7, 110-112, and ALL) contain zero in every position; the bytes carry no per-pair data. The five padding bytes delimit six positional pairs: (IGP, DFD), (MMM, DAD), (TIT, RKR), (IPP, AAA), (KNA, PSP), and (ATT, ARA).

| Range | Content |
|---|---|
| `0x0009-0x0048` | Block 0: lap, then race |
| `0x0049-0x0088` | Block 1: lap, then race |
| `0x0089` | Separator |
| `0x008A-0x00C9` | Block 2: lap, then race |
| `0x00CA-0x0109` | Block 3: lap, then race |
| `0x010A` | Separator |
| `0x010B-0x014A` | Block 4: lap, then race |
| `0x014B-0x018A` | Block 5: lap, then race |
| `0x018B` | Separator |
| `0x018C-0x01CB` | Block 6: lap, then race |
| `0x01CC-0x020B` | Block 7: lap, then race |
| `0x020C` | Separator |
| `0x020D-0x024C` | Block 8: lap, then race |
| `0x024D-0x028C` | Block 9: lap, then race |
| `0x028D` | Separator |
| `0x028E-0x02CD` | Block 10: lap, then race |
| `0x02CE-0x030D` | Block 11: lap, then race |

### Settings Region (`0x034F-0x040B`)

The settings bytes below were decoded by controlled option, language, and controller-binding saves. `0x030E-0x034E` remains zero padding in the tested fixtures; bytes outside the mapped settings fields should be preserved.

#### Game Options

| Offset | Field | Range |
|---|---|---:|
| `0x034F` | DefaultOpponentCount | 0-5 |
| `0x0362` | MusicVolume | Confirmed music volume byte; `0xFF` is 100%. |
| `0x0363` | SoundsVolume | Confirmed sound-effects volume byte; `0xFF` is 100%. |
| `0x0365` | LanguageId | 0-9; see mapping below |
| `0x0366` | DefaultLapCount | 1-5 |

`0x0367` is `CurrentDriverSlot`; it compacts with the racer list.

#### Controller Bindings

Each control is a one-byte DirectInput `DIK_*` scancode. See the [DirectInput keyboard state reference](https://learn.microsoft.com/en-us/windows/win32/api/dinput/ns-dinput-c_dijoystate2).

| Player | Offset | Control | Default |
|---|---|---|---|
| P1 | `0x03C1` | Turn Left | `0xCB` Left Arrow |
| P1 | `0x03C5` | Turn Right | `0xCD` Right Arrow |
| P1 | `0x03C9` | Accelerate | `0xC8` Up Arrow |
| P1 | `0x03CD` | Brake | `0xD0` Down Arrow |
| P1 | `0x03D1` | Power Up | `0x1C` Enter |
| P1 | `0x03D5` | Camera View | `0x9D` Right Ctrl |
| P1 | `0x03D9` | Toggle Display | `0x32` M |
| P1 | `0x03DD` | Power Slide | `0x39` Space |
| P1 | `0x03E1` | Look Backwards | `0xB8` Right Alt |
| P2 | `0x03E8` | Turn Left | `0x1E` A |
| P2 | `0x03EC` | Turn Right | `0x20` D |
| P2 | `0x03F0` | Accelerate | `0x11` W |
| P2 | `0x03F4` | Brake | `0x2D` X |
| P2 | `0x03F8` | Power Up | `0x38` Left Alt |
| P2 | `0x03FC` | Camera View | `0x10` Q |
| P2 | `0x0401` | Toggle Display | `0x12` E |
| P2 | `0x0405` | Power Slide | `0x2A` Left Shift |
| P2 | `0x0409` | Look Backwards | `0x2C` Z |

Each binding occupies a four-byte slot. P1's scancode is at `+1`; P2's first six scancodes are at `+0`. The engine's `0x03FF` state byte overlaps the expected P2 slot, so P2's final three bindings begin at `0x0401`, not `0x0400`.

#### LanguageId Mapping

| Value | Language |
|---:|---|
| 0 | English |
| 1 | Spanish |
| 2 | French |
| 3 | Deutsch |
| 4 | Italian |
| 5 | Dansk |
| 6 | Svenska |
| 7 | Norsk |
| 8 | Nederlands |
| 9 | Suomi |

#### Session State Bytes

Earlier notes treated file offsets `0x037F` and `0x03FF` as session-state bytes. Both offsets end in `0x7F` within their 128-byte save blocks, so they are checksum bytes in the save block wrapper and are not decoded header fields.

### Save Block Checksums

The game validates every 128-byte file block before copying the first 127 bytes into memory. File offsets ending in `0x7F` within each block are checksum bytes, not header or record payload. Readers should expose decoded data to format consumers and preserve/write the checksum wrapper at the file boundary.

### File Mutation Behavior

- Create grows the file by one 640-byte record.
- Delete logically compacts records upward but does not shrink the physical file; the vacated final slot may retain an orphaned residual record.
- Copy overwrites the next physical slot; edit mutates the selected record in place.

LibLR1 preserves residual slots by default for byte-identical round-trips. `LRS.NormalizeOnSave = true` zero-fills physical slots beyond `ActiveRacerCount` for a clean save.

## Per-Record Layout

Each file record is `0x280` (640) encoded bytes and decodes to `0x22D` (557) data bytes. All fields little-endian.

| Record Offset | Size | Type | Field | Notes |
|---|---:|---|---|---|
| 0x00 | 28 | UTF-16LE | Name | Null-terminated, zero-padded to 28 bytes (14 code units) |
| 0x1C | 4 | byte[4] | ConfigBytes | Minifig part indices: Head, Hat, Legs, Body. Upper bits are unused; LR1 has no minifig variant system. See [ConfigBytes-Mapping](ConfigBytes-Mapping). |
| 0x20 | 1 | uint8 | RecordIdRaw | Bit 7 is `IsLive`; low nibble is immutable `FaceSlot` selected at character creation; bits 4-6 are reserved (observed zero). |
| 0x21 | 9 | ASCII | ChassisTag | Null-terminated, zero-padded (e.g. `dachas0`, `crchas0`, `PLAYER`) |
| 0x2A | 1 | uint8 | BrickCount | Includes chassis as implicit brick #0 |
| 0x2B | 5 | byte[5] | HeaderPad | Padding/flags; preserve raw |
| 0x30 | 3 | byte[3] | KartMetadata / TemplateMarker | Byte 0 is a chassis-scoped build-style/handling-category identifier inherited from the source QuickBuild template when a kart is loaded or edited. It is not a global ordinal: different templates on the same chassis may share a value. Exact runtime semantics remain open; see the observed matrix below. |
| 0x33 | `(BrickCount - 1) * 8` | BrickPlacement[] | Bricks | Sequential standard brick records |
| after bricks | variable | byte[] | TrailingBytes | Padding and unsupported extended-form data; preserve decoded bytes |

**Brick count note:** `BrickCount` includes the chassis as implicit brick #0. For fully decoded standard records, stored `BrickPlacement` entries = `BrickCount - 1`. Empty/sentinel slots may use `BrickCount = 0`.

**Compatibility note:** all observed brick type tokens use the standard 8-byte `BrickPlacement` layout below, including `0x14`. LibLR1 decodes the observed token values and preserves genuinely unsupported trailing bytes verbatim in `TrailingBytes` for byte-identical round-trip.

### TemplateMarker / BuildStyle (KartMetadata byte 0)

Every observed `PLAYER` and `CHAMP` record in `QBUILD.LRS` has a `TemplateMarker` matching the QuickBuild template on the same chassis with the same `BrickCount`. This confirms the value is template-inherited rather than recomputed from kart contents.

| Chassis | QB1 | QB2 | Source records |
|---|---:|---:|---|
| `ddchas0` | `0x08` | `0x01` | SET11/SET12, COOLDUDE, ROBOTWIZARD pre/post-edit |
| `dbchas0` | `0x08` | `0x08` | SET21/SET22 |
| `dcchas0` | `0x08` | `0x03` | SET31/SET32 |
| `dachas0` | `0x08` | `0x02` | SET41/SET42 |
| `crchas0` | `0x00` | `0x09` | CR1/CR2 |
| `gm_chas0` | `0x06` | `0x09` | GM1/GM2 |
| `bbchas0` | `0x00` | `0x04` | BB1/BB2 |
| `jtchas0` | `0x00` | `0x02` | JT1/JT2 |
| `kkchas0` | `0x04` | `0x09` | KK1/KK2 |
| `bvbcha0` | `0x07` | `0x07` | BVB1/BVB2 (collision) |
| `vvchas0` | `0x04` | `0x09` | VV1/VV2 |
| `rrchas0` | `0x03` | `0x06` | RR1/RR2 |

Naked-chassis records (`BrickCount = 1`) use chassis-dependent default values; `0x05`, `0x07`, and `0x09` are observed. These values are not a user-editable control in LR1RacerEditor.

### Snapshot Face Byte (Partially Resolved)

Record offset `+0x7F` is the standard byte 4 (`Rotation` + `Variant`) of placement #9 (zero-based). In snapshots that placement is face-bearing: the face selection is encoded by `Variant` (bits 2-7), while `Rotation` (bits 0-1) supplies its visual mirror.

The six visible face choices are three Variant values times two rotations. Consecutive face slots share a Variant and alternate rotation `1` (90 degrees) and `3` (270 degrees); Variant increments after each pair. The stock baseline is chassis-defined: `ddchas0` starts at Variant 11 for face 0, while `vvchas0` starts at Variant 4. This comes from the chassis stock kart definition, not the head byte.

The complete Variant-to-face-texture catalog remains open per chassis. Preserve the complete raw byte when round-tripping snapshots.

## BrickPlacement Record

Standard stored brick placement records are 8 bytes:

| Byte | Bits | Field | Notes |
|---:|---|---|
| 0 | 0-4 | BrickTypeToken | Token class. Upper three bits are unobserved; `0x13` is the regular molded-brick case. |
| 1 | 0-7 | BrickId | 8-bit ID scoped by `SetTag`. |
| 2 | 0-7 | PositionA | Unsigned front/back axis; valid range is chassis-dependent (`ddchas0`: `0x00..0x08` confirmed). |
| 3 | 0-2 | PositionB | Left/right axis. Upper five bits are unobserved. |
| 4 | 0-1 | Rotation | 0, 90, 180, or 270 degrees. |
| 4 | 2-7 | Variant | Decoration/decal/face data, values 0-63. |
| 5 | 0-3 | Color | Primary palette color. Upper four bits are unobserved. |
| 6 | 0-3 | ColorSecondary | Secondary palette color for two-tone bricks; zero for single-color bricks. Upper four bits are unobserved. |
| 7 | 0-4 | SetTag | Brick set namespace (`0x00..0x16` observed). Upper three bits are unobserved. |

The brick is identified by the pair `(SetTag, BrickId)`.

### Token Byte Values

The observed byte-0 values are `0x0C` (11 placements), `0x10` (19), `0x11` (13), `0x12` (56), `0x13` (833), `0x14` (135), `0x15`, and `0x16` across 1076 placements. All use the same 8-byte placement size. `0x13` is the regular molded-brick case. `0x14` marks compound or decorated pieces (with attached sub-elements or decorations). These are frequently paired, including symmetric wheel covers, but pairing is not required: single CR-set accessory placements are observed. Consumers must treat it as a class indicator, never a length specifier. Exact mappings for the other token classes remain open.

These values parallel the token-byte range used by `LRBinaryReader.Token`; this is a token-system convention, not evidence that the raw LRS record itself is token-stream encoded.

## Historical SetTag Notes (superseded)

The following investigation notes predate the canonical mapping above. They are retained for their controlled-placement evidence but must not be used for decoding or validation.

Default brick sets are always unlocked and freely recolorable:

| SetTag | Brick set |
|---:|---|
| `0x11` | Default set 1 |
| `0x12` | Default set 2 |
| `0x13` | Default set 3 |
| `0x14` | Default set 4 |

The player-facing set numbers map to chassis tags and stock racers in [Default Character Sets](CHASSIS-CMB#Default-Character-Sets).

Boss-themed brick sets are unlocked by defeating each boss. Themed pieces appear to be fixed-color:

| SetTag | Brick set | Character | ChassisTag |
|---:|---|---|---|
| `0x0B` | Boss Set (unconfirmed mapping) | — | — |
| `0x0C` | Boss Set (unconfirmed mapping) | — | — |
| `0x0D` | Boss Set (unconfirmed mapping) | — | — |
| `0x0E` | Boss Set (unconfirmed mapping) | — | — |
| `0x0F` | `cr_brks` | Captain Redbeard | `crchas0` |
| `0x10` | Boss Set (unconfirmed mapping) | — | — |
| `0x15` | Boss Set (unconfirmed mapping) | — | — |
| `0x16` | Boss Set (unconfirmed mapping) | — | — |

`0x0F` is confirmed as Captain Redbeard by the controlled CR-set placements. The remaining boss-set numeric assignments are plausible corpus associations but remain unconfirmed. `CHASSIS.CMB` carries `*_brks` string references, not numeric LRS SetTag bytes.

Do not validate `SetTag` against this table. Future content surveys may extend the known range.

## Color Palette

Byte 5 bits 0-3 in a standard `BrickPlacement` record store the primary brick color. Controlled tests confirm:

| Value | Color |
|---:|---|
| `0x00` | Black |
| `0x01` | White |
| `0x05` | Red |
| `0x06` | Brown |
| `0x07` | Yellow |
| `0x09` | Blue |

Evidence:

- Six flags (`shape=0xFE`, `set=0x11`) in known color order black, white, yellow, red, blue, blue produced color values `0, 1, 7, 5, 9, 9`.
- Five 1x2 plates (`shape=0x8F`, `set=0x14`) in known color order blue, red, yellow, white, black produced color values `9, 5, 7, 1, 0`.
- Four white pieces across all four default sets (`0x11..0x14`) all used color value `1`, confirming the palette is set-independent for the default sets.

Values `2`, `3`, `4`, `8`, and `10+` appear in the QBUILD corpus but are not yet mapped.

### Themed Pieces

For themed bricks in boss sets (`0x0B..0x10`, `0x15`, `0x16`), byte 5 appears to be a fixed intrinsic-color value. Across all QBUILD instances, a given `(boss_set, shape)` pair consistently uses the same color value; for example, `set=0x10`, `shape=0x97` is always color `3` across 8 placements.

Working model: themed pieces ship in one factory color and are not player-recolorable, while byte 5 still stores their intrinsic palette index. This is not yet a hard conclusion.

## Rotation Encoding

Byte 4 bits 0-1 encode rotation for standard placements; bits 2-7 are the Variant field:

| Value | Rotation |
|---:|---|
| `0x00` | 0 degrees |
| `0x01` | 90 degrees |
| `0x02` | 180 degrees |
| `0x03` | 270 degrees |

Keep the raw byte available for inspection and round-trip fidelity. Non-zero Variant values encode brick-specific decoration or face data.

## Stacking Convention

Z is not stored per brick. Stacking is reconstructed at runtime by replaying placements in list order and snapping each new placement to the highest available receiver at its `(PositionA, PositionB)`.

Evidence:

- Two stacked copies of the same brick are byte-identical in the stored placement data.
- Two side-by-side copies differ only in `PositionA`.

## Known ChassisTag Values

| Tag | Character / Role |
|---|---|
| `dachas0` | JOAN OF KART / WAGON DRAGON |
| `dbchas0` | SCOOTER |
| `dcchas0` | ROBORACER |
| `ddchas0` | TURBO CHARGER / KEN EIVEL |
| `crchas0` | CHAMP (circuit boss — CR) |
| `jtchas0` | CHAMP (circuit boss — JT) |
| `bbchas0` | CHAMP (circuit boss — BB) |
| `rrchas0` | CHAMP (circuit boss — RR) |
| `kkchas0` | CHAMP (circuit boss — KK) |
| `bvbcha0` | CHAMP (circuit boss — BVB) |
| `gm_chas0` | CHAMP (circuit boss — GM) |
| `vvchas0` | CHAMP (circuit boss — VV) |
| `achas0` | Alpha Dragonis (UFO / space theme) |
| `apchas0` | Achu (Adventurers / Jungle theme) |
| `bhchas0` | Blackjack Hawkins (Pirates theme) |
| `bkchas0` | Black Knight (Castle theme) |
| `ccchas0` | Commander Cold (Ice Planet theme) |
| `gbchas0` | Governor Broadside (Pirates theme) |
| `nhchas0` | Nova Hunter (M:Tron / space theme) |
| `phchas0` | Pharaoh's Mummy (Adventurers desert theme; `pm_` head asset) |
| `rhchas0` | Rob N. Hood (Castle / Forest theme) |
| `rkchas0` | Royal King (Castle theme) |
| `sbchas0` | Sam Sinister / Slyboots (Adventurers theme) |
| `tcchas0` | Turbo Charger (CPU alternate chassis) |
| `PLAYER` | Player racer slot |

The hidden/non-selectable chassis above are present in `GAMEDATA\COMMON\CHASSIS.CMB`, not in the 12-record player-facing `MENUDATA\PIECEDB\CHASSIS.CMB` catalog. Their prefixes match BODYPART head assets (`al_`, `ap_`, `bj_`, `bk_`, `cc_`, `gb_`, `nh_`, `pm_`, `rh_`, `rk_`, `sb_`, `tc_`); `phchas0` specifically uses `pm_`, not `ph_`. See [CHASSIS-CMB](CHASSIS-CMB) for their brick-set assignments and speed stats.

## Chassis UI Ordering

The four default chassis are presented to the player in this order:

| UI chassis | ChassisTag |
|---:|---|
| 1 | `ddchas0` |
| 2 | `dbchas0` |
| 3 | `dcchas0` |
| 4 | `dachas0` |

In-game UI selections and reports of "the Nth chassis" should be translated through this table, not by alphabetical tag order.

## CHASSIS.CMB Reference

`GAMEDATA\COMMON\CHASSIS.CMB` is the authoritative chassis-to-brick-set registry. It contains 24 runtime chassis records, including QBUILD/boss chassis plus additional hidden or non-QBUILD chassis such as `achas0`, `apchas0`, `bhchas0`, `bkchas0`, `ccchas0`, `gbchas0`, `nhchas0`, `phchas0`, `rhchas0`, `rkchas0`, `sbchas0`, and `tcchas0`.

`MENUDATA\PIECEDB\CHASSIS.CMB` is a smaller 12-record catalog/selection file. It omits the `BrickSet` and speed properties present in COMMON.

Neither file appears to contain the chassis foundation-grid topology needed for layer-0 brick placement validation. See [CHASSIS-CMB](CHASSIS-CMB) for the two-file comparison, full record schema, chassis physics, wheel/axle positions, speed stats, brick-set assignments, and open foundation-grid notes.

## PIECDB Builder Asset Notes

`MENUDATA\PIECEDB` contains the racer-builder visual piece assets. LPIECE descriptor metadata resolves `(BrickTypeToken, BrickId)` to a piece name, but placement topology remains unknown.

Known related files:

- `LPIECEHI.LEB` / `LPIECELO.LEB`: name-keyed visual piece geometry catalogs with 161 descriptor records each.
- `*_CSET.LEB`: per-chassis/set rosters of piece-name/color pairs, e.g. `DC_CSET.LEB` for `dachas0` includes `sflag` color variants and `CR_CSET.LEB` for `crchas0` includes `sprt_flg` / `sadm_flg`.
- `L_COLORS.LEB`: builder color-name list.
- `BLDRGRID.MDB` / `BLDRGRID.TDB`: builder-grid material/texture references only; no observed placement topology.

No surveyed `PIECEDB`, `PARTDB`, or `GAMEDATA\COMMON` file exposes snap footprints, top receiver maps, vertical height, or a chassis layer-0 foundation grid. See [LEB-Format](LEB-Format) for the LEB schema and `docs/discovery/brick-foundation-survey.md` for the survey evidence.

## ConfigBytes Notes

The four bytes at record offset `0x1C` select minifig appearance parts in this order:

| Byte | Slot | Registry |
|---:|---|---|
| 0 | Head | `BODYPART.PCB` block `0x2A` (`PCB.Heads`) |
| 1 | Hat | `BODYPART.PCB` block `0x29` (`PCB.Hats`) |
| 2 | Legs | `BODYPART.PCB` block `0x2C` (`PCB.Legs`) |
| 3 | Body | `BODYPART.PCB` block `0x2B` (`PCB.Chests`) |

Each value is a direct zero-based index into its slot's registry: Head uses 5 bits, Hat 6 bits, Legs 5 bits, and Body 5 bits. The remaining upper bits are reserved/unused; LR1 has no skin-tone, decoration, accessory, or other minifig variant system. See [ConfigBytes-Mapping](ConfigBytes-Mapping) for the complete byte-to-asset table and validation evidence.

LibLR1 stores `ConfigBytes` as raw `byte[4]` so unknown/out-of-range values still round-trip faithfully.

## Reference File Contents

### DEFAULT.LRS — 14 records

| # | Name | ChassisTag |
|---|---|---|
| 0 | JOAN OF KART | dachas0 |
| 1 | TURBO CHARGER | ddchas0 |
| 2 | SCOOTER | dbchas0 |
| 3-10 | ROBORACER (x8) | dcchas0 |
| 11 | KEN EIVEL | ddchas0 |
| 12-13 | WAGON DRAGON (x2) | dachas0 |

Source: TCRF and hex validation. See `lrs-tester-results.md`.

### QBUILD.LRS — 25 records

8 CHAMP records (boss chassis tags: crchas0, jtchas0, bbchas0, rrchas0, kkchas0, bvbcha0, gm_chas0, vvchas0), 16 PLAYER records with standard chassis tags (dachas0/dbchas0/dcchas0/ddchas0 + all boss tags), and 1 PLAYER terminal record with `RecordId=0x80` (empty slot sentinel). See `lrs-tester-results.md` for the full table.

## QBUILD <-> Player Save Equivalence

QBUILD.LRS records and their saved-into-roster copies preserve the decoded brick region verbatim. File offset `0x007F` is a save-block checksum byte, not leaderboard padding and not part of a car record.

## LibLR1 Classes

| Class | Role |
|---|---|
| `LRS` | File-level container — header + car list |
| `LRSCar` | Per-record data (Name, ConfigBytes, RecordId, ChassisTag, BrickCount, HeaderPad, KartMetadata, Bricks, TrailingBytes) |
| `BrickPlacement` | Standard 8-byte brick placement record |

Constructor accepts a file path or a `Stream`. Both `LRS(string)` and `LRS(Stream)` decode the save block wrapper and expose decoded header/record data. `Write(string)` and `Write(Stream)` re-encode checksummed blocks and emit a byte-identical reproduction for unmodified files.

## Open Issues

| Issue | What would close it |
|---|---|
| Additional header bytes near the settings/input region | Isolate one time-trial, QBUILD custom-kart save, or sandbox-race result. |
| Circuit-cleared flag bits 0 and 7 at `0x0006` | Controlled tutorial/final-state experiments; bits remain unset in current saves |
| Leaderboard pair rationale | Correlate the six fixed pairs with executable/internal track IDs |
| Detailed structure of the decoded settings/input tail | Championship progression is excluded: C0-C7 are byte-identical in this region. |
| Snapshot face byte at record offset `+0x7F` | Partially resolved: face indices step by two with a head-dependent base. Capture face slot 0 using a third head (`rr_` / `0x1C` or `jt_` / `0x02`) to fit `base(head)` and test for additional payload. |
| Per-set color palette completion (values 2, 3, 4, 8, 10+) | Additional controlled color tests against known piece colors |
| Late-brick high rotation special case (`0xE4`/`0xE5`) | Dedicated save/re-save trace of the LRTEST anomaly and neighboring bytes |
| KartMetadata byte semantics at record offset `0x30` | Controlled per-kart content edits |
| Placement topology | LPIECE resolves descriptor names, but snap footprints, receiver maps, and height metadata remain open. Next likely sources: executable builder tables, LEB block `0x2C`, or QBUILD extended-form records |
| Chassis foundation-grid source | `CHASSIS.CMB`, `PIECEDB`, `PARTDB`, and `GAMEDATA\COMMON` survey did not locate layer-0 receiver topology. Next likely sources: executable builder code, per-chassis model annotations, or runtime computation from chassis mesh and piece footprints |

---

*[Back to Home](Home)*
