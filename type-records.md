# Type and ID records

[Home](index.md) · Previous: [TPI and IPI](tpi-stream.md) · Next: [DBI stream](dbi-stream.md)

Every record starts with `uint16_t length`, `uint16_t kind` (see [framing](tpi-stream.md#records)). The tables below describe the **payload**, starting after `kind`.

* [Numeric leaves](#numeric-leaves) · [Padding](#padding) · [Primitive types](#primitive-types)
* [Simple types](#simple-types) · [Classes, unions, enums](#classes-unions-and-enums) · [Field lists](#field-lists)
* [ID records (IPI)](#id-records-ipi)

## Numeric leaves

A variable-length number, used for sizes, offsets and constant values. Read a `uint16_t`. If it is below `0x8000`, it **is** the value. Otherwise it says what follows:

| Prefix | Name | Following bytes |
|---|---|---|
| 0x8000 | `LF_CHAR` | `int8_t` |
| 0x8001 | `LF_SHORT` | `int16_t` |
| 0x8002 | `LF_USHORT` | `uint16_t` |
| 0x8003 | `LF_LONG` | `int32_t` |
| 0x8004 | `LF_ULONG` | `uint32_t` |
| 0x8005 | `LF_REAL32` | 4-byte float |
| 0x8006 | `LF_REAL64` | 8-byte float |
| 0x8007 | `LF_REAL80` | 10 bytes |
| 0x8008 | `LF_REAL128` | 16 bytes |
| 0x8009 | `LF_QUADWORD` | `int64_t` |
| 0x800A | `LF_UQUADWORD` | `uint64_t` |
| 0x8017 | `LF_OCTWORD` | 16 bytes, signed |
| 0x8018 | `LF_UOCTWORD` | 16 bytes, unsigned |
| 0x801B | `LF_UTF8STRING` | `cstr` |

Rarer prefixes:

| Prefix | Name | Following bytes |
|---|---|---|
| 0x800B | `LF_REAL48` | 6 |
| 0x800C | `LF_COMPLEX32` | 8 (two 4-byte floats: real, imaginary) |
| 0x800D | `LF_COMPLEX64` | 16 |
| 0x800E | `LF_COMPLEX80` | 20 |
| 0x800F | `LF_COMPLEX128` | 32 |
| 0x8010 | `LF_VARSTRING` | `uint16_t` length, then that many bytes |
| 0x8019 | `LF_DECIMAL` | 16 (OLE decimal) |
| 0x801A | `LF_DATE` | 8 (OLE date) |

To write: values `0..0x7FFF` are a bare `uint16_t`; otherwise use the smallest prefix that fits.

## Padding

Bytes `0xF1`–`0xFF` (`LF_PAD1`…) are filler. The low 4 bits say how many bytes remain to the next boundary, including this one. So three bytes of padding are `F3 F2 F1`. Used at the end of records and between field-list members.

No record kind starts with a low byte `>= 0xF0`, so when walking a field list, a byte in that range means "skip `byte & 0x0F` bytes".

## Primitive types

A `TypeIndex` below `0x1000` encodes a built-in type: bits 0–7 are the **kind**, bits 8–11 the **pointer mode**.

| Mode | Meaning |
|---|---|
| 0 | The type itself |
| 1 | 16-bit near pointer to it |
| 2 | 16:16 far pointer |
| 3 | 16:16 huge pointer |
| 4 | 32-bit pointer |
| 5 | 16:32 far pointer |
| 6 | 64-bit pointer |
| 7 | 128-bit pointer |

| Kind | Type | Kind | Type |
|---|---|---|---|
| 0x0000 | none | 0x0003 | `void` |
| 0x0008 | `HRESULT` | 0x0010 | `signed char` |
| 0x0020 | `unsigned char` | 0x0070 | `char` |
| 0x0071 | `wchar_t` | 0x007A | `char16_t` |
| 0x007B | `char32_t` | 0x007C | `char8_t` |
| 0x0068 | `int8_t` | 0x0069 | `uint8_t` |
| 0x0011 | `short` | 0x0021 | `unsigned short` |
| 0x0072 | `int16_t` | 0x0073 | `uint16_t` |
| 0x0012 | `long` | 0x0022 | `unsigned long` |
| 0x0074 | `int` | 0x0075 | `unsigned int` |
| 0x0013 | `long long` | 0x0023 | `unsigned long long` |
| 0x0076 | `int64_t` | 0x0077 | `uint64_t` |
| 0x0030 | `bool` | 0x0031–0x0033 | 16/32/64-bit bool |
| 0x0046 | 16-bit float | 0x0040 | `float` |
| 0x0041 | `double` | 0x0042 | 80-bit float |
| 0x0043 | 128-bit float | 0x0103 | `std::nullptr_t` |
| 0x0014, 0x0078 | 128-bit signed integer | 0x0024, 0x0079 | 128-bit unsigned integer |
| 0x0034 | 128-bit bool | 0x0007 | type not translated |
| 0x0044 | 48-bit float | 0x0045 | 32-bit partial-precision float |
| 0x0050, 0x0051, 0x0052, 0x0053 | complex of 32, 64, 80, 128-bit floats | 0x0054, 0x0055, 0x0056 | complex 48-bit, 32-bit partial-precision, 16-bit |

Example: `void*` on x64 is `0x0603`.

## Simple types

### LF_MODIFIER (0x1001)

| Offset | Type | Field |
|---|---|---|
| 0 | `TypeIndex` | Modified type |
| 4 | `uint16_t` | 1 = const, 2 = volatile, 4 = unaligned |

### LF_POINTER (0x1002)

| Offset | Type | Field |
|---|---|---|
| 0 | `TypeIndex` | Referent type |
| 4 | `uint32_t` | Attributes |
| 8 | `TypeIndex` | Containing class — member pointers only |
| 12 | `uint16_t` | Representation — member pointers only |

If the pointer kind is `0x08` ("based on a type"), the bytes at offset 8 are instead the `TypeIndex` of that type.

| Attribute bits | Meaning |
|---|---|
| 0–4 | [Pointer kind](#pointer-kinds): `0x0A` 32-bit, `0x0C` 64-bit |
| 5–7 | Mode: 0 pointer, 1 `&`, 2 data member pointer, 3 member function pointer, 4 `&&` |
| 8 | flat 32 |
| 9 | volatile |
| 10 | const |
| 11 | unaligned |
| 12 | restrict |
| 13–18 | Size of the pointer in bytes |
| 19 | WinRT smart pointer |
| 20, 21 | `this` pointer of a `&` / `&&` qualified method |

#### Pointer kinds

| Value | Kind | Value | Kind |
|---|---|---|---|
| 0x00 | 16-bit near | 0x07 | based on segment address |
| 0x01 | 16:16 far | 0x08 | based on a type |
| 0x02 | 16:16 huge | 0x09 | based on self |
| 0x03 | based on segment | 0x0A | 32-bit |
| 0x04 | based on value | 0x0B | 16:32 far |
| 0x05 | based on segment value | 0x0C | 64-bit |
| 0x06 | based on address | | |

Representation: 0 unknown; data members: 1 single, 2 multiple, 3 virtual, 4 general; functions: 5 single, 6 multiple, 7 virtual, 8 general.

### LF_ARRAY (0x1503)

| Order | Type | Field |
|---|---|---|
| 1 | `TypeIndex` | Element type |
| 2 | `TypeIndex` | Index type |
| 3 | `numeric` | Total size **in bytes** (not the element count) |
| 4 | `cstr` | Name, usually empty |

### LF_PROCEDURE (0x1008)

| Offset | Type | Field |
|---|---|---|
| 0 | `TypeIndex` | Return type |
| 4 | `uint8_t` | Calling convention |
| 5 | `uint8_t` | Attributes: 1 returns C++ UDT, 2 constructor, 4 constructor with virtual bases |
| 6 | `uint16_t` | Parameter count |
| 8 | `TypeIndex` | `LF_ARGLIST` |

### LF_MFUNCTION (0x1009)

| Offset | Type | Field |
|---|---|---|
| 0 | `TypeIndex` | Return type |
| 4 | `TypeIndex` | Class type |
| 8 | `TypeIndex` | `this` type (0 for static methods) |
| 12 | `uint8_t` | Calling convention |
| 13 | `uint8_t` | Attributes, as above |
| 14 | `uint16_t` | Parameter count |
| 16 | `TypeIndex` | `LF_ARGLIST` |
| 20 | `int32_t` | `this` adjustment |

#### Calling conventions

Values you will meet on x86 and x64: 0x00 `cdecl`, 0x04 `fastcall`, 0x07 `stdcall`, 0x0B `thiscall`, 0x18 `vectorcall`. The full list:

| Value | Name | Value | Name |
|---|---|---|---|
| 0x00 | near C | 0x0D | generic |
| 0x01 | far C | 0x0E | Alpha |
| 0x02 | near Pascal | 0x0F | PowerPC |
| 0x03 | far Pascal | 0x10 | SuperH |
| 0x04 | near fast | 0x11 | ARM |
| 0x05 | far fast | 0x12 | AM33 |
| 0x06 | (skipped) | 0x13 | TriCore |
| 0x07 | near std | 0x14 | SuperH-5 |
| 0x08 | far std | 0x15 | M32R |
| 0x09 | near sys | 0x16 | CLR |
| 0x0A | far sys | 0x17 | always inlined (no convention) |
| 0x0B | this call | 0x18 | near vector |
| 0x0C | MIPS | | |

### LF_ARGLIST (0x1201)

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | count |
| 4 | `TypeIndex[count]` | Argument types. A final 0 means `...` |

### LF_BITFIELD (0x1205)

| Offset | Type | Field |
|---|---|---|
| 0 | `TypeIndex` | Underlying type |
| 4 | `uint8_t` | Width in bits |
| 5 | `uint8_t` | Starting bit position |

### LF_VTSHAPE (0x000A)

| Offset | Type | Field |
|---|---|---|
| 0 | `uint16_t` | Slot count |
| 2 | `uint8_t[ceil(count / 2)]` | One 4-bit descriptor per slot; LLVM puts the first slot in the high nibble. See values below |

Slot descriptor values: 0 near (16-bit), 1 far, 2 thin, 3 offset to the outermost class, 4 pointer to the metaclass descriptor, 5 near 32-bit (the usual value), 6 far 32-bit.

### Less common

| Kind | Payload |
|---|---|
| `LF_LABEL` (0x000E) | `uint16_t` mode |
| `LF_VFTABLE` (0x151D) | `TypeIndex` class, `TypeIndex` overridden table, `uint32_t` vfptr offset, `uint32_t` names length, names as `cstr`s |
| `LF_ALIAS` (0x150A) | `TypeIndex`, `cstr` name |
| `LF_TYPESERVER2` (0x1515) | GUID, `uint32_t` age, `cstr` path of an external PDB holding the types |
| `LF_PRECOMP` (0x1509) | `uint32_t` start index, `uint32_t` count, `uint32_t` signature, `cstr` path |
| `LF_ENDPRECOMP` (0x0014) | `uint32_t` signature |
| `LF_SKIP` (0x1200) | Reserved space. Ignore the payload; no record refers to it |

`LF_TYPESERVER2`, `LF_PRECOMP` and `LF_ENDPRECOMP` appear in object files and are normally resolved by the linker.

## Classes, unions and enums

### LF_CLASS (0x1504), LF_STRUCTURE (0x1505), LF_INTERFACE (0x1519)

| Order | Type | Field |
|---|---|---|
| 1 | `uint16_t` | Member count |
| 2 | `uint16_t` | [Properties](#property-bits) |
| 3 | `TypeIndex` | `LF_FIELDLIST` |
| 4 | `TypeIndex` | Derivation list |
| 5 | `TypeIndex` | `LF_VTSHAPE` |
| 6 | `numeric` | Size in bytes |
| 7 | `cstr` | Name |
| 8 | `cstr` | Unique (decorated) name — only if the "has unique name" bit is set |

`LF_CLASS2` (0x1608), `LF_STRUCTURE2` (0x1609) and `LF_INTERFACE2` (0x160B) follow LLVM's order: `uint32_t` properties, field list, derivation list, vshape, `numeric` member count, `numeric` size, names.

### LF_UNION (0x1506)

Member count, properties, field list, `numeric` size, name, unique name. (`LF_UNION2`, 0x160A: `uint32_t` properties, field list, `numeric` count, `numeric` size, names.)

### LF_ENUM (0x1507)

| Order | Type | Field |
|---|---|---|
| 1 | `uint16_t` | Enumerator count |
| 2 | `uint16_t` | Properties |
| 3 | `TypeIndex` | Underlying integer type |
| 4 | `TypeIndex` | `LF_FIELDLIST` of `LF_ENUMERATE` |
| 5 | `cstr` | Name |
| 6 | `cstr` | Unique name, if flagged |

### Property bits

| Bit | Mask | Meaning |
|---|---|---|
| 0 | 0x0001 | packed |
| 1 | 0x0002 | has constructor or destructor |
| 2 | 0x0004 | has overloaded operator |
| 3 | 0x0008 | is nested |
| 4 | 0x0010 | contains nested type |
| 5 | 0x0020 | has `operator=` |
| 6 | 0x0040 | has conversion operator |
| 7 | 0x0080 | **forward reference** (no members; find the full definition by name) |
| 8 | 0x0100 | scoped (declared inside a function) |
| 9 | 0x0200 | has unique name |
| 10 | 0x0400 | sealed |
| 11–12 | | homogeneous float aggregate (ARM): 0 none, 1 float, 2 double, 3 other |
| 13 | 0x2000 | intrinsic |
| 14–15 | | WinRT kind: 0 none, 1 ref class, 2 value class, 3 interface |

**Forward references.** A pointer usually refers to a forward-reference record, which has field list 0 and size 0. To get the members, look for a record with the same unique name (or name) without bit 7. The TPI hash buckets make that lookup fast.

## Field lists

`LF_FIELDLIST` (0x1203) is a sequence of **member records**. Members have a `uint16_t kind` but **no length**, so you must understand each kind to find the next. Each member is padded to a 4-byte boundary.

A record is limited to `0xFF00` bytes. A long list is split, and each part ends with `LF_INDEX` pointing to the next part. Because references must point backwards, the continuation parts are written **first**; the class refers to the head, which has the highest index.

### Member attributes (`uint16_t`)

| Bits | Meaning |
|---|---|
| 0–1 | Access: 1 private, 2 protected, 3 public |
| 2–4 | Method kind: 0 plain, 1 virtual, 2 static, 3 friend, 4 introducing virtual, 5 pure virtual, 6 pure introducing virtual |
| 5 | pseudo |
| 6 | cannot be inherited |
| 7 | cannot be constructed |
| 8 | compiler generated |
| 9 | sealed |

### Member records

Fields are listed in order after `kind`.

| Kind | Name | Fields |
|---|---|---|
| 0x1400 | `LF_BCLASS` | attr, `TypeIndex` base, `numeric` offset |
| 0x151A | `LF_BINTERFACE` | as `LF_BCLASS` |
| 0x1401 | `LF_VBCLASS` | attr, `TypeIndex` base, `TypeIndex` vbptr type, `numeric` vbptr offset, `numeric` vbtable index |
| 0x1402 | `LF_IVBCLASS` | as `LF_VBCLASS` |
| 0x1404 | `LF_INDEX` | `uint16_t` pad, `TypeIndex` continuation |
| 0x1409 | `LF_VFUNCTAB` | `uint16_t` pad, `TypeIndex` vftable pointer type |
| 0x1502 | `LF_ENUMERATE` | attr, `numeric` value, `cstr` name |
| 0x150D | `LF_MEMBER` | attr, `TypeIndex`, `numeric` offset, `cstr` name |
| 0x150E | `LF_STMEMBER` | attr, `TypeIndex`, `cstr` name |
| 0x150F | `LF_METHOD` | `uint16_t` overload count, `TypeIndex` `LF_METHODLIST`, `cstr` name |
| 0x1510 | `LF_NESTTYPE` | `uint16_t` pad, `TypeIndex`, `cstr` name |
| 0x1511 | `LF_ONEMETHOD` | attr, `TypeIndex`, `int32_t` vftable offset (**only** if method kind is 4 or 6), `cstr` name |

Rare kinds:

| Kind | Name | Fields |
|---|---|---|
| 0x140A | `LF_FRIENDCLS` | `uint16_t` pad, `TypeIndex` |
| 0x140C | `LF_VFUNCOFF` | `uint16_t` pad, `TypeIndex`, `uint32_t` offset |
| 0x150C | `LF_FRIENDFCN` | `uint16_t` pad, `TypeIndex`, `cstr` name |
| 0x1512 | `LF_NESTTYPEEX` | attr, `TypeIndex`, `cstr` name |

### LF_METHODLIST (0x1206)

Repeated to the end of the record:

| Type | Field |
|---|---|
| `uint16_t` | attr |
| `uint16_t` | pad (0) |
| `TypeIndex` | `LF_MFUNCTION` |
| `int32_t` | vftable offset — only if method kind is 4 or 6 |

## ID records (IPI)

| Kind | Name | Fields |
|---|---|---|
| 0x1601 | `LF_FUNC_ID` | `ItemId` scope (0 = global), `TypeIndex` function type, `cstr` name |
| 0x1602 | `LF_MFUNC_ID` | `TypeIndex` class, `TypeIndex` function type, `cstr` name |
| 0x1603 | `LF_BUILDINFO` | **`uint16_t`** count, `ItemId[count]`: directory, compiler, source file, PDB, arguments |
| 0x1604 | `LF_SUBSTR_LIST` | **`uint32_t`** count, `ItemId[count]` |
| 0x1605 | `LF_STRING_ID` | `ItemId` substring list (or 0), `cstr` |
| 0x1606 | `LF_UDT_SRC_LINE` | `TypeIndex` udt, `ItemId` source file string, `uint32_t` line (object files) |
| 0x1607 | `LF_UDT_MOD_SRC_LINE` | `TypeIndex` udt, `NameIndex` source file, `uint32_t` line, `uint16_t` module (PDB files) |

The module number base in `LF_UDT_MOD_SRC_LINE` is **unverified** (believed to be 1-based).

Details of the ID records:

* `ItemId` 0 means "none". Records are found by counting: record number `id - type_index_begin` in the IPI stream (or use the [index offsets](tpi-stream.md#index-offsets)).
* `LF_BUILDINFO` can have fewer than 5 entries, and any entry can be 0 or an empty string. Each refers to an `LF_STRING_ID` or `LF_SUBSTR_LIST`.
* Long strings (usually command lines) are split. The full text of an `LF_STRING_ID` with a substring list is the listed strings joined in order, followed by its own string. The split points have no meaning.
* pdb-rs reports that `LF_FUNC_ID` and `LF_MFUNC_ID` may carry an extra `uint64_t` hash of the decorated name after `name`: it is present if at least 8 bytes remain. Treat those bytes as data, not padding, and preserve them.
