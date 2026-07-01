# SBK - Sound Bank

Plain ASCII sound bank listing used to resolve PCM sound names. This format does **not** use the token-based binary encoding.

## Format Structure

| Line | Type | Description |
|---|---|---|
| 1 | string | Directory prefix. Usually blank; `MENUDATA\GENC0R0.SBK` uses `Sounds\`. |
| 2 | int | Number of PCM entries |
| 3..N | string | PCM filenames, one per line |

Entries use CRLF line endings in the shipped files.

## Read/Write Support

Read/write. Verified by the LibLR1 tester across all 63 installed `.SBK` files.

---

*[Back to Home](Home)*
