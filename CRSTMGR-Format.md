# CRSTMGR.LEB

`CRSTMGR.LEB` is the `CarPartSet` manifest. Token `0x2F`, named `parts` in the source, contains a dynamically counted ordered array of CSET filenames.

`CarPartSet::Load` allocates one entry per filename, assigns each loaded entry its manifest index, and loads the referenced file. Runtime lookup does not derive a piece type from that ordinal: `CarPartSet::FindEntry` scans the loaded entries and compares each entry's own `pieceType` from token `0x2E`.

The old claim that the index maps directly to an LRS SetTag as `0x0B + index` is not supported by the matched loader. `CrstMgr.Parts` and `LEB.CarPartSetManifest.Parts` are the source-canonical APIs. Ordinal-to-SetTag helpers remain obsolete compatibility surfaces only.

The matched runtime copies each manifest filename into a 16-byte buffer and forces byte 15 to NUL, giving a maximum retained filename length of 15 characters.

---

*[Back to LEB](LEB-Format)*
