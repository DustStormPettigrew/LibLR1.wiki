# Command-Line Options

Parsed by `lr_parse_engine_options` at `0x00411c10`. Unknown flags or missing required values fall through to `lr_show_usage` (`0x00411bf0`) and abort engine init.

## Documented Options

| Flag | Engine field | Bit / type | Effect |
|---|---|---|---|
| `-novideo` | `engine+0xA18` | `uint32` cleared (default `1`) | Skips the startup AVI block in `lr_engine_run`. Does **not** affect renderer or game-loop init. |
| `-window` | `engine+0xAB8` | bit `0x0008` cleared (default set) | Default flags `0x18` become `0x10`; removes fullscreen transform. |
| `-primary` | `engine+0xAB8` | bit `0x0080` set | DirectDraw primary-surface path. |
| `-select3d` | `engine+0xAB8` | bit `0x0200` set | Opens the "Select Direct3D Device" dialog in GolDP. |
| `-alphatrans` | `engine+0xAB8` | bit `0x8000` set | GolDP D3D backend uses render mode `0x100021` instead of `0x21`. |
| `-horzres N` | `DAT_004e71a0` | `int32` | Display width. If `0`/missing, GolDP defaults to 640. |
| `-vertres N` | `DAT_004e71a4` | `int32` | Display height. If `0`/missing, GolDP defaults to 480. |

## Hidden / Undocumented

| Flag | Engine field | Type | Effect |
|---|---|---|---|
| `-fov N` | `engine+0xAC8` | `float` | Flag string at `DAT_004e73e0`. Parser stores the float; downstream consumer not yet located. **The existing struct comment labelling `engine+0xAC8` as `rzres` is retracted — string evidence is `-fov`.** |

## AVI Files Played by `-novideo`-gated Block

Hard-coded relative filenames in `lr_engine_run` (`0x00411970`), resolved by ActiveMovie/DirectShow `IGraphBuilder::RenderFile` from the process working directory. No JAM lookup, no path construction.

- `lmicmp.avi` — LMI logo
- `hvscmp.avi` — High Voltage Software logo
- `introcmp.avi` — game intro

## Host → GolDP Flag Transforms

After parsing, the host wrapper translates engine-side bits into GolDP-side bits before passing them to `init_display` (vtable `+0x24`):

| Engine bit | GolDP bit |
|---|---|
| `0x0008` (`-window` cleared) | `0x000600` |
| `0x0080` (`-primary`) | `0x002000` |
| `0x0200` (`-select3d`) | `0x008000` |
| `0x8000` (`-alphatrans`) | `0x200000` |

GolDP stores width / height / bpp defaults in `FUN_100311b0` (GolDP.dll).