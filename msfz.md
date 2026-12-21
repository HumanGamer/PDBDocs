# MSFZ container

[Home](index.md) · Previous: [MSF](msf.md) · Next: [PDB Info stream](pdb-stream.md)

MSFZ is a newer, compressed replacement for [MSF](msf.md). It holds the same numbered streams, so everything above the container layer is unchanged. It is designed for archiving and symbol servers: it is **not editable in place**. To edit one, convert it to MSF.

This page follows the pdb-rs description and source; it was not tested against a file here.

## Header (80 bytes)

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 32 | `char[32]` | signature: `"Microsoft MSFZ Container\r\n\x1aALD\0\0"` |
| 32 | 8 | `uint64_t` | version (0) |
| 40 | 8 | `uint64_t` | stream_dir_offset (file offset) |
| 48 | 8 | `uint64_t` | chunk_table_offset (file offset) |
| 56 | 4 | `uint32_t` | num_streams |
| 60 | 4 | `uint32_t` | stream_dir_compression |
| 64 | 4 | `uint32_t` | stream_dir_size_compressed |
| 68 | 4 | `uint32_t` | stream_dir_size_uncompressed |
| 72 | 4 | `uint32_t` | num_chunks |
| 76 | 4 | `uint32_t` | chunk_table_size (bytes, `num_chunks * 20`) |

Compression codes: `0` none, `1` Zstandard, `2` Deflate.

## Stream directory

After decompression, the directory has one entry per stream, in stream order. Each entry is either:

* the single value `uint32_t 0xFFFFFFFF`: a nil stream; or
* zero or more **fragments**, followed by the terminator `uint32_t 0`.

| Offset | Type | Fragment field |
|---|---|---|
| 0 | `uint32_t` | size (never 0) |
| 4 | `uint64_t` | location |

The stream is the concatenation of its fragments. `location` is encoded as:

| Bit 63 | Bits 62–32 | Bits 31–0 | Meaning |
|---|---|---|---|
| 0 | file offset (bits 47–32) | file offset | Uncompressed bytes at this file offset (48-bit) |
| 1 | first chunk index | offset in chunk | Data inside the decompressed chunk; may continue into following chunks |

## Chunk table

`num_chunks` entries of 20 bytes each:

| Offset | Type | Field |
|---|---|---|
| 0 | `uint64_t` | file_offset |
| 8 | `uint32_t` | compression |
| 12 | `uint32_t` | compressed_size |
| 16 | `uint32_t` | uncompressed_size |
