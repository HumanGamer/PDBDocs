# Hash functions

[Home](index.md) · Previous: [PDB Info stream](pdb-stream.md) · Next: [TPI and IPI](tpi-stream.md)

The format uses three hashes. All arithmetic is on `uint32_t` and wraps. Input is raw bytes, without the terminating zero.

| Hash | Used by |
|---|---|
| hashV1 | Named stream map, `/names` version 1, GSI and PSI buckets, TPI buckets for named types |
| hashV2 | `/names` version 2 |
| CRC-32 (JamCRC) | TPI and IPI buckets for all other records |

## hashV1

```c
uint32_t hashV1(const uint8_t *data, size_t len)
{
    uint32_t h = 0;
    size_t i = 0;

    for (; len - i >= 4; i += 4)            // whole little-endian uint32_t values
        h ^= (uint32_t)data[i]
           | (uint32_t)data[i + 1] << 8
           | (uint32_t)data[i + 2] << 16
           | (uint32_t)data[i + 3] << 24;

    if (len - i >= 2) {                     // then one uint16_t, if there is one
        h ^= (uint32_t)data[i] | (uint32_t)data[i + 1] << 8;
        i += 2;
    }
    if (len - i == 1)                       // then one last byte
        h ^= data[i];

    h |= 0x20202020;                        // makes the hash mostly case-insensitive
    h ^= h >> 11;
    h ^= h >> 16;
    return h;
}
```

Apply `% bucket_count` to the result.

## hashV2

```c
uint32_t hashV2(const uint8_t *data, size_t len)
{
    uint32_t h = 0xb170a1bf;
    size_t i = 0;

    for (; len - i >= 4; i += 4) {          // whole little-endian uint32_t values
        h += (uint32_t)data[i]
           | (uint32_t)data[i + 1] << 8
           | (uint32_t)data[i + 2] << 16
           | (uint32_t)data[i + 3] << 24;
        h += h << 10;
        h ^= h >> 6;
    }
    for (; i < len; i++) {                  // remaining bytes, one at a time
        h += data[i];
        h += h << 10;
        h ^= h >> 6;
    }
    return h * 1664525u + 1013904223u;
}
```

## CRC-32 (JamCRC, initial value 0)

The usual reflected CRC-32 with polynomial `0xEDB88320`, but with **initial value 0 and no final XOR**.

```c
uint32_t jamcrc(const uint8_t *data, size_t len)
{
    uint32_t c = 0;                         // initial value 0
    for (size_t i = 0; i < len; i++) {
        c ^= data[i];
        for (int bit = 0; bit < 8; bit++)
            c = (c & 1) ? (c >> 1) ^ 0xEDB88320u : c >> 1;
    }
    return c;                               // no final XOR
}
```

If you already use zlib, this is `crc32(0xFFFFFFFF, data, len) ^ 0xFFFFFFFF`.
