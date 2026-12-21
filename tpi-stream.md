# TPI and IPI streams

[Home](index.md) · Previous: [Hash functions](hashing.md) · Next: [Type and ID records](type-records.md)

Stream 2 (**TPI**) stores types. Stream 4 (**IPI**) stores IDs: function identities, strings and build information. Both have exactly the same layout: a header followed by [records](type-records.md).

## Header (56 bytes)

| Offset | Size | Type | Field | Meaning |
|---|---|---|---|---|
| 0 | 4 | `uint32_t` | version | `20040203` (V80) |
| 4 | 4 | `uint32_t` | header_size | 56 |
| 8 | 4 | `uint32_t` | type_index_begin | Index of the first record, normally `0x1000` |
| 12 | 4 | `uint32_t` | type_index_end | One past the last index |
| 16 | 4 | `uint32_t` | type_record_bytes | Size of the record data after the header |
| 20 | 2 | `StreamIndex` | hash_stream | See [hash stream](#hash-stream). `0xFFFF` if none |
| 22 | 2 | `StreamIndex` | hash_aux_stream | Normally `0xFFFF` |
| 24 | 4 | `uint32_t` | hash_key_size | 4 |
| 28 | 4 | `uint32_t` | num_hash_buckets | `0x1000` to `0x40000`; usually `0x3FFFF` |
| 32 | 4 | `int32_t` | hash_values_offset | Offset in the hash stream |
| 36 | 4 | `uint32_t` | hash_values_length | Bytes |
| 40 | 4 | `int32_t` | index_offsets_offset | Offset in the hash stream |
| 44 | 4 | `uint32_t` | index_offsets_length | Bytes |
| 48 | 4 | `int32_t` | hash_adjust_offset | Offset in the hash stream |
| 52 | 4 | `uint32_t` | hash_adjust_length | Bytes |

Other version values: 19950410 (V40), 19951122 (V41), 19961031 (V50), 19990903 (V70).

## Records

Records are packed back to back. Each begins with:

| Offset | Type | Field |
|---|---|---|
| 0 | `uint16_t` | length: bytes that follow this field |
| 2 | `uint16_t` | kind (`LF_*`) |
| 4 | | Payload |

Records have no stored index. The first is `type_index_begin`, the next is one higher, and so on. So the count is `type_index_end - type_index_begin`.

Each record's total size (`length + 2`) should be a multiple of 4; pad the payload with [`LF_PAD` bytes](type-records.md#padding).

A record may only refer to types **earlier** in the same stream. Cycles (a struct containing a pointer to itself) are broken with forward-reference records.

For IPI, record fields that hold a `TypeIndex` refer to TPI, and fields that hold an `ItemId` refer to IPI.

## Indices below 0x1000

A `TypeIndex` less than `type_index_begin` is a [primitive type](type-records.md#primitive-types) and has no record. Index 0 means "no type".

## Hash stream

A separate stream holding three arrays, located by the offset/length pairs in the header. It exists to speed up lookups; a reader can ignore it. **A writer should produce it**, because debuggers use it to resolve forward references.

### Hash values

One `uint32_t` per record, in record order, holding `hash(record) % num_hash_buckets`. Which hash depends on the record:

| Record | Hash |
|---|---|
| `LF_CLASS`, `LF_STRUCTURE`, `LF_INTERFACE`, `LF_UNION`, `LF_ENUM` | See below |
| `LF_ALIAS` | hashV1 of the name |
| `LF_UDT_SRC_LINE`, `LF_UDT_MOD_SRC_LINE` | hashV1 of the 4 bytes of the `udt` type index |
| Everything else | [CRC](hashing.md#crc-32-jamcrc-initial-value-0) of the whole record, **including** the length and kind fields |

For classes, structs, interfaces, unions and enums, using the property bits:

```
fwd_ref = props & 0x0080
scoped  = props & 0x0100
unique  = props & 0x0200
anon    = unique and name is "<unnamed-tag>" or "__unnamed",
          or ends with "::<unnamed-tag>" or "::__unnamed"

if   not fwd_ref and not scoped and not anon:  hashV1(name)
elif not fwd_ref and unique and not anon:      hashV1(unique_name)
else:                                          CRC of the whole record
```

### Index offsets

A sparse index for fast random access. Array of:

| Offset | Type | Field |
|---|---|---|
| 0 | `TypeIndex` | type_index |
| 4 | `uint32_t` | Offset of that record from the start of the record data (not the stream) |

Entries are in ascending order. Include one for the first record, then one roughly every 8 KiB of record data. To find type `T`, binary-search for the last entry at or before `T`, then walk forward.

### Hash adjustment buffer

A [serialized hash table](pdb-stream.md#serialized-hash-tables) from the `/names` offset of a type name to the `TypeIndex` that should be found first among several records with that name. The incremental linker uses it. A new PDB can leave it empty (length 0).

## Editing types

* **Appending** records is safe: existing indices do not move. Update `type_index_end`, `type_record_bytes`, the hash values and the index offsets.
* **Changing a record in place** is safe for references, but update its hash and every later index offset if the size changed.
* **Removing or reordering** records renumbers everything. You must rewrite every `TypeIndex` in TPI, IPI, the symbol record stream and all module streams. Prefer leaving unused records in place.
