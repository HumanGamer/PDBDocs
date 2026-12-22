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
| 0x34 | 4 (or more) | `uint32_t[]` | page_map | Page number of the page map page. See [Finding the stream directory](#finding-the-stream-directory) |

`page_map` has one entry in practically every PDB. LLVM supports only one (it calls it `BlockMapAddr`), and writers should stay within that: at 4096-byte pages one page map page covers a 4 MiB directory.

A reader should reject the file if the magic is wrong, `page_size` is invalid, `active_fpm` is not 1 or 2, or any page number is `>= num_pages`.

## Finding the stream directory

The **stream directory** is the table of contents of the file: it says how many streams there are, how big each one is, and which pages hold it. You need it before you can read anything else.

The catch is that the directory is itself scattered across pages, like a stream. So something has to say which pages hold the directory. That list of page numbers is *also* stored in a page, and the superblock says where that page is.

So there are three things to follow:

| Name | What it contains | How you find it |
|---|---|---|
| **Page map page** | A list of page numbers: the pages that hold the directory | Its page number is in the superblock, at offset 0x34 |
| **Directory pages** | The bytes of the stream directory | Their page numbers are in the page map page |
| **Stream directory** | The directory pages' bytes, joined together | |

A **page number** is just an index into the file. Page `p` starts at file offset `p * page_size`.

```
superblock                page map page              directory pages
offset 0x34: page number ──► page number ──────────► first part of the directory
                             page number ──────────► second part of the directory
                             ...
```

### Step by step

The code on this page assumes the whole PDB has been read into memory as `const uint8_t *file`, and uses this helper to read a little-endian number:

```c
uint32_t read_u32(const uint8_t *p)
{
    return (uint32_t)p[0]
         | (uint32_t)p[1] << 8
         | (uint32_t)p[2] << 16
         | (uint32_t)p[3] << 24;
}
```

First work out how many pages the directory occupies (both divisions round **up**, which is what adding `page_size - 1` does):

```c
uint32_t num_dir_pages      = (stream_dir_size + page_size - 1) / page_size;
uint32_t num_page_map_pages = (num_dir_pages * 4 + page_size - 1) / page_size;  // * 4: each page number is a uint32_t
```

`num_page_map_pages` is 1 for practically every PDB.

**Step 1: find the page map page.** Read a `uint32_t` at file offset 0x34. It is a page number. (If `num_page_map_pages` is more than 1, read that many consecutive `uint32_t` values.)

**Step 2: read the list of directory pages.** Go to file offset `page_number * page_size`. Read `num_dir_pages` values of type `uint32_t` from there. These are the page numbers of the directory. Ignore the rest of the page.

**Step 3: assemble the directory.** For each of those page numbers, in the order listed, read the whole page and append it to a buffer. Then cut the buffer to `stream_dir_size` bytes, because the last page is usually only partly used. The buffer now holds the [stream directory](#stream-directory).

```c
// Returns the stream directory (stream_dir_size bytes). The caller frees it.
uint8_t *read_directory(const uint8_t *file)
{
    uint32_t page_size       = read_u32(file + 0x20);
    uint32_t stream_dir_size = read_u32(file + 0x2C);
    uint32_t num_dir_pages   = (stream_dir_size + page_size - 1) / page_size;

    // Room for whole pages. Only the first stream_dir_size bytes are meaningful.
    uint8_t *directory = malloc((size_t)num_dir_pages * page_size);

    uint32_t per_page = page_size / 4;   // page numbers that fit in one page

    for (uint32_t i = 0; i < num_dir_pages; i++) {
        // Step 1: which page map page holds entry i?  (Almost always the first.)
        uint32_t page_map_page = read_u32(file + 0x34 + 4 * (i / per_page));

        // Step 2: read the i-th directory page number from it.
        const uint8_t *page_map = file + (size_t)page_map_page * page_size;
        uint32_t dir_page = read_u32(page_map + 4 * (i % per_page));

        // Step 3: append that directory page to the buffer.
        memcpy(directory + (size_t)i * page_size,
               file + (size_t)dir_page * page_size,
               page_size);
    }
    return directory;
}
```

### Worked example

These values are from a real 72 KiB PDB. The superblock says:

| Field | File offset | Bytes in the file | Value |
|---|---|---|---|
| page_size | 0x20 | `00 10 00 00` | 4096 |
| stream_dir_size | 0x2C | `74 00 00 00` | 116 |
| page_map[0] | 0x34 | `03 00 00 00` | 3 |

So `num_dir_pages = (116 + 4095) / 4096 = 1` and `num_page_map_pages = (1 * 4 + 4095) / 4096 = 1`.

1. **Page map page:** the value at 0x34 is 3, so it is page 3, at file offset `3 * 4096 = 0x3000`.
2. **Directory pages:** there is only one to read. The bytes at 0x3000 are `11 00 00 00`, which is 17.
3. **Directory:** page 17 is at file offset `17 * 4096 = 0x11000`. The 116 bytes starting there are the stream directory. Its first four bytes are `0F 00 00 00`: the file has 15 streams.

```
0x34 ──► 3 ──► (offset 0x3000) ──► 17 ──► (offset 0x11000) ──► directory, 116 bytes
```

A real reader should also check that every page number is below `num_pages` before using it, and that `malloc` succeeded. These checks are left out here to keep the steps clear.

### Why two levels?

The superblock has a fixed place at the start of the file, but the directory grows as streams are added and may need many pages that are not next to each other. Storing one page number in the superblock, pointing at a list, lets the directory be any size and live anywhere.

For a larger example: with 4096-byte pages, a 10,000-byte directory needs 3 directory pages. The page map page then holds 3 page numbers (12 bytes), and you join those 3 pages and keep 10,000 bytes.

## Stream directory

| Order | Type | Field |
|---|---|---|
| 1 | `uint32_t` | num_streams |
| 2 | `uint32_t[num_streams]` | stream_size, in bytes. `0xFFFFFFFF` = nil stream (does not exist) |
| 3 | `uint32_t[]` | Page numbers of stream 0, then stream 1, and so on |

Stream `i` owns `ceil(stream_size[i] / page_size)` page numbers. A nil stream or an empty stream owns none. A nil stream and a zero-length stream are different things.

This is the big MSF layout. Old files use a [different one](#small-stream-directory).

A well-formed directory also satisfies these rules:

* `num_streams` is at least 1, and stream 0 (the previous directory) is present, even if empty.
* `stream_dir_size` is a multiple of 4 and equals `4 * (1 + num_streams + total_pages)`.
* No page number appears twice.
* Other structures store stream indices as `uint16_t` with `0xFFFF` meaning "none", so do not use indices above `0xFFFE`.

### Reading a stream

```c
// size and pages come from the stream directory for the stream you want.
// Returns NULL for a nil stream. The caller frees the result.
uint8_t *read_stream(const uint8_t *file, uint32_t page_size,
                     uint32_t size, const uint32_t *pages)
{
    if (size == 0xFFFFFFFF)
        return NULL;                        // no such stream

    uint8_t *out = malloc(size ? size : 1);
    for (uint32_t done = 0, i = 0; done < size; i++) {
        uint32_t n = size - done;           // bytes still needed
        if (n > page_size)
            n = page_size;
        memcpy(out + done, file + (size_t)pages[i] * page_size, n);
        done += n;
    }
    return out;
}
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

```c
// Is page p free?
int page_is_free(const uint8_t *file, uint32_t page_size,
                 uint32_t active_fpm, uint32_t p)
{
    uint32_t b        = p / 8;    // which byte of the bitmap holds page p
    uint32_t fpm_page = active_fpm + (b / page_size) * page_size;
    size_t   offset   = (size_t)fpm_page * page_size + b % page_size;

    return (file[offset] >> (p % 8)) & 1;
}
```

One FPM page describes `8 * page_size` pages but there is an FPM page every `page_size` pages, so only the first eighth of them carry meaningful data. This is a historical quirk that you must reproduce.

Set bits at and beyond `num_pages` to 1. A reader does not need the FPM at all; only writers do.

The directory pages and the page map page are marked in use. Pages that belong only to the old directory in stream 0 are marked free.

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

The container used before "big" MSF (PDB files older than Visual C++ 7.0). You only need it to read very old files. When writing, use the format above, even for data you read from a Small MSF file.

The idea is the same (pages, streams, a stream directory), with these differences:

| | Big MSF (7.00) | Small MSF (2.00) |
|---|---|---|
| Page numbers | `uint32_t` | **`uint16_t`** |
| Stream count | `uint32_t` | `uint16_t`, plus 2 bytes of padding |
| Per stream in the directory | 4-byte size | **8 bytes**: size plus an unused field |
| Levels from header to directory | header → page map page → directory pages | header → directory pages (**no page map page**) |
| Free page map | Two pages repeated every `page_size` pages | Two fixed, contiguous areas at the start of the file |
| Page size | 512 and up | 512 to 4096; Microsoft's tools normally use 1024, 2048 or 4096 |

### Small MSF header

At file offset 0.

| Offset | Size | Type | Field | Meaning |
|---|---|---|---|---|
| 0x00 | 44 | `char[44]` | magic | `"Microsoft C/C++ program database 2.00\r\n"`, then `1A 4A 47 00 00` |
| 0x2C | 4 | `uint32_t` | page_size | |
| 0x30 | 2 | `uint16_t` | active_fpm | First page of the current [free page map](#free-page-map-in-small-msf) |
| 0x32 | 2 | `uint16_t` | num_pages | |
| 0x34 | 4 | `uint32_t` | stream_dir_size | Size of the stream directory in bytes |
| 0x38 | 4 | `uint32_t` | unused | A pointer saved by accident. Ignore it; write 0 |
| 0x3C | 2 × n | `uint16_t[n]` | dir_pages | The pages holding the directory, `n = ceil(stream_dir_size / page_size)` |

`dir_pages` must fit in page 0.

### Small stream directory

To assemble it, read the pages listed in `dir_pages` in order, join them, and keep `stream_dir_size` bytes. (pdb-rs calls this structure `SmallStreamDirectory`.)

| Offset | Size | Type | Field | Meaning |
|---|---|---|---|---|
| 0 | 2 | `uint16_t` | num_streams | |
| 2 | 2 | `uint16_t` | padding | Write 0 |
| 4 | 8 × num_streams | entry[num_streams] | streams | One entry per stream, see below |
| 4 + 8 × num_streams | 2 × total | `uint16_t[]` | stream_pages | Page numbers of stream 0, then stream 1, and so on |

Each stream entry:

| Offset | Size | Type | Field | Meaning |
|---|---|---|---|---|
| 0 | 4 | `uint32_t` | stream_size | Bytes. `0xFFFFFFFF` = nil stream |
| 4 | 4 | `uint32_t` | unused | An in-memory pointer. Ignore it; write 0 |

A stream owns `ceil(stream_size / page_size)` page numbers; a nil or empty stream owns none. So `stream_dir_size = 4 + 8 * num_streams + 2 * total`, where `total` is the number of page numbers of all streams together.

### Reading a Small MSF file

```c
uint16_t read_u16(const uint8_t *p)
{
    return (uint16_t)(p[0] | p[1] << 8);
}

// Returns the stream directory (stream_dir_size bytes). The caller frees it.
uint8_t *read_small_directory(const uint8_t *file)
{
    uint32_t page_size     = read_u32(file + 0x2C);
    uint32_t dir_size      = read_u32(file + 0x34);
    uint32_t num_dir_pages = (dir_size + page_size - 1) / page_size;

    uint8_t *directory = malloc((size_t)num_dir_pages * page_size);

    for (uint32_t i = 0; i < num_dir_pages; i++) {
        uint32_t page = read_u16(file + 0x3C + 2 * i);
        memcpy(directory + (size_t)i * page_size,
               file + (size_t)page * page_size,
               page_size);
    }
    return directory;
}

// Returns the size of stream s and fills pages[] with its page numbers.
// s must be less than num_streams.
uint32_t small_stream_info(const uint8_t *directory, uint32_t page_size,
                           uint32_t s, uint32_t *pages)
{
    uint32_t num_streams = read_u16(directory);
    const uint8_t *entries   = directory + 4;
    const uint8_t *page_list = entries + 8 * (size_t)num_streams;

    // Skip the page numbers that belong to the streams before s.
    for (uint32_t i = 0; i < s; i++) {
        uint32_t size = read_u32(entries + 8 * (size_t)i);
        if (size != 0xFFFFFFFF)
            page_list += 2 * (size_t)((size + page_size - 1) / page_size);
    }

    uint32_t size = read_u32(entries + 8 * (size_t)s);
    if (size != 0xFFFFFFFF) {
        uint32_t count = (size + page_size - 1) / page_size;
        for (uint32_t i = 0; i < count; i++)
            pages[i] = read_u16(page_list + 2 * (size_t)i);
    }
    return size;
}
```

The result can be passed to [`read_stream`](#reading-a-stream). Stream indices mean the same as in big MSF (1 = PDB Info, and so on), but very old files also use older versions of the streams themselves, which this reference does not describe.

As with the code above, check `num_streams`, sizes and page numbers against the file before trusting them.

### Free page map in Small MSF

A reader can ignore it. It is one contiguous bitmap (1 = free) stored in `k` consecutive pages, with room reserved for two copies right after the header page:

| page_size | k (pages per copy) | Copy 1 | Copy 2 | First data page | Most pages | Most file size |
|---|---|---|---|---|---|---|
| 1024 | 8 | pages 1–8 | pages 9–16 | 17 | 65535 | 64 MiB |
| 2048 | 4 | pages 1–4 | pages 5–8 | 9 | 65535 | 128 MiB |
| 4096 | 1 | page 1 | page 2 | 3 | 32767 | 128 MiB |

`active_fpm` is the first page of the current copy: 1 or `1 + k`.

A Small MSF file holds fewer than 4096 streams.

These layout and limit values come from Microsoft's [`msf.cpp`](https://github.com/microsoft/microsoft-pdb/blob/master/PDB/msf/msf.cpp). No Small MSF file written by Microsoft's tools was available to test against.
