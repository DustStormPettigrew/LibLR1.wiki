# Menu System

The menu system is data-driven. Menu IDs are defined in `MENUDATA\MENUNAME.SRF` (loaded by `lr_menu_load_menuname_srf` at `0x00412fa0`) and dispatched through an ID-keyed factory — not by hardcoded filename branches.

## Core Functions

| Address | Name | Role |
|---|---|---|
| `0x00410ea0` | `lr_menu_controller_lifecycle` | Menu controller create / tick / destroy. |
| `0x00412950` | `lr_menu_controller_init` | Initializes the menu controller and opens the initial/current menu. |
| `0x00412fa0` | `lr_menu_load_menuname_srf` | Loads `MENUNAME.SRF` into the string-table object at controller `+0x484c`. |
| `0x00412fa0` | `lr_menu_load_menuname_srf` | Loads `MENUNAME.SRF` into the controller string-table object. |
| `0x00413250` | `lr_open_menu_by_id` | Generic `open_menu(menu_id)` entry. |
| `0x00451590` | `lr_menu_screen_factory` | `switch (menu_id)` → concrete screen-class constructor. |
| `0x00451b30` | `lr_menu_stack_push` | Push current screen. |
| `0x00451b60` | `lr_menu_stack_pop` | Pop screen. |
| `0x00451b80` | `lr_menu_stack_peek` | Read top-of-stack without popping. |
| `0x00451ce0` | `lr_menu_screen_reset` | Base screen reset; initializes selected next id to `0xffff`. |
| `0x00483190` | `lr_string_table_get_entry` | Reads a string-table entry by id. |

## Confirmed Menu IDs

IDs are listed in decimal (the source `MENUNAME.SRF` is index-keyed).

| ID | Name | Notes |
|---:|---|---|
| 0 | `testmenu` | Referenced as a return/quit-ish target in main-menu handling; no direct factory case. |
| 1 | `splash` | Factory; shared intro class. |
| 2 | `mainmenu` | Main menu. |
| 3 | `garage` | Build/garage hub. |
| 4 | `pickset` | In name table; no direct factory case. |
| 5 | `circrace` | Circuit race setup. |
| 6 | `singrace` | Shared class with id 29. |
| 7 | `tuneup` | In name table; no direct factory case. |
| 8 | `options` | Main Options. |
| 9 | `control` | Resource template used by ids 10/11; the control screen loader rewrites the resource id to 9. |
| 10 | `control1` | Factory; selected from Options; loads `CONTROL.*` through the id 9 override. |
| 11 | `control2` | Factory; selected from Options; loads `CONTROL.*` through the id 9 override. |
| 12 | `pickmem` | Memory/save selection dialog. |
| 13 | `pause` | In name table; no direct factory case. |
| 14 | `carbuild` | Factory. |
| 15 | `editdrvr` | Factory. |
| 16 | `drvrlice` | Driver license. |
| 17 | `editcar` | Factory. |
| 18 | `selchas` | In name table; no direct factory case. |
| 19–21 | `pickrcr` (3 variants) | Shared class. |
| 22–25 | `c_award1`–`c_award4` | Shared award class. |
| 26 | `wincar` | Shared win class. |
| 27 | `winrrcar` | Win screen shown after beating Rocket Racer. Commit method `0x00448350` pushes id 39 (`credits`) for the preserved-id 27 branch. This is the primary inbound push site for credits. |
| 28 | `winvvcar` | Shared win class. |
| 29 | `ttrial` | Shared class with id 6. |
| 30 | `multipic` | Factory. |
| 31–36 | `circuit1`–`circuit6` | Shared circuit-intro class. |
| 37 | `circuit7` | Final championship award. Shares constructor `0x004475c0` with the c_award/wincar group; id 37 maps to internal selector `0x0c` in the loader at `0x004476c0`, and the setup method `0x004478e0` has an explicit `id == 37` branch for menu-name resolution. Does not push credits. |
| 38 | `mainintr` | Main intro. |
| 39 | `credits` | Shared intro class. |
| 40 | `legal` | Shared intro class. |
| 41 | `legointr` | Shared intro class. |
| 42 | `n64start` | In name table; no direct factory case. |
| 43 | `n64intr` | Reachable as a *source* (intro commit routes 43→41); no inbound push observed on PC. |
| 44 | `picklang` | Language picker. |
| 45–50, 52 | load/save/error dialogs | Shared dialog class; loads shared `SAVEGAME.MIB` through resource id 51. |
| 51 | `savegame` | Resource template for the load/save dialog class; no direct factory case. |
| 152 | `newracer` | Factory; late name-table entry but a real menu id. Direct SRF read confirms `MENUNAME.SRF[152] == newracer`. |

## Screen-Class Factory (`lr_menu_screen_factory` at 0x00451590)

| Menu IDs | Screens | Alloc | Constructor |
|---|---|---:|---|
| 1, 39, 40, 41 | splash / credits / legal / legointr | 0x658 | `0x0045b690` |
| 2 | mainmenu | 0x2450 | `0x00452e70` |
| 3 | garage | 0x6408 | `0x00450290` |
| 5 | circrace | 0x2228 | `0x0044b840` |
| 6, 29 | singrace / ttrial | 0x2e60 | `0x0045aa60` |
| 8 | options | 0x7340 | `0x0045e960` |
| 10, 11 | control1 / control2 | 0x3650 | `0x0044c010` |
| 12 | pickmem | 0x2548 | `0x00456c70` |
| 14 | carbuild | 0x3c34 | `0x0045cab0` |
| 15 | editdrvr | 0x4d5c | `0x0044ecd0` |
| 16 | drvrlice | 0x2694 | `0x0044cb10` |
| 17 | editcar | 0x3738 | `0x0044dab0` |
| 19, 20, 21 | pickrcr variants | 0x4c84 | `0x004571c0` |
| 22–28, 37 | award/win/circuit7 group | 0x7b0 | `0x004475c0` |
| 30 | multipic | 0x2cbc | `0x00453910` |
| 31–36 | circuit1–circuit6 | 0x658 | `0x0044b570` |
| 38 | mainintr | 0x658 | `0x00452c50` |
| 44 | picklang | 0x1664 | `0x00456920` |
| 45–50, 52 | load/save/error dialogs | 0x17ac | `0x004595b0` |
| 152 | newracer | 0x770 | `0x004542d0` |

## Screen Object Convention

Every screen object in this system uses the same commit pattern:
- `this+0x360` — selected next menu id (set by click handler)
- `this+0x364` — dirty/commit flag (set to 1 by click handler)
- Commit method reads `+0x360` and pushes it via `lr_menu_stack_push`, or pushes directly with screen-specific logic.

`lr_menu_screen_reset` (`0x00451ce0`) is the base reset and initializes `+0x360` to `0xffff` (no selection).

## Main-Menu Widget → Menu ID Map

From `lr_main_menu_bind_widgets` (`0x00453220`) and `lr_main_menu_handle_click` (`0x00453450`):

| Widget offset | Selected ID | Target |
|---:|---:|---|
| `+0x498` | 6 | singrace |
| `+0x788` | 5 | circrace |
| `+0xa78` | 6 | singrace (sets controller `+0x4700` bit 1; alternate single/multi mode) |
| `+0xd68` | 29 | ttrial |
| `+0x1058` | 3 | garage |
| `+0x1348` | 8 | options |
| `+0x1638` | (dialog) | Opens quit confirmation at `+0x1928` / `+0x1c18` |
| `+0x1928` | 0 | testmenu (quit/return candidate; needs runtime confirm) |

## Options Widget → Menu ID Map

From `lr_options_screen_dispatch` (`0x00455790`):

| Widget offset | Selected ID | Target |
|---:|---:|---|
| `+0x448` | (local) | Page/tab switch, not a menu push |
| `+0x738` | (dialog) | Confirmation dialog at `+0x15e8` |
| `+0xa28` | 10 | control1 |
| `+0xd18` | 11 | control2 |
| `+0x1008` | 39 | credits |
| `+0x12f8` | 44 | picklang |
| `+0x15e8` | (local) | Dialog close/accept |
| `+0x18d8` | 2 | mainmenu (when page state = 0) |

## Award / Win / Circuit7 Branch

Class constructor: `0x004475c0` (`c_award1`-`c_award4`, `wincar`, `winrrcar`, `winvvcar`, `circuit7`)

The constructor is shared, but the class keeps the original menu id at `this+0x28c` and branches on it in setup and commit methods:

| Vtable slot | Address | Role |
|---:|---|---|
| `+0x8c` | `0x004476c0` | Loader/init. Switches on `this+0x28c`; id 37 (`0x25`) maps to internal selector `0x0c`. |
| `+0x4c` | `0x004478e0` | Scene/resource setup. Resolves `MENUDATA\<menu-name>` from `this+0x28c`; has an explicit `id == 37` branch. |
| `+0x84` | `0x00448350` | Commit/navigation helper. Pops the current screen and pushes the next menu id. |

`0x00448350` contains a push of id 39 (`credits`), but that path is gated on preserved id 27 (`winrrcar`), not id 37 (`circuit7`):

| Condition in `0x00448350` | Pushes |
|---|---:|
| `this+0x7a0 == -1` and `this+0x28c == 27` | 39 (`credits`) |
| `this+0x7a0 == -1` and `this+0x28c != 27` | 2 (`mainmenu`) |
| `this+0x7a0 == 6` | 27 (`winrrcar`) |
| other non-`-1` result | 26 (`wincar`) |

So `circuit7` is confirmed as a distinct branch inside the shared class, but the observed `credits` push in this class is not directly a `37 -> 39` transition.

## Resolved Non-Factory IDs

- `9/control` is a live resource-template id for `control1`/`control2`; the loader rewrites ids 10/11 to resource id 9 before loading `CONTROL.*`.
- `51/savegame` is a live resource-template id for load/save dialogs; ids 45-50 and 52 rewrite to resource id 51 before loading `SAVEGAME.MIB`.
- `43/n64intr` is a preserved intro source branch (`43 -> 41`) with no observed inbound PC push/open.
- `53-55/rumble*` have dormant class evidence but no factory case or shipped `RUMBLE.*` asset in the traced PC install.
- `4, 7, 13, 18, 42, 56-60` are retained table names with no direct factory case, stack push, selector assignment, loader override, or shipped menu asset observed.
- **PC platform retention:** the name table keeps `pickmem`, `loadcard`, `savecard`, and `memcard1`–`memcard4` even though PC saves use install-directory save folders. The dialog/resource names are retained, and some memory-card-flavored dialog ids are live, but the storage backend is PC-specific.

## Open Questions

- **id 37 / circuit7 outbound transitions:** the shared-class architecture is confirmed (id-to-selector mapping at `0x004476c0`, explicit branch at `0x004478e0`), but the post-cutscene transition from id 37 has not been traced. The credits push at `0x00448350` is gated on id 27 (`winrrcar`), not 37. Runtime-capture the circuit7 completion path to confirm which `0x00448350` result branch is reached after the Rocket Racer unlock cutscene.
