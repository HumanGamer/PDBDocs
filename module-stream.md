# Module streams and line numbers

[Home](index.md) · Previous: [DBI stream](dbi-stream.md) · Next: [Symbol records](symbols.md)

Each module with debug info has its own stream, named by its [module info entry](dbi-stream.md#module-info). It holds that object file's private symbols and line numbers.

## Layout

| Order | Size | Contents |
|---|---|---|
| 1 | 4 | `uint32_t` signature = 4 (C13 format) |
| 2 | `sym_byte_size - 4` | [Symbol records](symbols.md) |
| 3 | `c11_byte_size` | Old-style line data (normally 0) |
| 4 | `c13_byte_size` | [C13 subsections](#c13-subsections) |
| 5 | 4 | `uint32_t` global_refs_size in bytes |
| 6 | `global_refs_size` | `uint32_t[]`: offsets into the [symbol record stream](globals.md#symbol-record-stream) |

Global refs list the global symbols this module references. It is safe to write size 0.

Offsets stored **inside** symbol records (`parent`, `end`, and references from the globals) are measured from the start of this stream, so the first record is at offset 4.

## C13 subsections

Each subsection is:

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | kind. If bit 31 is set, ignore the subsection |
| 4 | `uint32_t` | size of the data |
| 8 | `uint8_t[size]` | data |
| | | padding to a multiple of 4 |

| Kind | Name |
|---|---|
| 0xF1 | Symbols (object files) |
| 0xF2 | [Lines](#lines-0xf2) |
| 0xF3 | String table (object files) |
| 0xF4 | [File checksums](#file-checksums-0xf4) |
| 0xF5 | Frame data |
| 0xF6 | [Inlinee lines](#inlinee-lines-0xf6) |
| 0xF7 | Cross-scope imports |
| 0xF8 | Cross-scope exports |
| 0xF9 | IL lines |
| 0xFA, 0xFB | Function / type token maps (.NET) |
| 0xFC | Merged assembly input |
| 0xFD | COFF symbol RVA |
| 0xFE | Inlinee token map (.NET) |
| 0xFF, 0x100 | XFG type hashes (control flow guard) |

How line information connects:

```
Lines block ──(byte offset within checksum data)──► checksum entry ──(NameIndex)──► /names
```

## File checksums (0xF4)

A module has at most one. Entries are packed, each padded to 4 bytes:

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 4 | `NameIndex` | File path, in [`/names`](pdb-stream.md#the-names-stream) |
| 4 | 1 | `uint8_t` | checksum_size |
| 5 | 1 | `uint8_t` | kind: 0 none, 1 MD5 (16), 2 SHA-1 (20), 3 SHA-256 (32) |
| 6 | var | `uint8_t[checksum_size]` | checksum of the source file |
| | | | padding |

Other structures identify a file by the **byte offset of its entry** within this subsection's data.

## Lines (0xF2)

One subsection per contiguous code range, usually one per function.

### Header (12 bytes)

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | Code start: offset within the section |
| 4 | `uint16_t` | Section |
| 6 | `uint16_t` | flags: 1 = has columns |
| 8 | `uint32_t` | Code size in bytes |

### File blocks

Repeated until the subsection ends, in order of increasing code offset. Every block has at least one line.

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | Offset of the file's [checksum entry](#file-checksums-0xf4) |
| 4 | `uint32_t` | num_lines |
| 8 | `uint32_t` | block_size in bytes, including this 12-byte header |
| 12 | line[num_lines] | 8 bytes each |
| | column[num_lines] | 4 bytes each, only if flags bit 0 is set |

Line entry:

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | Code offset, relative to the header's code start |
| 4 | `uint32_t` | bits 0–23 start line; bits 24–30 end line delta; bit 31 is-statement |

Column entry: `uint16_t` start column, `uint16_t` end column.

The line values `0xFEEFEE` and `0xF00F00` are markers for compiler-generated code that the debugger should not stop on or step into.

Each entry covers from its offset to the next entry's offset (or to the end of the code range).

## Inlinee lines (0xF6)

Says where each inlined function was defined. [`S_INLINESITE`](symbols.md#inline-sites) line numbers are relative to this.

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | signature: 0 normal, 1 with extra files |
| 4 | entries | |

| Type | Entry field |
|---|---|
| `ItemId` | The inlined function (`LF_FUNC_ID` or `LF_MFUNC_ID`) |
| `uint32_t` | Offset of the file checksum entry |
| `uint32_t` | Line number where the function starts |
| `uint32_t` | extra_count — signature 1 only |
| `uint32_t[extra_count]` | Further checksum offsets — signature 1 only |

## Frame data (0xF5) and cross-scope references

Frame data entries are the same 32-byte records as in the [new FPO stream](other-streams.md#frame-pointer-omission-data). In object files the subsection starts with a 4-byte relocation pointer.

Cross-scope imports (0xF7) are repeated {`NameIndex` module name, `uint32_t` count, `uint32_t[count]` ids}. Cross-scope exports (0xF8) are pairs {`uint32_t` local id, `uint32_t` global id}.

## Editing module streams

If you add or remove bytes in the symbol area you must:

1. Fix every `parent` and `end` offset in the module.
2. Fix every [`S_PROCREF` / `S_LPROCREF`](globals.md#references-to-module-symbols) that points into this module.
3. Update `sym_byte_size` in the module info entry.

If you only rename something and the new record has the same (padded) length, nothing else moves.
