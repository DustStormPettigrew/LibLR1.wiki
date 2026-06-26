# JAM — Archive Container Format

`.JAM` is the LEGO Racers archive container. It is independent of the token-based binary encoding: individual archive payloads may themselves be token-encoded formats, but the JAM directory structure is plain little-endian binary.

LibLR1 reads, extracts, rebuilds, and replaces payloads through `JAM`.

## Header and Root Directory

| Offset | Size | Type | Value / meaning |
|---:|---:|---|---|
| `0x00` | 4 | ASCII | Magic: `LJAM` (`4C 4A 41 4D`) |
| `0x04` | variable | Directory table | Root directory table |

There is no version field, archive-wide file count, checksum, or archive-level compression field.

## Directory Table

Every directory table, including the root at `0x04`, has this layout:

```text
uint32  fileCount
FileRecord[fileCount]
uint32  directoryCount
DirectoryRecord[directoryCount]
```

All integers are unsigned 32-bit little-endian values.

### FileRecord (20 bytes)

| Relative offset | Size | Type | Meaning |
|---:|---:|---|---|
| `0x00` | 12 | ASCII | File name, null-padded when shorter than 12 bytes |
| `0x0C` | 4 | `uint32` | Absolute payload offset in the archive |
| `0x10` | 4 | `uint32` | Payload length in bytes |

### DirectoryRecord (16 bytes)

| Relative offset | Size | Type | Meaning |
|---:|---:|---|---|
| `0x00` | 12 | ASCII | Directory name, null-padded when shorter than 12 bytes |
| `0x0C` | 4 | `uint32` | Absolute offset of that directory's table |

Follow each `DirectoryRecord` offset recursively to enumerate the tree. File payloads are raw byte ranges; the archive container adds no per-entry compression or transformation.

## Name and Path Rules

- A file or directory component is at most 12 ASCII bytes. A full 12-byte name has no required trailing null.
- Directory nesting is represented by tables, not separators stored in the name field.
- `JAM` rejects empty names, path separators, non-ASCII names, table cycles, out-of-range offsets, and malformed record counts.
- Extraction resolves every entry below the requested output directory and will not write a path that escapes it.

## LibLR1 API

```csharp
using LibLR1;

JAM archive = new JAM("LEGO_ORIGINAL.JAM");
foreach (JAMFile file in archive.Files)
    Console.WriteLine($"{file.Size} {file.Path}");

archive.Extract("extracted", p_overwrite: false);

archive.ReplaceFile("GAMEDATA/COMMON/GENERAL.SBK", File.ReadAllBytes("GENERAL.SBK"));
archive.Write("LEGO_MODDED.JAM");

JAM rebuilt = JAM.FromDirectory("extracted");
rebuilt.Write("LEGO_REBUILT.JAM");
```

`JAMFile.Data` returns a copy of the payload. `JAM.ReplaceFile()` is the supported mutation API for injection.

The writer emits a deterministic valid archive (directory tables first, then payloads). It preserves file payloads, paths, and directory structure, but it is not intended to reproduce an original archive byte-for-byte because table and payload placement may be normalized.

## LR1Tools CLI

`LR1Tools.JamTool` is a thin command-line layer over `LibLR1.JAM`:

```text
LR1Tools.JamTool list <archive.jam>
LR1Tools.JamTool extract <archive.jam> <output-directory> [--force]
LR1Tools.JamTool build <source-directory> <output.jam> [--force]
LR1Tools.JamTool replace <archive.jam> <entry-path> <source-file> <output.jam> [--force]
```

`build` and `replace` do not overwrite an existing output file unless `--force` is supplied. Use a new output archive while testing rather than replacing an installed game archive in place.

## Validation

`D:\Games\LEGO Racers\LEGO_ORIGINAL.JAM` (19,642,024 bytes) was used as the fixture:

- Parsed 65 directories and 5,471 files.
- Extract → build → extract preserved every payload byte: 5,471 SHA-256 comparisons matched.
- A replacement payload written with `replace` was recovered unchanged from the output archive.

Credit to [JrMasterModelBuilder](https://github.com/JrMasterModelBuilder) for creating the community [JAM Extractor](https://github.com/JrMasterModelBuilder/JAM-Extractor), which established practical LEGO Racers JAM extraction. Its GPL-3 source was used only as a compatibility reference; LibLR1 contains a separate implementation.

---

*[Back to Home](Home)*
