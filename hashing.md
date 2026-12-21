# Hash functions

[Home](index.md) · Previous: [PDB Info stream](pdb-stream.md) · Next: [TPI and IPI](tpi-stream.md)

The format uses three hashes. All arithmetic is on `uint32_t` and wraps. Input is raw bytes, without the terminating zero.

| Hash | Used by |
|---|---|
| hashV1 | Named stream map, `/names` version 1, GSI and PSI buckets, TPI buckets for named types |
| hashV2 | `/names` version 2 |
| CRC-32 (JamCRC) | TPI and IPI buckets for all other records |

## hashV1

```
hashV1(bytes):
    h = 0
    n = len(bytes)
    i = 0
    while n - i >= 4:
        h ^= little_endian_uint32(bytes, i);  i += 4
    if n - i >= 2:
        h ^= little_endian_uint16(bytes, i);  i += 2
    if n - i == 1:
        h ^= bytes[i]                          // as unsigned
    h |= 0x20202020                            // makes the hash mostly case-insensitive
    h ^= h >> 11
    h ^= h >> 16
    return h
```

Apply `% bucket_count` to the result.

## hashV2

```
hashV2(bytes):
    h = 0xb170a1bf
    for each complete 4-byte group, as little-endian uint32 v:
        h += v;  h += h << 10;  h ^= h >> 6
    for each remaining byte v (unsigned):
        h += v;  h += h << 10;  h ^= h >> 6
    return h * 1664525 + 1013904223
```

## CRC-32 (JamCRC, initial value 0)

The usual reflected CRC-32 with polynomial `0xEDB88320`, but with **initial value 0 and no final XOR**.

```
crc(bytes):
    c = 0
    for b in bytes:
        c ^= b
        repeat 8 times:
            c = (c >> 1) ^ (0xEDB88320 if c & 1 else 0)
    return c
```

If your library offers only standard CRC-32 as `crc32(data, running_value)` with zlib semantics, this is `crc32(data, 0xFFFFFFFF) ^ 0xFFFFFFFF`.
