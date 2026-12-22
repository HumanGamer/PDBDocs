# Overview and conventions

[Home](index.md) · Next: [MSF container](msf.md)

## What a PDB is

A PDB holds the debugging information for one executable or DLL: function names and addresses, types, local variables, and the mapping from machine code to source lines.

It has two layers, and it helps to keep them separate in your code:

1. **Container** ([MSF](msf.md), or [MSFZ](msfz.md)). A tiny file system inside one file. It stores numbered byte arrays called **streams** and knows nothing about debugging.
2. **Contents**. What each stream means.

| Stream index | Name | Contents |
|---|---|---|
| 0 | Old directory | Unused. Write it with size 0 |
| 1 | [PDB Info](pdb-stream.md) | Version, GUID, age, stream names |
| 2 | [TPI](tpi-stream.md) | Type records |
| 3 | [DBI](dbi-stream.md) | Module list and indices of most other streams |
| 4 | [IPI](tpi-stream.md) | ID records (function IDs, strings, build info) |
| 5 and up | | Found through stream 1 or stream 3, never by a fixed number |

How you reach the other streams:

| Stream | Where its index is stored |
|---|---|
| `/names`, `/LinkInfo`, `/src/headerblock`, any named stream | Named stream map in stream 1 |
| Global symbol hash (GSI), public symbol hash (PSI), symbol records | DBI header |
| One stream per module | That module's entry in the DBI stream |
| Section headers, FPO, OMAP, ... | DBI optional debug header |
| TPI hash, IPI hash | TPI / IPI header |

## Glossary

| Term | Meaning | Also called |
|---|---|---|
| age | Counter incremented when an executable and its PDB are rewritten together | |
| contribution | A piece of one module (a function, a variable) placed in the executable | |
| executable | The PE file the PDB describes: `.exe`, `.dll`, `.sys` | image |
| forward reference | A type record that names a class without describing its members | |
| interval | `page_size` consecutive pages; each has two reserved for the free page map | |
| module | One input to the linker, normally an object file | compiland |
| page | The MSF unit of allocation | block (LLVM) |
| stream | A numbered byte array inside the container | |
| symbol record stream | The stream of global symbol records | GSS (pdb-rs), `SymRecordStream` (LLVM) |
| global symbol hash | Name lookup table over those records | GSI |
| public symbol hash | Name and address lookup table over the publics | PSI |
| TPI | The type stream | type database |
| UDT | User-defined type: class, struct, union, enum | |
| RVA | Address relative to where the executable is loaded | |

A "linker PDB" describes a finished executable and is what this reference covers. A "compiler PDB" (`cl /Zi`) holds debug information for object files that are not linked yet. A "mini PDB" (`/DEBUG:FASTLINK`, deprecated) leaves most information in the object files.

## Conventions

**Code examples are in C#** (.NET 7 or later). The format itself does not depend on any language. The examples assume:

```csharp
using System;
using System.Buffers.Binary;
using System.IO;
using System.Text;
```

The tables name types as in C's `<cstdint>`. In C#:

| Tables | C# | `BinaryReader` method |
|---|---|---|
| `uint8_t` | `byte` | `ReadByte` |
| `uint16_t` / `int16_t` | `ushort` / `short` | `ReadUInt16` / `ReadInt16` |
| `uint32_t` / `int32_t` | `uint` / `int` | `ReadUInt32` / `ReadInt32` |
| `uint64_t` / `int64_t` | `ulong` / `long` | `ReadUInt64` / `ReadInt64` |
| `char[N]` | `byte[]` | `ReadBytes(N)` |

A C# `char` is 16 bits and `ReadChar` decodes text, so do not use either for the format's `char` fields. `BinaryReader` has no method for a zero-terminated string (`ReadString` expects a length prefix): read bytes up to the zero and decode them as UTF-8.

**Byte order is little-endian** for every integer and float in the format. The only exception to "read it as one integer" is the [GUID](#guid) and the variable-length integers in [inline annotations](symbols.md#binary-annotations), which are described where they occur.

**Types** are written as in C's `<cstdint>`:

| Notation | Meaning |
|---|---|
| `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t` | Unsigned, little-endian |
| `int16_t`, `int32_t`, `int64_t` | Signed two's complement, little-endian |
| `char[N]` | Exactly N bytes |
| `cstr` | Bytes ending in a single `0x00` (UTF-8 in modern files; very old files may use an ANSI code page) |
| `TypeIndex` | `uint32_t` referring to a [TPI](tpi-stream.md) record or a primitive type |
| `ItemId` | `uint32_t` referring to an [IPI](tpi-stream.md) record |
| `NameIndex` | `uint32_t` byte offset into the [`/names` string data](pdb-stream.md#the-names-stream) |
| `numeric` | Variable-length [numeric leaf](type-records.md#numeric-leaves) |
| `StreamIndex` | `uint16_t`. `0xFFFF` means "no stream" |

**Offsets** in tables are in bytes from the start of the structure being described. Structures are packed: there is no implicit compiler padding, so every padding byte is listed. Do not overlay native structs unless your language guarantees packing and you are on a little-endian machine.

**Alignment** `align4(x)` means `(x + 3) & ~3`.

**Sections and segments.** Code and data addresses are stored as a pair: a 1-based PE section number (`uint16_t`, called "segment") and an offset within that section. To get an RVA, add the section's `VirtualAddress`, taken from the [section header stream](other-streams.md#section-headers).

## GUID

16 bytes. When printed as text, the first three fields are little-endian integers and the last 8 are plain bytes.

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | Data1 |
| 4 | `uint16_t` | Data2 |
| 6 | `uint16_t` | Data3 |
| 8 | `uint8_t[8]` | Data4 |

## Matching a PDB to an executable

The PE file's debug directory (entry type 2, CodeView) points at this record:

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 4 | `char[4]` | `"RSDS"` |
| 4 | 16 | GUID | Must equal the GUID in the [PDB Info stream](pdb-stream.md) |
| 20 | 4 | `uint32_t` | Age |
| 24 | var | `cstr` | Path of the PDB as the linker wrote it |

A debugger accepts the PDB when GUID and age match. The age also appears in the PDB Info stream and the DBI header. If your editor keeps the executable unchanged, **do not change the GUID or age**, or debuggers will reject your file.

## Identifying the container

| First bytes of the file | Format |
|---|---|
| `Microsoft C/C++ MSF 7.00\r\n\x1aDS\0\0\0` | [MSF](msf.md) (normal PDB) |
| `Microsoft MSFZ Container\r\n\x1aALD\0\0` | [MSFZ](msfz.md) (compressed) |
| `Microsoft C/C++ program database 2.00\r\n\x1aJG\0\0` | [Small MSF](msf.md#small-msf-200) (obsolete) |
| `BSJB` | Portable PDB (.NET). A completely different format, not covered here |
