# AMOSPro Compact extension: picture packing

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and sources

This overview traces the Compact extension's BASIC commands, packed-picture
data flow and dependencies. It is an analysis, not a codec specification or
an implementation proposal. Behavior described below is source-observed unless
otherwise noted; no Amiga runtime tests were performed.

The primary references are the
annotated Compact source
and the original Compact source.
The original file identifies Francois Lionet as author and contains its own
MIT notice and copyright notices. This overview summarizes behavior rather than
copying the source; check the file's terms when reusing source material.
Other references are the annotated main library,
graphics library,
shared structure definitions and
AMOSPro Help.
The annotated copies are working references and may not compile.

## BASIC surface

The Compact token table defines three instructions with seven forms:

| Form | Source-observed effect |
| --- | --- |
| `PACK screen TO bank` | Pack the default rectangle into a bitmap bank. |
| `PACK screen TO bank,x1,y1,x2,y2` | Pack a selected rectangle into a bitmap bank. |
| `SPACK screen TO bank` | Pack the default rectangle with a screen-definition header. |
| `SPACK screen TO bank,x1,y1,x2,y2` | Pack a selected rectangle with a screen-definition header. |
| `UNPACK source` | Draw on the current screen at the stored position. |
| `UNPACK source,x,y` | Draw on the current screen at the requested position. |
| `UNPACK source TO screen` | Create a screen using a packed screen definition, then draw into it. |

The token table and command entries are in the
Compact source; Help
describes the forms in its PACK, SPACK and UNPACK entries. The source also
accepts an address through the shared bank-or-address resolver, whereas Help
describes a bank number.

The two-argument pack forms supply `(0,0,10000,10000)` before entering the
six-argument forms. `10000` is a default bound, not an unlimited extent.
`PacPar` converts X coordinates to byte positions using low-word shifts,
clamps the upper X and Y coordinates to the screen dimensions, subtracts the
starts and rejects nonpositive signed word widths or heights. Thus X is
handled in groups of eight pixels, not independently clipped pixel by pixel.
It checks the bank argument as an unsigned longword below 65536. See
`InPack2`, `InSPack2` and `PacPar` in the
Compact source.

## Packing and bank lifecycle

1. `PacPar` resolves the screen and its bitplane-pointer table through the
   main library's `GetEc`. Explicit screen numbers select the logical table;
   encoded selectors can select logical or physical tables. See
   GetEc.
2. `GetSize` tries tile heights that divide the rectangle height, simulates
   each packing attempt and selects the smallest estimate. Its candidates are
   `1,2,3,4,5,6,7,8,12,16,24,32,48,64`; ties retain the earlier choice.
3. `ResBank` requests a DATA bank named `Pac.Pic.`. The shared
   Bnk.Reserve removes an existing
   bank with the same number *before* allocating the replacement. Allocation
   failure does not restore the old bank.
4. `PACK` writes a bitmap record. `SPACK` reserves an additional 90 bytes,
   writes a screen-definition record first, and then writes the bitmap.
   The bank remains part of AMOS's normal bank lifecycle; this extension
   does not itself save it to a file.

The packer traverses bitplanes, tile rows, byte columns and rows within each
tile. It records a new source byte when it differs from the preceding byte;
a change-bit stream identifies those changes. The change-bit bytes are then
similarly represented by a secondary data stream and another bit table.
The bitmap unpacker reconstructs the streams. Details are in `GetSize`,
`PacSize` and `Pack` in the
Compact source and
UnPack_Bitmap.

## Packed records

The structure definitions identify:

- **Bitmap record:** signature `$06071963`; stored X in bytes and Y in lines;
  width in bytes; tile-row count; tile height; bitplane count; and offsets
  from the bitmap header to the secondary data stream and second bit table.
  The first packed-data stream follows the 24-byte header.
- **Screen record:** signature `$12031990`; screen width and height; working
  and visible position/size fields; screen control value; colour and bitplane
  counts; and 32 palette words. The 90-byte header precedes a bitmap record.

For a partial `SPACK`, the screen definition still records the original
screen dimensions and associated display properties; the bitmap record
describes the selected rectangle. The screen control field is sourced from
Amiga `BPLCON0`; the record is not a platform-neutral screen model.
No claim is made that every packed format used elsewhere in AMOS has this
layout.

## Unpacking, screen state and errors

For the current-screen forms, `UPack` resolves the source and calls the main
library's `UnPack_Bitmap`. It accepts either record signature: a screen
header is skipped before checking the bitmap signature. The bitmap unpacker
requires matching bitplane counts, checks the destination extents and draws
into the current bitplane pointers. A negative coordinate requests the
corresponding stored position; X is converted to a byte position.

With autoback disabled it unpacks once. With autoback enabled, `UPack`
coordinates graphics-library autoback operations; a double-buffered screen
receives two unpack calls, while the single-buffer path receives one. These
operations interact with buffer selection and BOB background handling; see
`UPack` in the Compact source
and `TAbk1` through `TAbk4` in the
graphics library.

`UNPACK source TO screen` calls
UnPack_Screen, which requires a
screen signature, creates a destination screen from the stored definition,
restores display-related fields and unpacks at `(0,0)`. On success the
extension selects the new screen. The source does not roll back creation if
the subsequent bitmap unpack fails. An invalid screen signature is routed to
the extension's **Not a packed bitmap** error on this path, despite the
separate **Not a packed screen** message in the extension's table.

Bnk.OrAdr performs a signed
comparison with 1024: values at least 1024 are treated as direct addresses;
lower values are looked up as bank numbers. This differs from the pack
destination's below-65536 check, so a bank number accepted during packing
cannot automatically be assumed usable by number as an `UNPACK` source.
Unreserved banks, invalid screen selections, invalid pack rectangles, failed
allocations and rejected packed pictures follow their respective AMOS error
paths. Source addresses and packed streams are not established here as
length-validated inputs.

## Lifecycle and platform dependencies

`Compact_Cold` checks the `APex` signature, returns zero-based extension index
1 and version word `$0110` on success, and rejects a mismatch. The source
defines the AP20 extension/token tables and error entries; it does not define
a separate persistent playback or device lifecycle. Packing uses temporary
memory through AMOS system vectors, and unpacking depends on AMOS banks,
screen descriptors, planar bitmaps, palette/display state and graphics
autoback. These are source dependencies, not instructions to reproduce
Amiga hardware or memory layout in Rust.

## Source-observed edge cases requiring verification

- `PacPar` uses low-word coordinate operations and does not explicitly clamp
  starting coordinates to zero. Exact consequences for unusual or negative
  inputs require targeted testing.
- `PacSize` does not clear the first temporary change-table byte, and both
  estimation and packing scan allocated bytes not explicitly initialized by
  their preceding loops. The estimator and actual packer also differ in
  first-byte initialization. Effects on the selected size, written data and
  allocation safety are not established by this overview.
- The temporary-table size calculation uses chained word-sized multiplications
  and the scan uses a low-word `DBRA` count. Large inputs and any resulting
  truncation require separate analysis and testing.
- `GetSize` starts with candidate zero and a fixed best-size threshold; its
  final division would use zero if no estimate replaced that initial choice.
  Reachability under supported screen sizes is unverified.
- In double-buffer autoback, only the second unpack result is checked. The
  first result's possible observable effects remain unverified.
- Screen creation precedes bitmap validation on the screen-unpack path, and
  bank replacement precedes allocation. Failure-state behavior needs runtime
  tests before compatibility conclusions are drawn.

## Deferred compatibility questions

The decision log defers whether
original packed screens and resources need import, export or conversion, and
requires typed native representations rather than making opaque packed data
the primary model. Before any replacement, adaptation or omission, trace bank
save/load and relevant resource consumers separately and discuss BASIC-visible
behavior, file interoperability, partial-screen positioning, palette and
display modes, buffer/BOB interactions, and safe handling of malformed data.
Do not assume PowerPacker or Squasher data uses this codec, or that a Windows
equivalent has already been selected.

Useful future validation includes PACK/SPACK and UNPACK round trips for full
and partial screens, byte-boundary coordinates, different plane counts,
autoback/double-buffer modes, allocation failures and malformed or truncated
records. Compare against legitimately acquired Amiga hardware or emulation
where feasible; none of those tests has been run for this document.
