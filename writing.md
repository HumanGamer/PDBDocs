# Writing and editing

[Home](index.md) · Previous: [Other streams](other-streams.md) · Next: [Corrections](errata.md)

## A recommended design

1. **Load** every stream into memory as raw bytes.
2. **Parse** only the streams you intend to change.
3. **Regenerate** those streams and copy all others byte for byte.
4. **Write a new MSF file** ([steps](msf.md#writing-an-msf-file)), then replace the original.

Keep stream indices stable. Then every stored `StreamIndex` stays valid. To delete a stream, make it nil; do not renumber.

This preserves data you do not understand, and avoids the complexity of in-place updates.

## What refers to what

| If you change... | ...you must also update |
|---|---|
| A stream's size or contents | Only the MSF layer |
| Stream numbering | PDB Info named map, DBI header, module info, optional debug header, TPI/IPI headers |
| Strings in `/names` (moved or removed) | File checksum entries, frame data, `LF_UDT_MOD_SRC_LINE`, injected sources |
| A TPI record's content | Its hash value; later index offsets if the size changed |
| TPI record numbering | Every `TypeIndex` in TPI, IPI, symbols, and the hash stream |
| IPI record numbering | `S_BUILDINFO`, `S_INLINESITE`, inlinee lines, caller/callee lists, other IPI records |
| Module stream symbol offsets | `parent` / `end` fields, `S_PROCREF` offsets, `sym_byte_size` |
| Symbol record stream offsets | GSI, PSI hash and address map, module global refs |
| Module order | Section contributions, `S_*PROCREF` module numbers, source info, `LF_UDT_MOD_SRC_LINE` |
| A function's name | Its module record, its `S_*PROCREF`, its `S_PUB32` (decorated name), its `LF_FUNC_ID` / `LF_MFUNC_ID` |
| A type's name | Both the forward reference and the definition, `S_UDT`, the type hashes, names of member functions |

## Common edits

### Rename a public symbol

1. Rewrite the `S_PUB32` record.
2. Rebuild the symbol record stream (offsets after it move).
3. Rebuild the PSI and GSI streams.
4. Remap each module's global refs.

### Rename a struct member

1. Rewrite the `LF_FIELDLIST` containing it, re-padding each member.
2. Recompute that record's CRC hash.
3. Fix `type_record_bytes` and the index offsets.

### Add a type

1. Append its field list, then the record that refers to it.
2. Append hash values; extend the index offsets if you crossed an 8 KiB boundary.
3. Increase `type_index_end` and `type_record_bytes`.
4. To let debuggers find it by name, also add an `S_UDT` to the globals.

### Add a public symbol for an address

1. Work out the section and offset from the RVA.
2. Append an `S_PUB32` to the symbol record stream.
3. Rebuild the PSI (hash and address map).

## Building a PDB from scratch

A workable order, because later steps need values produced by earlier ones:

1. **Reserve stream numbers** 0–4, then one for each other stream you will write.
2. **`/names`**: collect every source path.
3. **IPI and TPI**: build records (dependencies first), then headers and hash streams.
4. **Module streams**: symbols, then C13 data; record each symbol's offset.
5. **Symbol record stream**: publics, then globals, using the module offsets for `S_PROCREF`.
6. **GSI and PSI**: from the symbol record offsets.
7. **Section headers** stream: copy from the executable.
8. **DBI**: header, module info, section contributions (sorted), section map, source info, EC names, optional debug header.
9. **PDB Info**: GUID and age from the executable, named stream map, `VC140` feature.
10. **MSF**: lay out and write.

### Minimum useful content

| Goal | Needed |
|---|---|
| Function names in stack traces | PDB Info, DBI, symbol records, PSI, GSI (may be empty), section headers |
| Source lines | Plus module info, section contributions, module streams with C13 lines, `/names` |
| Variables and types | Plus TPI, IPI and private symbols |

Write TPI and IPI streams with valid headers even when they have no records.

## Getting an executable to accept your PDB

Read the `RSDS` record from the executable ([format](overview.md#matching-a-pdb-to-an-executable)) and put its GUID in the PDB Info stream and its age in both the PDB Info stream and the DBI header.

## Deterministic output

If identical input should give identical bytes:

* Zero all padding and unused page tails.
* Fix the order of streams, hash table insertions and sorted arrays.
* Derive the GUID and signature from a hash of the content rather than a clock or random source.

Orders and values that pdb-rs suggests, where the format leaves a choice:

| Structure | Choice |
|---|---|
| MSF | `active_fpm` = 1, fill the inactive FPM with a constant, assign page numbers in increasing order, no nil streams in Small MSF |
| `/names` | Unique strings, sorted, empty string first |
| Modules | Sort by (module name, object file name), then update module indices everywhere |
| Module info | `old_module_index` = the module index, clear the "written" flag, zero `unused2` and padding |
| Source info | Unique names, sorted; each module's offsets sorted; modules in module order with no gaps |
| Type modifiers | One `LF_MODIFIER` with all qualifiers, not a chain of them |
| C13 data | File checksums before line subsections; line subsections by section and offset |
| Optional debug streams | Allocate in the order of the header's positions |

## Testing your output

| Tool | Command |
|---|---|
| LLVM | `llvm-pdbutil dump --all your.pdb` |
| pdb-rs | `pdbtool dump` and its check commands |
| Microsoft | `cvdump.exe` from [microsoft-pdb](https://github.com/microsoft/microsoft-pdb), or load it in WinDbg with `!sym noisy` |

A good first milestone is **round-tripping**: read a PDB, write it back without changes, and confirm the streams are identical. To make test files without Visual Studio:

```
clang++ --target=x86_64-pc-windows-msvc -g -gcodeview -c t.cpp -o t.obj
lld-link /debug /entry:main /subsystem:console /nodefaultlib t.obj /out:t.exe /pdb:t.pdb
```

`llvm-pdbutil` being able to read a file does not guarantee that Microsoft's tools accept it. Test with the debugger you care about.
