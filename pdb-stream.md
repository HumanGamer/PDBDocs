# PDB Info stream and names

[Home](index.md) · Previous: [MSFZ](msfz.md) · Next: [Hash functions](hashing.md)

## PDB Info stream (stream 1)

The stream is a fixed header, then the named stream map, then a list of feature codes.

### Header

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 4 | `uint32_t` | version. `20000404` (VC70) in all modern files |
| 4 | 4 | `uint32_t` | signature. A timestamp or hash; not used for matching |
| 8 | 4 | `uint32_t` | age. Incremented each time the PDB is rewritten by the linker |
| 12 | 16 | [GUID](overview.md#guid) | Identity of the PDB |

Older version values: 19941610 (VC2), 19950623 (VC4), 19950814 (VC41), 19960307 (VC50), 19970604 (VC98), 19990604 (VC70 deprecated). Later: 20030901 (VC80), 20091201 (VC110), 20140508 (VC140). Versions before VC70 have no GUID.

### Named stream map

Maps names such as `/names` to stream indices. It starts at offset 28:

| Order | Type | Field |
|---|---|---|
| 1 | `uint32_t` | keys_size: length of the next field in bytes |
| 2 | `char[keys_size]` | keys: concatenated `cstr` names |
| 3 | [serialized hash table](#serialized-hash-tables) | key = offset of the name within `keys`; value = stream index |

### Trailer

| Order | Type | Field |
|---|---|---|
| 1 | `uint32_t` | Highest name index in use by the hash table (`niMac`). Write 0 |
| 2 | `uint32_t[]` | Feature codes, to the end of the stream |

| Feature code | Meaning |
|---|---|
| `20091201` | VC110. The file has an IPI stream. Stop reading feature codes |
| `20140508` | VC140. The file has an IPI stream. Write this if you write IPI records |
| `0x4D544F4E` | "NOTM": type records were not merged |
| `0x494E494D` | "MINI": minimal debug info (a "mini PDB" from `/DEBUG:FASTLINK`) |

## Serialized hash tables

The same on-disk hash map is used by the named stream map, the [TPI hash adjuster](tpi-stream.md#hash-adjustment-buffer) and [injected sources](other-streams.md#injected-sources). It is an open-addressed table with linear probing.

| Order | Type | Field |
|---|---|---|
| 1 | `uint32_t` | size: number of entries |
| 2 | `uint32_t` | capacity: number of slots |
| 3 | bit vector | present slots |
| 4 | bit vector | deleted slots (tombstones) |
| 5 | `size` × {`uint32_t` key, value} | One pair per present slot, in ascending slot order |

A **bit vector** is `uint32_t word_count` followed by `word_count` `uint32_t` words. Slot `i` is bit `i % 32` of word `i / 32`. Trailing zero words may be omitted, so treat missing bits as 0.

The value is a `uint32_t` except in injected sources, where it is a 40-byte record.

**Reading:** walk the present bits in order and assign one pair to each. If you only want a dictionary, ignore the slot numbers.

**Looking up:** start at `hash(key) % capacity` and step forward one slot at a time, wrapping around. If the slot is present and its key matches, you found it. If it is neither present nor deleted, the key is not in the table. A deleted slot does not stop the search.

**Deleting:** clear the slot's present bit and set its deleted bit. A slot is never both.

**Writing:** you must place each entry where a lookup will find it:

```csharp
uint slot = hash(key) % capacity;
while (isPresent[slot])
    slot = (slot + 1) % capacity;

// put the entry in this slot
isPresent[slot] = true;
```

For the named stream map, `hash(key)` is [`hashV1`](hashing.md#hashv1) of the name, **truncated to `uint16_t`**, before the `% capacity`.

Keep `size < capacity` so lookups terminate. LLVM's rule is: after inserting, if `size >= capacity * 2 / 3 + 1`, grow to `2 * that limit` and re-insert everything.

A new table with no deletions has a deleted bit vector with `word_count = 0`.

## The `/names` stream

A shared table of strings, mostly source file paths. Other structures refer to a string by its **byte offset** in the string data (a `NameIndex`).

| Offset | Type | Field |
|---|---|---|
| 0 | `uint32_t` | signature = `0xEFFEEFFE` |
| 4 | `uint32_t` | hash_version: 1 ([`hashV1`](hashing.md#hashv1)) or 2 ([`hashV2`](hashing.md#hashv2)) |
| 8 | `uint32_t` | strings_size |
| 12 | `char[strings_size]` | String data. Offset 0 must be the empty string |
| 12 + strings_size | `uint32_t` | bucket_count |
| | `uint32_t[bucket_count]` | Buckets: a `NameIndex`, or 0 for empty |
| | `uint32_t` | name_count: number of non-empty buckets |

No alignment padding is added after the string data.

**To read a name**, take the bytes at `12 + NameIndex` up to the next zero. You never need the hash table just to resolve an index.

**To find a name**, start at `hash % bucket_count` and probe forward until you find it or hit a 0 bucket.

**To write**, deduplicate the strings, then for each non-empty string `name` at offset `offset`:

```csharp
uint i = hash(name) % bucketCount;
while (buckets[i] != 0)
    i = (i + 1) % bucketCount;
buckets[i] = offset;
```

`bucket_count` must be larger than the number of names. LLVM grows it as names are added (`if count * 3 / 4 < n: count = count * 3 / 2 + 1`); anything that keeps the load under about 75% works.

Appending new strings keeps every existing `NameIndex` valid. Never reorder or remove strings unless you also rewrite every reference to them.
