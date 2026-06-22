# CSET, CRSTMGR, and L_COLORS

`MENUDATA\PIECEDB\L_COLORS.LEB` is the global ordered ten-color string palette: `black`, `white`, `biege`, `ltgray`, `dkgray`, `red`, `brown`, `yellow`, `green`, `blue`. Preserve the source spelling `biege`.

`CRSTMGR.LEB` is an ordered list of CSET filenames. Its ordinal registry starts at `0x0B` (`dp`, `da`, `ds`, `dc`, `cr`, `kk`, `bb`, `jt`, `bvb`, `gm`, `rr`, `vv`), but those ordinal values are not the LRS `BrickPlacement.SetTag` namespace. Use the explicit LRS mapping in [LRS-Format](LRS-Format#Canonical-SetTag-and-Color-Validation).

Each `*_CSET.LEB` has a chassis tag and an inner even-length string list. Read it as `(piece_name, color_name)` pairs. Repeated piece names add additional valid colors, producing `Dictionary<string, HashSet<string>>`.

## Runtime role

The active CSET drives runtime enumeration of car-builder pieces. `CARBUILD.MIB` supplies the `pileft`/`piright` controls and runtime `piece` slot; the engine obtains the roster from the CSET selected through `CRSTMGR.LEB`.

Validation is: resolve the LRS SetTag through the explicit set registry, resolve `(BrickTypeToken, BrickId)` through the LPIECE descriptor table, resolve the L_COLORS index to a color name, then test membership in the selected CSET's valid-color set. Unknown descriptor pairs must remain visible as raw values with a warning.

## Resolved: BrickId to piece-name mapping

`BrickId` is not a direct LPIECE name-list index: the key is `(BrickTypeToken, BrickId)`, stored in the descriptor metadata. `LPiece.FindByBrickId()` resolves that key to a descriptor name, and `BrickColorValidator` accepts the resolved name for CSET color validation. Snap footprints, receiver topology, and chassis foundation geometry remain undecoded.
