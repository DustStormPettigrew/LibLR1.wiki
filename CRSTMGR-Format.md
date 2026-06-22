# CRSTMGR.LEB

`CRSTMGR.LEB` has file token `0x2F` and an ordered string array of CSET filenames. The index maps directly to LRS SetTag as `0x0B + index`.

`CrstMgr` preserves entry order and supports add/remove operations.

## Runtime role

`CRSTMGR.LEB` drives chassis-set enumeration at runtime in the player picker, racer editor, and car builder. MIB files provide named selector slots and navigation controls only; the engine populates them from this ordered registry and the selected CSET. A correctly registered chassis/CSET therefore needs no `PICKRCR.MIB`, `EDITCAR.MIB`, or `CARBUILD.MIB` modification.
