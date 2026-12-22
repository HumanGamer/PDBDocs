# Global and public symbols

[Home](index.md) · Previous: [Symbol records](symbols.md) · Next: [Other streams](other-streams.md)

Three streams work together. Their indices are in the [DBI header](dbi-stream.md#header-64-bytes).

| Stream | Contents |
|---|---|
| Symbol record stream | The actual records |
| Global symbol stream (GSI) | A name hash table pointing at global records |
| Public symbol stream (PSI) | A name hash table **and** an address-sorted table pointing at `S_PUB32` records |

## Symbol record stream

Just [symbol records](symbols.md) back to back, with no header or signature. It holds both kinds, in any order (LLVM writes publics first).

| Indexed by | Record kinds |
|---|---|
| PSI | `S_PUB32` |
| GSI | `S_GDATA32`, `S_LDATA32`, `S_GTHREAD32`, `S_LTHREAD32`, `S_GMANDATA`, `S_UDT`, `S_CONSTANT`, `S_PROCREF`, `S_LPROCREF`, `S_DATAREF`, `S_ANNOTATIONREF`, `S_TOKENREF` |

The stream's size is a multiple of 4. Name lookups through the hash tables ignore ASCII case, because `hashV1` does.

`S_ANNOTATIONREF` uses the same layout as the other references, with an empty name.

Publics carry decorated (mangled) names and only an address. Globals carry source names and types. A stripped PDB keeps the publics only.

LLVM stores identical `S_UDT` and `S_CONSTANT` records once.

## References to module symbols

Functions are not copied into the symbol record stream. A small reference points into the module stream instead.

`S_PROCREF` (0x1125), `S_DATAREF` (0x1126), `S_LPROCREF` (0x1127):

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | name checksum (write 0) |
| 4 | `uint32_t` | offset of the record in the [module stream](module-stream.md#layout) |
| 8 | `uint16_t` | module number, **1-based** (module index + 1) |
| 10 | `cstr` | name |

## Hash table format

The GSI stream is exactly this. The PSI stream embeds it.

| Order | Size | Type | Field |
|---|---|---|---|
| 1 | 4 | `uint32_t` | `0xFFFFFFFF` |
| 2 | 4 | `uint32_t` | version `0xF12F091A` |
| 3 | 4 | `uint32_t` | hash_records_size in bytes |
| 4 | 4 | `uint32_t` | buckets_size in bytes (bitmap plus offsets) |
| 5 | hash_records_size | {`uint32_t` offset, `uint32_t` refcount}[] | Hash records |
| 6 | 516 | `uint32_t[129]` | Bitmap of non-empty buckets |
| 7 | 4 × (bits set) | `uint32_t[]` | Start of each non-empty bucket |

Details that are easy to get wrong:

* A hash record's `offset` is the symbol's offset in the symbol record stream **plus 1**. `refcount` is 1.
* There are **4096** buckets: `bucket = HashV1(name) % 4096`. The bitmap has 4097 bits, rounded up to 129 words. Bit `b` is bit `b % 32` of word `b / 32`.
* Bucket start values are **not** byte offsets and not record indices: they are `record_index * 12` (12 being the size of the record in the original implementation's memory, not on disk).
* A bucket runs until the next non-empty bucket's start, or the end of the records.

"Mini PDBs" (the `MINI` [feature](pdb-stream.md#trailer)) use `0x3FFFF` buckets, with a correspondingly larger bitmap.

### Looking up a name

```csharp
// bitmap (uint[129]), starts and records are the three arrays of the hash table.
// symbolName(offset) returns the name of the record at that offset.
uint b = HashV1(Encoding.UTF8.GetBytes(name)) % 4096;

if (((bitmap[b / 32] >> (int)(b % 32)) & 1) != 0)
{
    // rank = number of set bits below bit b; numSet = number of set bits in total
    int rank = 0, numSet = 0;
    for (int i = 0; i < 4097; i++)
    {
        if (((bitmap[i / 32] >> (i % 32)) & 1) != 0)
        {
            if (i < b)
                rank++;
            numSet++;
        }
    }

    int first = (int)(starts[rank] / 12);
    int last  = (rank + 1 < numSet) ? (int)(starts[rank + 1] / 12) : records.Length;

    for (int i = first; i < last; i++)
    {
        uint symOffset = records[i].Offset - 1;    // offset in the symbol record stream
        if (symbolName(symOffset) == name)
        {
            // found
        }
    }
}
```

Several records can have the same name, so keep scanning if you want all of them.

### Writing

1. Put each symbol in its bucket.
2. Within a bucket, sort by name: shorter names first; for equal lengths, compare case-insensitively if both are ASCII, otherwise bytewise; break ties by symbol offset. Microsoft's lookup stops early based on this order.
3. Emit records bucket by bucket, then the bitmap and the start values.

Where the name is within a record:

| Record | Name offset from the record start |
|---|---|
| `S_PUB32`, data, thread data, `*REF` | 14 |
| `S_UDT` | 8 |
| `S_CONSTANT` | 8 + size of the numeric leaf |

## Public symbol stream (PSI)

| Order | Size | Type | Field |
|---|---|---|---|
| 1 | 4 | `uint32_t` | sym_hash_size |
| 2 | 4 | `uint32_t` | address_map_size |
| 3 | 4 | `uint32_t` | num_thunks |
| 4 | 4 | `uint32_t` | size_of_thunk |
| 5 | 2 | `uint16_t` | thunk table section |
| 6 | 2 | | padding |
| 7 | 4 | `uint32_t` | thunk table offset |
| 8 | 4 | `uint32_t` | num_sections |
| 9 | sym_hash_size | | [Hash table](#hash-table-format) over the `S_PUB32` records |
| 10 | address_map_size | `uint32_t[]` | Address map |
| 11 | 4 × num_thunks | `uint32_t[]` | Thunk map (incremental linking) |
| 12 | 8 × num_sections | {`uint32_t` offset, `uint16_t` section, `uint16_t` pad}[] | Section map for thunks |

The header is 28 bytes. A normal (non-incremental) PDB sets fields 3–8 to zero.

The **address map** holds the symbol record stream offset of each public (**without** the +1), sorted by (section, offset, name). Binary-search it to turn an address into a name.

## Editing globals and publics

Any change that moves records in the symbol record stream invalidates offsets in both hash tables, the address map and every module's global refs. The simplest robust approach is to **regenerate** the three streams together from your list of symbols.
