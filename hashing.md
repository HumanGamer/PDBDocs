# Hash functions

[Home](index.md) · Previous: [PDB Info stream](pdb-stream.md) · Next: [TPI and IPI](tpi-stream.md)

The format uses three hashes. All arithmetic is on 32-bit unsigned integers (`uint`) and wraps, which is C#'s default (`unchecked`). Input is raw bytes, without the terminating zero; for a string, pass `Encoding.UTF8.GetBytes(name)`.

The examples use `BinaryPrimitives` from `System.Buffers.Binary`, which reads little-endian values straight out of a byte span.

| Hash | Used by |
|---|---|
| hashV1 | Named stream map, `/names` version 1, GSI and PSI buckets, TPI buckets for named types |
| hashV2 | `/names` version 2 |
| CRC-32 (JamCRC) | TPI and IPI buckets for all other records |

## hashV1

```csharp
static uint HashV1(ReadOnlySpan<byte> data)
{
    uint h = 0;
    int i = 0;

    for (; data.Length - i >= 4; i += 4)        // whole little-endian uint32_t values
        h ^= BinaryPrimitives.ReadUInt32LittleEndian(data.Slice(i));

    if (data.Length - i >= 2)                   // then one uint16_t, if there is one
    {
        h ^= BinaryPrimitives.ReadUInt16LittleEndian(data.Slice(i));
        i += 2;
    }
    if (data.Length - i == 1)                   // then one last byte
        h ^= data[i];

    h |= 0x20202020;                            // makes the hash mostly case-insensitive
    h ^= h >> 11;
    h ^= h >> 16;
    return h;
}
```

Apply `% bucket_count` to the result.

## hashV2

```csharp
static uint HashV2(ReadOnlySpan<byte> data)
{
    uint h = 0xb170a1bf;
    int i = 0;

    for (; data.Length - i >= 4; i += 4)        // whole little-endian uint32_t values
    {
        h += BinaryPrimitives.ReadUInt32LittleEndian(data.Slice(i));
        h += h << 10;
        h ^= h >> 6;
    }
    for (; i < data.Length; i++)                // remaining bytes, one at a time
    {
        h += data[i];
        h += h << 10;
        h ^= h >> 6;
    }
    return h * 1664525u + 1013904223u;
}
```

## CRC-32 (JamCRC, initial value 0)

The usual reflected CRC-32 with polynomial `0xEDB88320`, but with **initial value 0 and no final XOR**.

```csharp
static uint JamCrc(ReadOnlySpan<byte> data)
{
    uint c = 0;                                 // initial value 0
    foreach (byte b in data)
    {
        c ^= b;
        for (int bit = 0; bit < 8; bit++)
            c = (c & 1) != 0 ? (c >> 1) ^ 0xEDB88320u : c >> 1;
    }
    return c;                                   // no final XOR
}
```

If you already use zlib, this is `crc32(0xFFFFFFFF, data, len) ^ 0xFFFFFFFF`.
