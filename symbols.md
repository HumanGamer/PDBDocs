# Symbol records

[Home](index.md) · Previous: [Module streams](module-stream.md) · Next: [Global and public symbols](globals.md)

Symbol records appear in [module streams](module-stream.md) and in the [symbol record stream](globals.md#symbol-record-stream).

## Framing

| Offset | Type | Field |
|---|---|---|
| 0 | `uint16_t` | length: bytes that follow this field |
| 2 | `uint16_t` | kind (`S_*`) |
| 4 | | payload |

In a PDB, `length + 2` is a multiple of 4. Readers must advance by `length + 2` and may ignore unknown kinds. Tables below describe the payload.

## Scopes

Some records open a scope that is closed by a later end record. Scopes nest.

| Opens | Closes with |
|---|---|
| `S_GPROC32`, `S_LPROC32`, `S_BLOCK32`, `S_THUNK32`, `S_SEPCODE` | `S_END` (0x0006) |
| `S_INLINESITE`, `S_INLINESITE2` | `S_INLINESITE_END` (0x114E) |
| `S_GPROC32_ID`, `S_LPROC32_ID` (object files) | `S_PROC_ID_END` (0x114F) |

Every scope-opening record starts with `uint32_t parent`, `uint32_t end`:

* `parent`: offset of the enclosing scope's opening record, or 0.
* `end`: offset of this scope's end record.

Both are [module stream offsets](module-stream.md#layout). `end` lets you skip a whole function without parsing its contents.

The linker converts `*_ID` procedures into ordinary ones: `S_GPROC32_ID` becomes `S_GPROC32`, its `ItemId` becomes the function's `TypeIndex`, and `S_PROC_ID_END` becomes `S_END`.

## Procedures and code

### S_LPROC32 (0x110F), S_GPROC32 (0x1110), and `_ID` forms (0x1146, 0x1147)

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | parent |
| 4 | `uint32_t` | end |
| 8 | `uint32_t` | next (0) |
| 12 | `uint32_t` | code size |
| 16 | `uint32_t` | debug start: offset after the prologue |
| 20 | `uint32_t` | debug end: offset before the epilogue |
| 24 | `TypeIndex` / `ItemId` | function type |
| 28 | `uint32_t` | code offset |
| 32 | `uint16_t` | section |
| 34 | `uint8_t` | flags |
| 35 | `cstr` | name |

`S_LPROC32_DPC` (0x1155) and `S_LPROC32_DPC_ID` (0x1156), used by kernel code, have the same layout. A procedure's scope is its whole tree of records up to its end record.

Flags: 1 has frame pointer, 2 interrupt return, 4 far return, 8 noreturn, 0x10 unreachable, 0x20 custom calling convention, 0x40 noinline, 0x80 optimized debug info.

### Other code records

| Kind | Name | Fields, in order |
|---|---|---|
| 0x1103 | `S_BLOCK32` | parent, end, `uint32_t` length, `uint32_t` offset, `uint16_t` section, `cstr` name |
| 0x1102 | `S_THUNK32` | parent, end, next, `uint32_t` offset, `uint16_t` section, `uint16_t` length, `uint8_t` kind, `cstr` name, variant bytes |
| 0x1105 | `S_LABEL32` | `uint32_t` offset, `uint16_t` section, `uint8_t` flags, `cstr` name |
| 0x112C | `S_TRAMPOLINE` | `uint16_t` type, `uint16_t` size, `uint32_t` thunk offset, `uint32_t` target offset, `uint16_t` thunk section, `uint16_t` target section |
| 0x1012 | `S_FRAMEPROC` | see [below](#s_frameproc-0x1012) |
| 0x1139 | `S_CALLSITEINFO` | `uint32_t` offset, `uint16_t` section, `uint16_t` pad, `TypeIndex` |
| 0x115E | `S_HEAPALLOCSITE` | `uint32_t` offset, `uint16_t` section, `uint16_t` call instruction length, `TypeIndex` |
| 0x113A | `S_FRAMECOOKIE` | `uint32_t` offset, `uint16_t` register, `uint8_t` kind, `uint8_t` flags |
| 0x1019 | `S_ANNOTATION` | `uint32_t` offset, `uint16_t` section, `uint16_t` count, `cstr[count]` |
| 0x1159 | `S_ARMSWITCHTABLE` | `uint32_t` base offset, `uint16_t` base section, `uint16_t` entry type, `uint32_t` branch offset, `uint32_t` table offset, `uint16_t` branch section, `uint16_t` table section, `uint32_t` entry count |
| 0x115A, 0x115B, 0x1168 | `S_CALLEES`, `S_CALLERS`, `S_INLINEES` | `uint32_t` count, `ItemId[count]` |
| 0x1132 | `S_SEPCODE` | parent, end, `uint32_t` length, `uint32_t` flags (1 lexical scope, 2 returns to parent), `uint32_t` offset, `uint32_t` parent offset, `uint16_t` section, `uint16_t` parent section |
| 0x112A / 0x112B | `S_GMANPROC` / `S_LMANPROC` | as `S_GPROC32` up to debug end, then `uint32_t` metadata token, `uint32_t` offset, `uint16_t` section, `uint8_t` flags, `uint16_t` return register, `cstr` name |

Kind values:

* `S_THUNK32` kind: 0 standard, 1 `this` adjustor, 2 virtual call, 3 p-code, 4 unknown load, 5 incremental trampoline, 6 branch island.
* `S_TRAMPOLINE` type: 0 incremental linking thunk, 1 branch island.
* `S_FRAMECOOKIE` kind: 0 plain copy, 1 XOR with stack pointer, 2 XOR with frame pointer, 3 XOR with R13.
* `S_ARMSWITCHTABLE` entry type: 0 `int8`, 1 `uint8`, 2 `int16`, 3 `uint16`, 4 `int32`, 5 `uint32`, 6 absolute pointer, 7 `uint8` shifted left 1, 8 `uint16` shifted left 1.

`S_CALLSITEINFO` describes an **indirect** call. Its type is usually an `LF_POINTER` to an `LF_PROCEDURE` (function pointers, imports), or an `LF_MFUNCTION` (virtual calls), so be ready to follow a pointer or not. Several records can share one address.

### S_FRAMEPROC (0x1012)

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | frame size |
| 4 | `uint32_t` | padding size |
| 8 | `uint32_t` | offset to padding |
| 12 | `uint32_t` | callee-saved register bytes |
| 16 | `uint32_t` | exception handler offset |
| 20 | `uint16_t` | exception handler section |
| 22 | `uint32_t` | flags |

| Bit | Meaning |
|---|---|
| 0 | uses `alloca` |
| 1 | uses `setjmp` |
| 2 | uses `longjmp` |
| 3 | has inline assembly |
| 4 | has C++ exception handling |
| 5 | declared `inline` |
| 6 | has structured exception handling |
| 7 | `__declspec(naked)` |
| 8 | has buffer security checks |
| 9 | asynchronous exception handling |
| 10 | no stack ordering for security checks |
| 11 | was inlined |
| 12 | strict security checks |
| 13 | safe buffers |
| 18 | built with profile guided optimization |
| 19 | has valid profile counts |
| 20 | optimized for speed |
| 21, 22 | control flow guard checks / write checks |

A procedure has at most one `S_FRAMEPROC`, directly inside it (not in a nested block).

Flag bits 14–15 encode the register that locals are relative to, bits 16–17 the one for parameters: 0 none, 1 stack pointer, 2 frame pointer, 3 base pointer (RSP, RBP, R13 on x64; the virtual frame, EBP, EBX on x86).

## Data, types and constants

| Kind | Name | Fields, in order |
|---|---|---|
| 0x110C / 0x110D | `S_LDATA32` / `S_GDATA32` | `TypeIndex`, `uint32_t` offset, `uint16_t` section, `cstr` name |
| 0x1112 / 0x1113 | `S_LTHREAD32` / `S_GTHREAD32` | same; offset is within the TLS section |
| 0x111C / 0x111D | `S_LMANDATA` / `S_GMANDATA` | same; managed code |
| 0x1108 | `S_UDT` | `TypeIndex`, `cstr` name (a typedef or a named type) |
| 0x1107 | `S_CONSTANT` | `TypeIndex`, `numeric` value, `cstr` name |
| 0x110E | `S_PUB32` | `uint32_t` flags (1 code, 2 function, 4 managed, 8 MSIL), `uint32_t` offset, `uint16_t` section, `cstr` decorated name |
| 0x112D | `S_MANCONSTANT` | `uint32_t` metadata token, `numeric` value, `cstr` name |
| 0x1124 | `S_UNAMESPACE` | `cstr` namespace (a `using` directive) |

## Locals and parameters

| Kind | Name | Fields, in order |
|---|---|---|
| 0x1111 | `S_REGREL32` | `uint32_t` offset, `TypeIndex`, `uint16_t` register, `cstr` name |
| 0x110B | `S_BPREL32` | `int32_t` offset from the frame pointer, `TypeIndex`, `cstr` name |
| 0x1106 | `S_REGISTER` | `TypeIndex`, `uint16_t` register, `cstr` name |
| 0x113E | `S_LOCAL` | `TypeIndex`, **`uint16_t`** flags, `cstr` name |
| 0x1171 | `S_REGREL32_INDIR` | `uint32_t` offset, `TypeIndex`, `uint32_t` offset in the object, `uint16_t` register, `cstr` name. The value is at `*(register + offset) + offset_in_object` |
| 0x1153 | `S_FILESTATIC` | `TypeIndex`, `uint32_t` module file name offset, `uint16_t` flags, `cstr` name |

`S_LOCAL` flags: 0x001 parameter, 0x002 address taken, 0x004 compiler generated, 0x008 aggregate, 0x010 part of an aggregate, 0x020 aliased, 0x040 alias, 0x080 return value, 0x100 optimized out, 0x200 enregistered global, 0x400 enregistered static.

### Def-range records

Optimized code moves variables around. `S_LOCAL` gives only the name and type; the `S_DEFRANGE_*` records that follow it say where the value lives over which addresses.

Most end with an address range and a list of gaps:

| Type | Field |
|---|---|
| `uint32_t` | start offset |
| `uint16_t` | section |
| `uint16_t` | range length |
| {`uint16_t` gap start, `uint16_t` gap length}[] | holes within the range, to the end of the record |

| Kind | Name | Fields before the range |
|---|---|---|
| 0x113F | `S_DEFRANGE` | `uint32_t` program |
| 0x1140 | `S_DEFRANGE_SUBFIELD` | `uint32_t` program, `uint32_t` offset in parent |
| 0x1141 | `S_DEFRANGE_REGISTER` | `uint16_t` register, `uint16_t` may-have-no-name |
| 0x1142 | `S_DEFRANGE_FRAMEPOINTER_REL` | `int32_t` offset |
| 0x1143 | `S_DEFRANGE_SUBFIELD_REGISTER` | `uint16_t` register, `uint16_t` may-have-no-name, `uint32_t` offset in parent (low 12 bits) |
| 0x1144 | `S_DEFRANGE_FRAMEPOINTER_REL_FULL_SCOPE` | `int32_t` offset — **and no range** |
| 0x1145 | `S_DEFRANGE_REGISTER_REL` | `uint16_t` register, `uint16_t` flags (bit 0 spilled member; bits 4–15 offset in parent), `int32_t` offset |
| 0x1177 | `S_DEFRANGE_REGISTER_REL_INDIR` | as 0x1145, then `int32_t` offset in the object (added after dereferencing) |

## Inline sites

`S_INLINESITE` (0x114D): `uint32_t` parent, `uint32_t` end, `ItemId` inlinee, then binary annotations to the end of the record. `S_INLINESITE2` (0x115D) has a `uint32_t` invocation count before the annotations.

### Binary annotations

A small byte-coded program describing which code ranges belong to the inlined function and their line numbers.

Each number (opcode or operand) is compressed, **most significant bytes first**:

| First byte | Length | Value |
|---|---|---|
| `0xxxxxxx` | 1 | the low 7 bits |
| `10xxxxxx` | 2 | 6 bits, then 1 byte |
| `110xxxxx` | 4 | 5 bits, then 3 bytes |

A **signed** operand stores the sign in the low bit: `v = u >> 1`, negated if `u & 1`.

| Opcode | Name | Operands |
|---|---|---|
| 0 | end (also padding) | — |
| 1 | CodeOffset | absolute code offset |
| 2 | ChangeCodeOffsetBase | section number |
| 3 | ChangeCodeOffset | delta |
| 4 | ChangeCodeLength | length |
| 5 | ChangeFile | checksum entry offset |
| 6 | ChangeLineOffset | signed delta |
| 7 | ChangeLineEndDelta | delta |
| 8 | ChangeRangeKind | 0 expression, 1 statement |
| 9 | ChangeColumnStart | column |
| 10 | ChangeColumnEndDelta | signed delta |
| 11 | ChangeCodeOffsetAndLineOffset | one number: low 4 bits code delta, remaining bits signed line delta |
| 12 | ChangeCodeLengthAndCodeOffset | length, then code delta |
| 13 | ChangeColumnEnd | column |

Code offsets are relative to the start of the enclosing procedure. Line offsets and the starting file come from the function's [inlinee lines entry](module-stream.md#inlinee-lines-0xf6).

## Module information records

| Kind | Name | Fields, in order |
|---|---|---|
| 0x1101 | `S_OBJNAME` | `uint32_t` signature, `cstr` object path |
| 0x1116 | `S_COMPILE2` (older) | `uint32_t` flags, `uint16_t` machine, `uint16_t[3]` front-end version, `uint16_t[3]` back-end version, `cstr` compiler, optional further `cstr`s ended by an empty string |
| 0x113C | `S_COMPILE3` | `uint32_t` flags (low 8 bits = language), `uint16_t` machine, `uint16_t[4]` front-end version, `uint16_t[4]` back-end version, `cstr` compiler |
| 0x113D | `S_ENVBLOCK` | `uint8_t` flags, then alternating key / value `cstr`s, ended by an empty string |
| 0x114C | `S_BUILDINFO` | `ItemId` of an `LF_BUILDINFO` |
| 0x1136 | `S_SECTION` | `uint16_t` number, `uint8_t` log2 alignment, `uint8_t` reserved, `uint32_t` RVA, `uint32_t` length, `uint32_t` characteristics, `cstr` name |
| 0x1137 | `S_COFFGROUP` | `uint32_t` size, `uint32_t` characteristics, `uint32_t` offset, `uint16_t` section, `cstr` name |
| 0x1138 | `S_EXPORT` | `uint16_t` ordinal, `uint16_t` flags, `cstr` name |

A module has one `S_COMPILE2` or `S_COMPILE3`, and at most one `S_BUILDINFO`. `S_SECTION` and `S_COFFGROUP` appear in the `* Linker *` module.

`S_COMPILE3` flags above the language byte: 0x100 edit and continue, 0x200 no debug info, 0x400 link-time code generation, 0x800 no data alignment, 0x1000 managed code, 0x2000 security checks, 0x4000 hot patchable, 0x8000 converted by CVTCIL, 0x10000 MSIL module, 0x20000 SDL, 0x40000 PGO, 0x80000 exp module.

| Value | Language | Value | Language |
|---|---|---|---|
| 0 | C | 12 | CIL |
| 1 | C++ | 13 | Java |
| 2 | Fortran | 14 | JScript |
| 3 | MASM | 15 | MSIL (LTCG) |
| 4 | Pascal | 16 | HLSL |
| 5 | Basic | 17 | Objective-C |
| 6 | Cobol | 18 | Objective-C++ |
| 7 | Linker | 19 | Swift |
| 8 | CVTRES | 20 | AliasObj |
| 9 | CVTPGD | 21 | Rust |
| 10 | C# | 22 | Go |
| 11 | Visual Basic .NET | | |

`S_EXPORT` flags: 1 constant, 2 data, 4 private, 8 no name, 0x10 explicit ordinal, 0x20 forwarder.

## Register numbers

Register fields use CodeView numbering, which depends on the machine.

| x64 | Value | x86 | Value |
|---|---|---|---|
| RAX, RBX, RCX, RDX | 328–331 | EAX, ECX, EDX, EBX | 17–20 |
| RSI, RDI, RBP, RSP | 332–335 | ESP, EBP, ESI, EDI | 21–24 |
| R8–R15 | 336–343 | virtual frame | 30006 |

The full list is in LLVM's [`CodeViewRegisters.def`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/DebugInfo/CodeView/CodeViewRegisters.def). Kinds not listed on this page are in [`CodeViewSymbols.def`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/DebugInfo/CodeView/CodeViewSymbols.def).
