# FDB — Font Database

FDB files contain the named font definitions used by menu and HUD rendering. The matched GOLDP loader is `GolFontLibrary::LoadFontDefinitions`.

## Token map

| Token | Source name | LibLR1 field | Payload/runtime behavior |
|---:|---|---|---|
| `0x27` | `font` | `Fonts` | Counted named font definitions |
| `0x28` | `bmp` | `BmpSource` | Payload-less flag; selects BMP and clears TGA |
| `0x29` | `tga` | `TgaSource` | Payload-less flag; selects TGA and clears BMP |
| `0x2A` | `colorKey` | `ColorKeyR/G/B` | RGB integers narrowed to bytes; also enables color-key flags |
| `0x2B` | `characters` | `CharacterList` | Bracketed string-or-integer character codes |
| `0x2C` | `charSpacing` | `CharSpacing` | Signed glyph spacing |
| `0x2D` | `textColor` | `TextColorR/G/B` | RGB integers narrowed to bytes |

Before parsing properties, the runtime defaults the color key to black with alpha 255, the text color to white with alpha 255, and all flags to zero. Property order is flexible. If both source tokens occur, the later BMP/TGA token wins.

The old `HasFlags`, generic `Color*`, and `Spacing` APIs remain obsolete compatibility aliases.

## Character list

Every logical character entry is either:

- a string of at most one byte, converted to that byte's unsigned character code; or
- an integer from `0` through `65535`, narrowed to `uint16`.

Compact binary encoding can split the logical list into nested inline-array segments after LibLR1's decompression pass. These brackets are an encoding artifact, not a nested semantic character model; LibLR1 flattens them into one ordered `FDBCharacter[]` while retaining whether each value was a string or integer.

The matched loader uses a fixed local array of 100 character codes and does not check the count before writing. LibLR1 therefore rejects lists longer than 100 instead of generating a file that can overrun the original runtime buffer.

## Corpus and unsupported branches

The installed tree contains 44 FDB paths (22 unique shipped files plus the mirrored copy), 132 fonts, and 6,498 character entries. All use BMP sources. No installed/reference FDB currently demonstrates token `0x29` or `0x2D`; TGA and explicit text-color support is based on the matched loader and focused synthetic fixtures.

Unchanged path-loaded files save byte-identically. Semantic edits preserve loaded property order and the string/integer character representation. No original FDB writer path or verified 2001 loader delta is currently demonstrated.

---

*[Back to Home](Home)*
