# L_COLORS.LEB

`L_COLORS.LEB` is a `LegoColorTable` color-name document. Token `0x2D` contains a dynamically counted ordered string array. The stock files contain:

`black`, `white`, `biege`, `ltgray`, `dkgray`, `red`, `brown`, `yellow`, `green`, `blue`.

The spelling `biege` is stored in the shipped file. Ten is a stock-corpus observation, not a loader-enforced count.

The loader initially assigns each name its disk-order material index, sorts the records by name for lookup, and retains the original material index in each record. It then matches the names against the loaded material library. A new palette string without a matching material does not produce a usable rendered color.

LibLR1 exposes the ordered array through `LEB.ColorTable.Colors`. `LColors` and `LCOLORS` remain convenience adapters and now permit additions/removals while preserving unchanged source bytes.

---

*[Back to LEB](LEB-Format)*
