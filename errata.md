# Corrections and open questions

[Home](index.md) · Previous: [Writing and editing](writing.md)

If you are cross-checking this reference against [pdb-rs](https://github.com/microsoft/pdb-rs/tree/main/docs) or the [LLVM docs](https://llvm.org/docs/PDB/index.html), these are the places where they differ from it. They reflect the sources as read in December 2026 and may since have been fixed.

## Differences found

| Topic | Source says | This reference says | Basis |
|---|---|---|---|
| `S_GDATA32`, `S_LDATA32` values (pdb-rs symbol summary) | 0x1007, 0x1008 | 0x110D, 0x110C | LLVM definitions; sample PDB |
| `LF_ARRAY` value (pdb-rs types table) | 0x1502 | 0x1503 (0x1502 is `LF_ENUMERATE`) | LLVM definitions |
| TPI hash values (pdb-rs) | CRC of each record | Depends on the record kind | LLVM source; sample PDB |
| GSI bucket order (pdb-rs) | by hash, then offset | by length, then name | LLVM source |
| GSI record kinds (pdb-rs list) | omits `S_PROCREF` | includes it | Sample PDB |
| PSI address map (pdb-rs, one sentence) | sorted by name | sorted by address | LLVM source; sample PDB |
| `S_LOCAL` flags (pdb-rs) | `uint32_t` | `uint16_t` | LLVM source; sample PDB |
| `LF_BUILDINFO`, `LF_SUBSTR_LIST` (pdb-rs structs) | no count field | `uint16_t` / `uint32_t` count | LLVM source |
| Type record alignment (pdb-rs) | 2 bytes | 4 bytes in PDBs | LLVM source; sample PDB |
| `/names` string size (pdb-rs) | must be a multiple of 4 | no alignment | Sample PDB (66 bytes) |
| Superblock page map (LLVM) | a single page number | an array, almost always of length 1 | pdb-rs |
| DBI version (pdb-rs) | 20091201 is current | write 19990903 | LLVM docs; sample PDB (from LLVM's linker) |
| Stream directory pages in the FPM (pdb-rs) | contradicts itself on free or busy | mark them busy | LLVM source; sample PDB |
| Small MSF directory page numbers (pdb-rs header struct) | `uint32_t` | `uint16_t` | Microsoft `msf.cpp`; pdb-rs's own reader |
| Small MSF directory location and FPM (pdb-rs) | section left empty / TODO | see [Small MSF](msf.md#small-msf-200) | Microsoft `msf.cpp` |
| Procedure `end` offset (pdb-rs) | relative to the procedure record | offset in the module stream | LLVM source; sample PDB |
| Managed procedure record (pdb-rs) | no return register | `uint16_t` return register after flags | Microsoft `cvinfo.h` |
| `LF_FRIENDCLS` value (pdb-rs) | 0x040B (the old 16-bit record) | 0x140A | LLVM definitions |
| LLVM public and global stream pages | empty | see [Global and public symbols](globals.md) | |

## Not verified

The sample used for checking was a small x64 PDB from `lld-link`. The following rest only on the written sources:

* Anything produced only by Microsoft's incremental linker: PSI thunk tables, TPI hash adjusters, the type server map, `/TMCache`.
* The DBI version and PDB DLL version written by current `link.exe`.
* Multi-interval free page maps (files over 128 MiB at 4096-byte pages).
* MSFZ and Small MSF.
* FPO, OMAP, fixup and injected-source streams.
* The module number base in `LF_UDT_MOD_SRC_LINE`.

Corrections backed by a real file are welcome: please open an issue.
