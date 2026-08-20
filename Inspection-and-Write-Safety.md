# Inspection and write safety

LibLR1 separates semantic parsing from raw inspection. A normal format constructor remains strict: an unrecognized block, property, type, malformed value, or unsupported structure fails the parse instead of guessing its payload shape.

`LibLR1.Inspection.FormatInspection` is the editor-facing boundary. `Read` retains the exact source bytes for every format. `ReadTokenized` also retains the fully decompressed token stream, so an editor can display the byte that stopped semantic parsing at the reported decompressed offset.

`ReadRegistered` covers all 43 schema-registered formats and chooses tokenized or raw inspection from LibLR1's canonical registry. `WriteRegistered` performs the same write gate before invoking a format's `Save` or `Write` method.

An inspection result exposes:

- `Document` only after a complete parse;
- `SourceData` for exact raw fallback;
- `DecompressedData` for token-tree inspection when `ReadTokenized` is used;
- `Issue`, including the first recognized block/property/type failure and decompressed offset when available;
- `CanWrite`, which is true only after a complete parse with no retained unrecognized data;
- `Write`, which refuses to invoke the supplied writer when parsing failed.

This is read-tolerant and write-strict. “Preserve” means retaining the input as an inspection artifact, not silently copying unknown tokens into a newly serialized file. Unknown property payloads are format-dependent and often have no self-described length, so a semantic parser cannot safely skip them generically.

Some parsers can safely delimit and retain an unrecognized region. Those documents implement `IFormatWriteSafety`: parsing may succeed for inspection, but `CanWrite` remains false. LEB piece libraries use this path for `OpaqueBlocks`; removing all such blocks enables writing again.

The generated editor schemas record `unknownReadPolicy: preserveRawDocument` and `unknownWritePolicy: rejectWrite`. The older `unknownPassthrough` flag means the raw editor surface must remain available; it does not authorize output passthrough.

For removal workflows, edit the Binary Editor's in-memory raw token tree, serialize the candidate only to a safe temporary file, and run LibLR1 inspection again. Enable Save/Export only after the candidate parses completely and `CanWrite` becomes true. The final output should come from the validated semantic document, not directly from an unknown-bearing raw buffer.

Original-engine handling remains format-specific. Matched loaders may reject an unknown token immediately or ignore particular lexical tokens. LibLR1 does not generalize one loader's behavior to another format without matched evidence.
