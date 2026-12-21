# MSF container

[Home](index.md) · Previous: [Overview](overview.md) · Next: [MSFZ](msfz.md)

MSF ("Multi-Stream File") is a small file system. The file is an array of fixed-size **pages** (LLVM calls them "blocks"). A **stream** is a list of page numbers plus a byte length. A stream's pages can be anywhere in the file and in any order.

## Superblock

Starts at file offset 0.

| Offset | Size | Type | Field | Meaning |
|---|---|---|---|---|
| 0x00 | 32 | `char[32]` | magic | `"Microsoft C/C++ MSF 7.00\r\n"`, then `1A 44 53 00 00 00` |
| 0x20 | 4 | `uint32_t` | page_size | Power of two, 512 to 32768. Usually 4096 |
| 0x24 | 4 | `uint32_t` | active_fpm | 1 or 2: which [free page map](#free-page-map) is current |
| 0x28 | 4 | `uint32_t` | num_pages | File size is `num_pages * page_size` |
| 0x2C | 4 | `uint32_t` | stream_dir_size | Size of the stream directory in bytes |
| 0x30 | 4 | `uint32_t` | unknown | Ignore when reading, write 0 |
| 0x34 | 4·M | `uint32_t[M]` | page_map | Page numbers of the pages that list the directory's pages |

With:

```
num_dir_pages = ceil(stream_dir_size / page_size)
M             = ceil(num_dir_pages * 4 / page_size)     // almost always 1
```

LLVM only supports `M = 1` (it calls the single value `BlockMapAddr`). Writers should stay within that: at 4096-byte pages one page map page covers a 4 MiB directory.

A reader should reject the file if the magic is wrong, `page_size` is invalid, `active_fpm` is not 1 or 2, or any page number is `>= num_pages`.

## Finding the stream directory

There are two levels of indirection:

```
superblock.page_map[] ──► page map page(s): uint32_t[] ──► directory pages: the directory bytes
```

1. Read the `M` page numbers at offset 0x34.
2. Concatenate those pages and read the first `num_dir_pages` values as `uint32_t`.
3. Concatenate the pages they name and keep the first `stream_dir_size` bytes.

## Stream directory

| Order | Type | Field |
|---|---|---|
| 1 | `uint32_t` | num_streams |
| 2 | `uint32_t[num_streams]` | stream_size, in bytes. `0xFFFFFFFF` = nil stream (does not exist) |
| 3 | `uint32_t[]` | Page numbers of stream 0, then stream 1, and so on |

Stream `i` owns `ceil(stream_size[i] / page_size)` page numbers. A nil stream or an empty stream owns none. A nil stream and a zero-length stream are different things.

### Reading a stream

```
read_stream(i):
    if stream_size[i] == 0xFFFFFFFF: return "no such stream"
    out = empty
    for p in stream_pages[i]:
        out += file[p * page_size : (p + 1) * page_size]
    return out[0 : stream_size[i]]
```

Records may straddle page boundaries. The simplest reader loads each stream into one contiguous buffer and parses that.

## Page allocation

| Page | Use |
|---|---|
| 0 | Superblock |
| `k * page_size + 1` | Free page map 1, for every `k >= 0` |
| `k * page_size + 2` | Free page map 2, for every `k >= 0` |
| anything else | Stream data, directory, page map |

The two FPM pages repeat every `page_size` pages (pages 1, 2, 4097, 4098, 8193, ... at 4096). **Never** put other data in them, even ones whose bits are not needed.

## Free page map

A bitmap with one bit per page: **1 = free, 0 = in use**. Page `p` is bit `p % 8` (bit 0 is least significant) of byte `p / 8`.

There are two copies so that a commit can be atomic. `active_fpm` selects the current one. The bitmap is split across that copy's pages in order:

```
byte b of the bitmap is in page  active_fpm + (b / page_size) * page_size
                      at offset  b % page_size
```

One FPM page describes `8 * page_size` pages but there is an FPM page every `page_size` pages, so only the first eighth of them carry meaningful data. This is a historical quirk that you must reproduce.

Set bits at and beyond `num_pages` to 1. A reader does not need the FPM at all; only writers do.

## Writing an MSF file

For a tool that rewrites the whole file (the simplest and safest approach):

1. Choose `page_size` (4096).
2. Allocate pages from 3 upward, skipping every page where `p % page_size` is 1 or 2.
3. Write each stream's bytes into its pages, zero-filling the tail of the last page.
4. Build the directory, allocate pages for it and write it.
5. Allocate one page map page and write the directory's page numbers into it.
6. Write the superblock with `active_fpm = 2` (or 1), `num_pages` = highest used page + 1, padded so that both FPM pages of the last interval exist.
7. Write the FPM: all bits 1, then clear the bit of every page you used, including page 0, both FPM pages of each interval, the directory pages and the page map page. Fill the unused FPM copy with `0xFF`.

Check the result: file length equals `num_pages * page_size`, and no page is referenced twice.

### Size limits

LLVM limits file size by page size:

| page_size | Approximate maximum file size |
|---|---|
| 4096 or less | 4 GiB |
| 8192 | 8 GiB |
| 16384 | 12 GiB (LLVM's computed value) |
| 32768 | 16 GiB (LLVM's computed value) |

Stream sizes are `uint32_t`, so one stream cannot exceed 4 GiB.

### Updating in place (two-phase commit)

This is how Microsoft's tools modify a PDB without risking corruption. You only need it if rewriting the file is too slow.

1. Never overwrite a page that the current directory or current FPM refers to.
2. Write changed stream data, a new directory and a new page map into free pages.
3. Write the new free page map into the **inactive** FPM.
4. Flush to disk.
5. Rewrite the superblock with the new values and `active_fpm` flipped. This single write is the commit.

Pages that were only used by the old version become free in the new FPM.

## Small MSF 2.00

The pre-1999 format. Few tools still need it.

| Offset | Size | Type | Field |
|---|---|---|---|
| 0x00 | 44 | `char[44]` | `"Microsoft C/C++ program database 2.00\r\n\x1aJG\0\0"` |
| 0x2C | 4 | `uint32_t` | page_size |
| 0x30 | 2 | `uint16_t` | active_fpm |
| 0x32 | 2 | `uint16_t` | num_pages |
| 0x34 | 4 | `uint32_t` | stream_dir_size |
| 0x38 | 4 | `uint32_t` | Unused (a saved pointer) |
| 0x3C | var | `uint16_t[]` | Directory page numbers (no page map level) |

Its directory is: `uint16_t num_streams`, `uint16_t` padding, `num_streams` entries of {`uint32_t size`, `uint32_t` unused}, then `uint16_t` page numbers.
