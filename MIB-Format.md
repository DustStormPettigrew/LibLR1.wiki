# MIB — Menu Interface Layout

MIB files are UI scaffold only. The inspected menu fixtures contain generic widget names, not chassis, piece, or character identifiers. The engine populates picker and builder contents at runtime from `CRSTMGR.LEB`, the active CSET, and `BODYPART.PCB`.

## File grammar

The header is `0x27 0x04 <int32 totalItemCount>`. `0x27` is the shared MIB/CCB list-of-UI-records token.

Each widget-kind section is:

```
<widgetKind> 0x07 0x04 <int32 itemCount> 0x08 0x05 <items> 0x06
```

Each item is:

```
<widgetKind> 0x02 <name NUL> 0x05 <attributes> 0x06
```

| Section token | Widget kind |
|---|---|
| `0x38` | backdrop / textbox image rectangle |
| `0x39` | banner / context text label |
| `0x3A` | bluebox nine-slice panel |
| `0x3B` | navigation arrow |
| `0x3E` | container |
| `0x42` | 3D platform / rotating-minifig showcase |
| `0x43` | text-button-style item |
| `0x45` | page entry with image |
| `0x46` | text-button-style item variant |

`0x36` opens a layout box (`0x05 ... 0x06`). Its attributes are `0x2F` rectangle (four `INT32`: x, y, width, height), `0x31` parent/style reference, and `0x32` state/id. Other observed item attributes are `0x2D` image reference, `0x33` color/flag, `0x28` eight nine-slice sprite strings, `0x29` font reference string, `0x2A` eight nine-slice metrics, and `0x2E` nine single-precision floats for a 3D transform. The semantic meaning of `0x32` and `0x33` is not fully resolved.

LibLR1 reads and writes both `0x43` and `0x46` text-button-style sections. The installed `.MIB` corpus contains both section tokens; the two shapes share the same known property set in LibLR1.

## Container references and runtime slots

A container (`0x3E`) includes child-widget references as `<widgetKind> 0x02 <name NUL>`. For example, `PICKLANG`'s `langcont` references `backdrp`, `bluebox`, `left`, and `right`, which are defined elsewhere in the file.

Not every reference must have a local definition. `PICKRCR`'s `racer` and `CARBUILD`'s `piece` are runtime-populated slots. LibLR1 exposes these through `MIB.UnresolvedReferences`; they are expected data references, not parser errors.

`CARBUILD` uses `setleft`/`setright` to cycle chassis sets and `pileft`/`piright` to cycle pieces in the active set. `EDITCAR`'s `selector` is the chassis-set selector. `EDITDRVR`'s `hatsel`, `facesel`, `torsosel`, and `legsel` are populated from `BODYPART.PCB`. `PICKRCR`'s `racer` is used by `rcont` and `showcase` as the chassis-preview slot.

## Worked fixture: SPLASH.MIB

`SPLASH.MIB` begins `27 04 03 00 00 00`: header `0x27`, `INT32` marker `0x04`, and three items. At offset `0x06`, `45 07 04 03 00 00 00 08 05` opens the `0x45` page-entry section with three entries. The first starts `45 02 73 70 6C 61 73 68 00 05`, or page entry named `splash`, then its layout box. `36 05 2F 14` introduces the rectangle `00 00 00 00 FF 01 00 00 EF 00 00 00` (0, 0, 511, 239), followed by `06` closing the box. `2D 02 74 65 73 74 30 37 00` is image reference `test07`; `06` closes the item. The following two `0x45` entries are `legal` with image `splash1`, and `credits` with image `credits`, then the final `06` closes the section.

## Read/Write Support

Installed-corpus no-change round-trip is byte-identical for all 31 shipped `.MIB` files. LibLR1 preserves original bytes for unchanged path-loaded files and falls back to the semantic writer when item fields are modified. Installed validation currently reports `unresolvedSlots=5`; these are expected runtime-populated references.

## Open: hidden chassis geometry resolution

CHAMPS enumerates twelve hidden chassis (`bkchas0`, `rkchas0`, `rhchas0`, `ccchas0`, `achas0`, `phchas0`, `gbchas0`, `bhchas0`, `sbchas0`, `tcchas0`, `nhchas0`, `apchas0`) absent from `CRSTMGR.LEB`. No corresponding `*JMW.*` ADB/GDB/MDB/SDB/TDB sibling sets exist in `PIECEDB`, and the LPIECE chassis tables contain only the twelve visible chassis.

Open: how do these chassis resolve geometry? Investigate the `cm` codes in `CHAMPS.CCB` and related CMB/CCB data for donor references, compare their AI race-time rendering against visible chassis, and trace the engine's chassis-tag-to-mesh resolver in Ghidra. Until resolved, registering Black Knight may make it selectable but yield placeholder, empty, or fallback visuals.

---

*[Back to Home](Home)*
