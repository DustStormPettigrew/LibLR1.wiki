# BMP — Bitmap

LEGO Racers loads both its packed bitmap form and ordinary uncompressed Windows BMP files. This format does **not** use the shared token encoding.

## Header

| Offset | Size | Type | Description |
|---|---|---|---|
| 0 | 1 | byte | Encoding type |
| 1 | 1 | byte | Palette size (entries = value + 1) |
| 2 | 2 | int16 | Width |
| 4 | 2 | int16 | Height |
| 6 | varies | BGR × palette | Color palette (if palettized) |

## Packed Encoding Types

| Value | Hex | Mode | Description |
|---|---|---|---|
| 4 | `0x04` | Palette 4-bit | 16-color palette, 2 pixels per byte |
| 8 | `0x08` | Palette 8-bit | 256-color palette, 1 pixel per byte |
| 24 | `0x18` | Direct BGR | 3 bytes per pixel, no palette |
| 32 | `0x20` | Direct BGRA-like input | 4 bytes per pixel; alpha is not modeled by the game surface path |
| 152 | `0x98` | Direct BGR | 3 bytes per pixel, no palette; LibLR1's normalized edited-output form |

## Palette Colors

Stored as **BGR** (blue first, then green, then red) — 3 bytes per entry.

## Pixel Data Compression (RLE)

After the palette, pixel data is stored in compressed blocks:

1. Read `blockLengthDecompressed` (int16) and `blockLengthCompressed` (int16)
2. If equal → raw copy
3. If different → RLE decompression using a bitmap-driven sub-block scheme:
   - Read a `blockMap` byte — each bit controls one operation
   - Bit = 0 → copy next byte literally
   - Bit = 1 → RLE: read lookback distance + repeat count, copy from earlier in buffer

The RLE algorithm was reverse-engineered by **Sluicer**.

For 4-bit images, each scanline is padded to a whole byte. The decoded payload length is `((width + 1) / 2) * height`, not `(width * height + 1) / 2` across the full image as one continuous nibble stream.

## Standard Windows BMP Input

The matched loader also accepts uncompressed `BM` files with 12-, 40-, or 64-byte DIB headers and 4-, 8-, 16-, 24-, or 32-bit pixels. Standard rows are bottom-up unless the signed height indicates top-down storage. Palettes, row padding, and supported 16/32-bit masks are converted into the same RGB model as packed images.

Packed indexed files may deliberately omit their embedded palette because the runtime supplies one externally. Such a file cannot be decoded as a standalone RGB document; none occur in the identified corpora.

## Read/Write Support

Read and write.

Unchanged path-loaded LR custom BMP files preserve their original bytes on save, including palette/RLE shape.

Constructed or edited BMP output emits:

- direct RGB (`0x98`)
- BGR pixel order
- raw blocks where `blockLengthCompressed == blockLengthDecompressed`
- blocks no larger than the matched loader's 1500-byte decompression buffer

Palettized, standard-BMP, and LR1 RLE output for newly constructed or edited files are not implemented. This normalization is deliberate: unchanged files require `BYTE_IDENTICAL`, while edited files preserve the complete pixel model rather than their original encoding choice.

The ten-corpus reconciliation matrix discovered, parsed, wrote, and byte-identically reproduced 8,999 BMP files with zero failures.

---

*[Back to Home](Home)*
