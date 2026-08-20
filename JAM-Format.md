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

The game expands `DirectoryRecord` into a 36-byte runtime folder entry with a `sub_loaded` flag, copied `node_offset`, and lazily populated child file/folder tables. This is runtime cache state only; on disk the folder record remains the 16-byte structure above.

## Name and Path Rules

- A file or directory component is at most 12 ASCII bytes. A full 12-byte name has no required trailing null.
- Runtime lookup is case-sensitive; case-distinct sibling names remain distinct in LibLR1.
- Directory nesting is represented by tables, not separators stored in the name field.
- The matched reader rejects per-directory file or directory counts above 100,000. `JAM` also rejects empty names, path separators, non-ASCII names, table cycles, out-of-range offsets, and malformed record counts.
- Extraction resolves every entry below the requested output directory and will not write a path that escapes it.

## Loose-File Fallback

The game tolerates assets that are absent from the archive. Asset opens go through the relative-path resolver at `lr_open_asset_relative` (`0x00477d20`), which:

1. Probes the active JAM for the requested path.
2. If the JAM call returns any code other than `8`, propagates that result.
3. If the JAM call returns `8` (not-found), falls through to a plain `CreateFileA` against the same relative path under the install directory.

Result code `8` is therefore the "miss, try disk" sentinel — not a hard error.

This single fallback explains three observed behaviours:

- The game runs against a **60-byte empty JAM** (`LJAM` magic + two empty top-level directories `GAMEDATA` and `MENUDATA`) as long as the matching loose files exist on disk. The validator at `lr_jam_validate_magic` (`0x004b0750`) only checks the magic; an empty directory tree is well-formed.
- LEGO Racers Online and other community mods inject patched assets simply by placing loose files next to the archive, with no rebuild step.
- During development, partial extraction is sufficient for testing — only the files being modified need to exist on disk.

The archive name itself (`lego.jam`) is registered through the renderer's `set_app_identity` (vtable `+0x0C`) in `lr_engine_init` at `0x004118e0`. The JAM is opened by `lr_jam_open_archive` (`0x00489740`).

Runtime lookup is not recursive from an arbitrary node. The game linearly scans the current directory table for a file or folder name, then callers navigate one path component at a time. The archive format is recursive, but lookup semantics are current-node based.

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

The writer emits a deterministic valid archive (directory tables first, then payloads). It preserves exact case-sensitive paths, payload bytes, and directory structure, but table and payload placement may be normalized. JAM therefore uses `MODEL_EQUIVALENT`, not archive byte identity, for rebuilt archives.

The ten-corpus reconciliation matrix discovered, parsed, and repacked six archives with complete model equivalence and zero failures. One unchanged empty archive was also byte-identical.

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

The LibLR1 raw/media tester also rewrites and reloads the installed `.JAM` fixtures, verifying directory lists, file lists, and every payload byte. The rewritten archive layout is deterministic but not expected to be byte-identical to the original archive.

Credit to [JrMasterModelBuilder](https://github.com/JrMasterModelBuilder) for creating the community [JAM Extractor](https://github.com/JrMasterModelBuilder/JAM-Extractor), which established practical LEGO Racers JAM extraction. Its GPL-3 source was used only as a compatibility reference; LibLR1 contains a separate implementation.

---

*[Back to Home](Home)*
