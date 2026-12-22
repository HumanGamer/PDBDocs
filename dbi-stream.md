# DBI stream (stream 3)

[Home](index.md) · Previous: [Type and ID records](type-records.md) · Next: [Module streams](module-stream.md)

The DBI ("debug information") stream is the hub of the PDB. It lists every module (object file) and says where most other streams are.

## Header (64 bytes)

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 4 | `int32_t` | signature = -1 |
| 4 | 4 | `uint32_t` | version. `19990903` (V70) |
| 8 | 4 | `uint32_t` | age. Same as the [PDB Info](pdb-stream.md) age |
| 12 | 2 | `StreamIndex` | [global symbol hash stream](globals.md) |
| 14 | 2 | `uint16_t` | build_number |
| 16 | 2 | `StreamIndex` | [public symbol hash stream](globals.md#public-symbol-stream-psi) |
| 18 | 2 | `uint16_t` | PDB DLL version |
| 20 | 2 | `StreamIndex` | [symbol record stream](globals.md#symbol-record-stream) |
| 22 | 2 | `uint16_t` | PDB DLL rebuild number |
| 24 | 4 | `int32_t` | module_info_size |
| 28 | 4 | `int32_t` | section_contribution_size |
| 32 | 4 | `int32_t` | section_map_size |
| 36 | 4 | `int32_t` | source_info_size |
| 40 | 4 | `int32_t` | type_server_map_size |
| 44 | 4 | `uint32_t` | MFC type server index |
| 48 | 4 | `int32_t` | optional_debug_header_size |
| 52 | 4 | `int32_t` | ec_size |
| 56 | 2 | `uint16_t` | flags: 1 incrementally linked, 2 private symbols stripped, 4 has conflicting C types |
| 58 | 2 | `uint16_t` | machine: `0x014C` x86, `0x8664` x64, `0xAA64` ARM64 |
| 60 | 4 | `uint32_t` | reserved (0) |

`build_number`: bits 0–7 minor, bits 8–14 major, bit 15 = "new format" (set it). For example `0x8E0B` is 14.11.

Other version values: 930803 (VC41), 19960307 (V50), 19970606 (V60), 20091201 (V110). Write V70.

## Substreams

They follow the header **in this order**. Note that the last two are in the opposite order from their size fields.

| Order | Substream | Size field |
|---|---|---|
| 1 | [Module info](#module-info) | module_info_size |
| 2 | [Section contributions](#section-contributions) | section_contribution_size |
| 3 | [Section map](#section-map) | section_map_size |
| 4 | [Source info](#source-info) | source_info_size |
| 5 | Type server map (empty in practice) | type_server_map_size |
| 6 | [Edit-and-Continue names](#ec-substream) | ec_size |
| 7 | [Optional debug header](#optional-debug-header) | optional_debug_header_size |

The header plus these sizes equals the stream size. No size is negative. Keep every substream a multiple of 4 bytes, so that each one starts aligned.

If the age here differs from the [PDB Info](pdb-stream.md) age (some tools update only one), trust the PDB Info age.

## Module info

One variable-length entry per module, back to back. A module is one input to the linker: an object file, a library member, an import, or the synthetic `* Linker *` module. Modules are numbered by position, starting at 0.

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 4 | `uint32_t` | Unused (historically a pointer). LLVM writes the module index |
| 4 | 28 | [SectionContrib](#section-contributions) | This module's first section contribution |
| 32 | 2 | `uint16_t` | flags: bit 0 written/dirty, bit 1 has EC info, bits 8–15 type server index |
| 34 | 2 | `StreamIndex` | [module stream](module-stream.md), or `0xFFFF` |
| 36 | 4 | `uint32_t` | sym_byte_size (including the 4-byte signature) |
| 40 | 4 | `uint32_t` | c11_byte_size |
| 44 | 4 | `uint32_t` | c13_byte_size |
| 48 | 2 | `uint16_t` | source_file_count |
| 50 | 2 | | padding |
| 52 | 4 | `uint32_t` | Unused (historically a pointer) |
| 56 | 4 | `NameIndex` | Source file name, in the [EC names](#ec-substream) table |
| 60 | 4 | `NameIndex` | Compiler PDB path, in the EC names table |
| 64 | var | `cstr` | module_name |
| | var | `cstr` | object_file_name (for a library member, the `.lib`) |
| | 0–3 | | Zero padding to a multiple of 4 |

A module with no code has a "null" contribution: section `0xFFFF`, size -1.

The two names together identify a module outside the PDB:

| module_name | object_file_name | Meaning |
|---|---|---|
| `my_app.obj` | `my_app.obj` | Object file given to the linker |
| `printf.obj` | `msvcrtd.lib` | Member of a static library |
| `version.res` | `version.res` | Compiled resource file |
| `Import:KERNEL32.dll` | `kernel32.lib` | Imports from an import library |

No two modules share a module stream. If `stream` is `0xFFFF`, the three byte sizes are 0, and `c11_byte_size` and `c13_byte_size` are never both non-zero. There can be at most 65534 modules.

## Section contributions

Maps address ranges to modules, so a debugger can find which module covers an address.

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | version: `0xF12EBA2D` (usual) or `0xF13151E4` |
| 4 | entries | to the end of the substream |

Each entry (28 bytes):

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 2 | `uint16_t` | section (1-based) |
| 2 | 2 | | padding |
| 4 | 4 | `int32_t` | offset in the section |
| 8 | 4 | `int32_t` | size |
| 12 | 4 | `uint32_t` | PE section characteristics |
| 16 | 2 | `uint16_t` | module index (0-based) |
| 18 | 2 | | padding |
| 20 | 4 | `uint32_t` | data CRC |
| 24 | 4 | `uint32_t` | relocation CRC |

With version `0xF13151E4` each entry is 32 bytes, adding `uint32_t` COFF section index.

Entries are **sorted by (section, offset)** and do not overlap, so you can binary-search them.

## Section map

| Offset | Type | Field |
|---|---|---|
| 0 | `uint16_t` | count |
| 2 | `uint16_t` | logical count (same value) |
| 4 | entry[count] | 20 bytes each |

| Offset | Type | Field |
|---|---|---|
| 0 | `uint16_t` | flags |
| 2 | `uint16_t` | overlay (0) |
| 4 | `uint16_t` | group (0) |
| 6 | `uint16_t` | frame: section number, 1-based |
| 8 | `uint16_t` | section name index (`0xFFFF`) |
| 10 | `uint16_t` | class name index (`0xFFFF`) |
| 12 | `uint32_t` | offset (0) |
| 16 | `uint32_t` | length in bytes |

Flags: `0x001` read, `0x002` write, `0x004` execute, `0x008` 32-bit, `0x100` selector, `0x200` absolute, `0x400` group.

Linkers write one entry per PE section (length = virtual size, flags including `0x108`) plus a final entry for absolute symbols: flags `0x208`, length `0xFFFFFFFF`.

## Source info

Lists the source files of each module.

| Order | Type | Field |
|---|---|---|
| 1 | `uint16_t` | num_modules |
| 2 | `uint16_t` | num_sources — **do not trust** (truncated when there are more than 65535) |
| 3 | `uint16_t[num_modules]` | start index of each module — also unreliable for large PDBs |
| 4 | `uint16_t[num_modules]` | file count of each module |
| 5 | `uint32_t[total]` | Offsets into the name buffer. `total` = sum of the file counts |
| 6 | `char[]` | Name buffer: `cstr` file names |
| 7 | | Padding to a multiple of 4 |

The name offsets are grouped by module, in module order. Compute each module's start by summing the counts before it. Offsets are relative to the start of the name buffer (this buffer is separate from `/names`). Identical names are normally stored once.

## EC substream

A string table in the same format as the [`/names` stream](pdb-stream.md#the-names-stream), used by Edit-and-Continue. The two `NameIndex` fields in module info point into it.

If you have nothing to store, write a table containing only the empty string.

## Optional debug header

An array of `StreamIndex`. Its length is `optional_debug_header_size / 2`; missing entries and `0xFFFF` mean the stream is absent.

| Position | Stream |
|---|---|
| 0 | [FPO data](other-streams.md#frame-pointer-omission-data) |
| 1 | Exception data |
| 2 | [Fixup data](other-streams.md#fixups) |
| 3 | [OMAP to source](other-streams.md#omap) |
| 4 | OMAP from source |
| 5 | [Section headers](other-streams.md#section-headers) |
| 6 | Token / RID map |
| 7 | Xdata |
| 8 | Pdata |
| 9 | New FPO data |
| 10 | Original section headers |

To keep the substream a multiple of 4 bytes, append an extra `0xFFFF` if needed.
