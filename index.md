# The PDB File Format

A language-neutral reference for **reading, writing and editing** Microsoft Program Database (`.pdb`) files.

## Pages

| # | Page | What it covers |
|---|------|----------------|
| 1 | [Overview and conventions](overview.md) | The big picture, data types, matching a PDB to an executable |
| 2 | [MSF container](msf.md) | Pages, streams, the stream directory, free page map |
| 3 | [MSFZ container](msfz.md) | The compressed alternative to MSF |
| 4 | [PDB Info stream and names](pdb-stream.md) | Stream 1, named streams, `/names`, serialized hash tables |
| 5 | [Hash functions](hashing.md) | The three hashes used throughout the file |
| 6 | [TPI and IPI streams](tpi-stream.md) | Type and ID stream headers and their hash streams |
| 7 | [Type and ID records](type-records.md) | CodeView `LF_*` records |
| 8 | [DBI stream](dbi-stream.md) | Modules, section contributions, source files |
| 9 | [Module streams and line numbers](module-stream.md) | Per-object-file symbols and C13 line data |
| 10 | [Symbol records](symbols.md) | CodeView `S_*` records |
| 11 | [Global and public symbols](globals.md) | Symbol record stream, GSI and PSI hash tables |
| 12 | [Other streams](other-streams.md) | Section headers, FPO, OMAP, injected sources |
| 13 | [Writing and editing](writing.md) | Build order, cross-references, safe editing |
| 14 | [Corrections and open questions](errata.md) | Where the existing documentation disagrees |

## Where to start

* **Reading:** pages 1, 2 and 4, then whichever streams you need.
* **Editing:** read [Writing and editing](writing.md) first. Most edits have knock-on effects.
* **Creating a PDB from scratch:** follow the [build order](writing.md#building-a-pdb-from-scratch).

## Sources and confidence

This reference combines [microsoft/pdb-rs](https://github.com/microsoft/pdb-rs/tree/main/docs), the [LLVM PDB documentation](https://llvm.org/docs/PDB/index.html) and the LLVM source code that reads and writes PDBs.

The main structures were also checked against a small x64 PDB produced by LLVM's `lld-link`. That does **not** exercise everything: files from Microsoft's `link.exe` can contain features (incremental linking thunks, hash adjusters, type servers, OMAP) that were not tested here. Statements that could not be confirmed are marked **unverified**.
