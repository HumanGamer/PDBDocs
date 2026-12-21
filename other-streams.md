# Other streams

[Home](index.md) · Previous: [Global and public symbols](globals.md) · Next: [Writing and editing](writing.md)

Most are located through the DBI [optional debug header](dbi-stream.md#optional-debug-header). A rewriting tool that does not understand a stream should copy it unchanged.

## Section headers

A copy of the executable's section table: an array of 40-byte PE `IMAGE_SECTION_HEADER` structures. Section numbers elsewhere in the PDB are 1-based indices into it.

| Offset | Type | Field |
|---|---|---|
| 0 | `char[8]` | name (not necessarily zero-terminated) |
| 8 | `uint32_t` | virtual size |
| 12 | `uint32_t` | virtual address (RVA) |
| 16 | `uint32_t` | size of raw data |
| 20 | `uint32_t` | pointer to raw data |
| 24 | `uint32_t` | pointer to relocations |
| 28 | `uint32_t` | pointer to line numbers |
| 32 | `uint16_t` | relocation count |
| 34 | `uint16_t` | line number count |
| 36 | `uint32_t` | characteristics |

`RVA = section[segment - 1].virtual_address + offset`

## Frame pointer omission data

Used for stack unwinding, mainly on x86.

**Old FPO stream**: 16-byte records (PE `FPO_DATA`): `uint32_t` start, `uint32_t` procedure size, `uint32_t` locals in DWORDs, `uint16_t` parameters in DWORDs, then `uint16_t` of bit fields (prologue size, saved registers, flags).

**New FPO stream**: 32-byte records sorted by RVA:

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | start RVA |
| 4 | `uint32_t` | code size |
| 8 | `uint32_t` | locals size |
| 12 | `uint32_t` | parameters size |
| 16 | `uint32_t` | maximum stack size |
| 20 | `NameIndex` | unwind program string, in `/names` |
| 24 | `uint16_t` | prologue size |
| 26 | `uint16_t` | saved registers size |
| 28 | `uint32_t` | flags: 1 has SEH, 2 has C++ EH, 4 is function start |

## Fixups

The linker's relocation records, used by binary-rewriting tools. 12 bytes each:

| Offset | Type | Field |
|---|---|---|
| 0 | `uint16_t` | type |
| 2 | `uint16_t` | extra flags |
| 4 | `uint32_t` | RVA of the fixup |
| 8 | `uint32_t` | RVA of the target |

## OMAP

Present when the image was rearranged after linking. An array of {`uint32_t` from RVA, `uint32_t` to RVA} sorted by `from`. To translate an address, find the last entry with `from <= address`, then `to + (address - from)`; `to == 0` means there is no mapping.

When OMAP is present, symbol addresses refer to the **original** layout (the "original section headers" stream), and must be translated.

## Injected sources

Source text embedded in the PDB, for example `.natvis` files.

* `/src/headerblock` (named stream) is the index.
* Each file's bytes are in a named stream `/src/files/<path>`, with the path lowercased and using backslashes.

`/src/headerblock` is a 64-byte header followed by a [serialized hash table](pdb-stream.md#serialized-hash-tables) whose values are 40-byte entries.

| Offset | Type | Header field |
|---|---|---|
| 0 | `uint32_t` | version = 19980827 |
| 4 | `uint32_t` | size of the whole stream |
| 8 | `uint64_t` | file time (Windows `FILETIME`) |
| 16 | `uint32_t` | age |
| 20 | `uint8_t[44]` | padding |

| Offset | Type | Entry field |
|---|---|---|
| 0 | `uint32_t` | entry size = 40 |
| 4 | `uint32_t` | version = 19980827 |
| 8 | `uint32_t` | CRC of the original file |
| 12 | `uint32_t` | file size |
| 16 | `NameIndex` | file name |
| 20 | `NameIndex` | object name |
| 24 | `NameIndex` | virtual file name |
| 28 | `uint8_t` | compression: 0 none, 1 RLE, 2 Huffman, 3 LZ, 101 .NET |
| 29 | `uint8_t` | is virtual |
| 30 | `uint16_t` | padding |
| 32 | `uint8_t[8]` | reserved |

## Other named streams

| Name | Purpose |
|---|---|
| `/LinkInfo` | Linker bookkeeping. LLVM writes it empty |
| `/TMCache` | Type-merge cache for incremental linking |
| `/UDTSRCLINEUNDONE` | Deferred type source-line data |
| `srcsrv` | Source server script used to fetch source from version control |

`srcsrv` is plain text. The others can be dropped or copied unchanged.
