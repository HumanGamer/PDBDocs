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

| Bit 63 | Bits 62–48 | Bits 47–32 | Bits 31–0 | Meaning |
|---|---|---|---|---|
| 0 | reserved (0) | file offset, high part | file offset, low part | Uncompressed bytes at this 48-bit file offset |
| 1 | chunk index, high part | chunk index, low part | offset in chunk | Data inside the decompressed chunk; may continue into following chunks |

For compressed fragments the chunk index is the 31 bits 32–62, and the offset is measured in the decompressed data. The fragment record is 12 bytes, so `location` is not 8-byte aligned.

The directory does not store stream sizes: add up the fragment sizes. A stream can be larger than 4 GiB by using several fragments.

### Example

```
00 00 00 00                                          stream 0: no fragments, size 0
A0 01 00 00  50 00 00 00 00 00 00 00  00 00 00 00    stream 1: 0x1A0 bytes, uncompressed, at file offset 0x50
FF FF FF FF                                          stream 2: nil
```

## Chunk table

`num_chunks` entries of 20 bytes each:

| Offset | Type | Field |
|---|---|---|
| 0 | `uint64_t` | file_offset |
| 8 | `uint32_t` | compression |
| 12 | `uint32_t` | compressed_size |
| 16 | `uint32_t` | uncompressed_size |

The chunk table itself is never compressed. Each entry is 20 bytes with no padding.

## Chunks

A **chunk** is a block of compressed bytes. One chunk can hold data from several streams, and one stream can span several chunks. Think of all the decompressed chunks, in chunk table order, as one long byte array: a compressed fragment starts at `offset in chunk` inside chunk `first chunk` and runs on from there. So the order of the chunk table matters, but where each chunk is stored in the file does not.

## Reading a stream

1. Walk the stream's fragments, adding up sizes, until you reach the one containing the offset you want.
2. Uncompressed fragment: read straight from the file.
3. Compressed fragment: decompress the first chunk, skip `offset in chunk` bytes, and continue into the following chunks as needed. Cache decompressed chunks.

## Opening a file safely

* Check the signature and that `version` is 0.
* Check that the compression codes are ones you support. pdb-rs defines code 2 (Deflate) but says only Zstandard is currently supported, so write Zstandard.
* Check `chunk_table_size == num_chunks * 20`, and that the directory and chunk table lie inside the file.
* Every chunk has a non-zero compressed and uncompressed size, and lies inside the file.
* Every uncompressed fragment lies inside the file, and every compressed fragment inside the decompressed data of the chunks.
* The header, directory, chunk table, chunks and uncompressed fragments do not overlap.

## Writing

`num_streams` is at least 1. The header is at offset 0; everything else can go anywhere and in any order, as long as the offsets are right. Unused gaps are allowed (zero them). The usual file extension is still `.pdb`; pdb-rs suggests `.pdz` when the two formats need to be told apart.
