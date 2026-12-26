# AMOSPro graphics library: source and subsystem trace

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and reading guide

This analysis covers the
annotated graphics library source,
cross-checking it against the
original graphics library source.
It describes the source-traced module structure and observable behavior.
It is not a Rust implementation specification and does not claim that the
described Amiga behavior has been runtime-tested on hardware.

The AMOS graphics module is a substantial support library, not only a small
collection of drawing commands. It owns or coordinates BOB and sprite data,
screen and zone state, the Blitter, palette and fade state, AMAL animation,
mouse and joystick input, hardware-sprite column buffers, compressed blocks,
text windows, and the external graphics entry table.

The low-level custom-chip, Copper and Exec/DOS calls are source evidence.
Rusty Windows does not inherit them automatically. Intentional differences
and native Windows substitutions remain compatibility decisions.

## 1. Entry structure

`WDebut` is the graphics library entry table:

| Entry group | Representative routines | Responsibility |
|---|---|---|
| Startup/shutdown | `Startall`, `Endall`, `L_Trappe` | Initialize or release graphics-library state |
| Library APIs | `IceStart`, `IceEnd` | Install or remove the external function interface |
| Collisions | `HColSet`, `HColGet`, `ColRout`, `BbColl`, `SpColl` | Hardware or soft collision state |
| BOBs | `GetBob`, `BbInit`, `BobSet`, `BobOff`, `BobEff`, `BobAff` | Capture, update and draw BOBs |
| Screens | `EcInit`, `EcIn`, `EcCree`, `EcDel`, `EcView`, `EcOffs` | Screen lifecycle, view and offsets |
| Copper | `EcCopper`, `TCopOn`, `TCopWt`, `TCopMv`, `TCopSw` | Copper-list setup and updates |
| Blocks | `CBloc`, `PBloc`, `MakeCBloc`, `DrawCBloc`, `MakeBloc` | Compressed and normal block capture/restore |
| Mouse and zones | `MStore`, `MRecall`, `SyResZ`, `SySetZ`, `SyMouZ` | Mouse state, limits and zone lookup |
| Hardware sprites | `HsInit`, `HsSet`, `HsAff`, `HsXY`, `HsOff`, `HsSetH` | Hardware-sprite buffers and display |
| AMAL | `DAdAMAL`, `DAllAMAL`, AMAL event/animation paths | Animation channel actualisation |
| Memory | `ChipMM`, `FastMM`, `FreeMM`, checked memory helpers | Fast/CHIP allocation and cleanup |

The library is not reached as a single monolithic routine. Callers enter
relative slots and then branch to the named routines. The external table
also remains compatible with the original call convention; it is not itself
an approved public API shape for Rust.

## 2. Collision subsystem

### Hard collisions

`HColSet` packages enable, sprite-mask and compare fields into the
custom-collision word. `HColGet` scans the captured hardware-sprite collision
state and resolves it to a selected sprite or to playfield/bitplane collision.

The routine distinguishes:

- a selected sprite number;
- the first or next collision result;
- bitplane/playfield collision for negative sprite selectors;
- a four-bit sprite group mask.

This is direct Amiga custom-chip behavior. Rusty Windows would represent it
as overlapping sprite/BOB rectangles or masks at a higher abstraction level.
The exact BASIC-visible `HCol` order and index semantics need preservation;
the custom-chip register packing does not.

### Soft collisions

`ColRout` scans BOB or image mask records. It computes source/destination
hotspots and uses the Blitter when mask data is available.

The soft-collision result table distinguishes:

- BOB-to-BOB collisions;
- BOB-to-sprite collisions;
- sprite-to-BOB collisions;
- result index or `-1` first-collision modes.

The source proves observable collision selection, but not every edge case.
An implementation can use typed rectangles and optional pixel masks while
preserving first-hit ordering and screen/plane scope.

## 3. BOB subsystem

The graphics module maintains BOB descriptors as ordered linked records.
Routine families cover:

| Family | Representative routines | Purpose |
|---|---|---|
| Capture | `GetBob` | Capture a screen rectangle into a BOB/image buffer |
| Creation | `BbInit`, `BobSet`, `BbPut` | Initialize, create and update BOB records |
| List management | `BobAd`, `DelBob`, `BobSOff`, `BbEcOff` | Resolve, unlink and delete BOBs |
| Update | `BobAct`, `BobXY`, `BobLim`, `BobPut` | Update counters, coordinates and limits |
| Decoration | `BobEff`, `BobAff`, `BbDecor` | Save and restore screen backgrounds |
| Drawing | `TPatch`, `BobCalc`, `BbAp`, `BbAl`, `BbA16` | Calculate and draw masked or shifted images |
| Collision | `BbColl`, `SpColl`, `GetCol` | Resolve BOB/sprite collisions |

Key BOB state is not just an image pointer. It includes:

- image descriptor and mask;
- active/stopped state;
- screen owner;
- hotspot and position;
- movement/limit state;
- decoration-capture count;
- priority/list links;
- AMAL activity links.

The linked-list priority sorting also operates by Y and X. A Rust
implementation should model BOB state explicitly and keep it independent of
rendering or window presentation.

## 4. Screen and display subsystem

The graphics library owns:

- screen descriptors and logical/physical plane pointers;
- screen priority and view offsets;
- palette and Copper markers;
- zone tables;
- double-buffer swap state;
- normal and dual-playfield display state;
- interlace and rainbow state;
- block and compressed-block state.

The entry vector around `EcIn` exposes screen creation, deletion, activation,
clipping, palette, flash/fade, Copper, block, AUTOBACK and dual-playfield
operations. `EcInit` allocates the Copper and CHIP display state, while
`EcEnd` removes all screens and frees the Copper/CHIP resources.

### Copper and display-list behavior

The source constructs normal and dual-playfield screen records, waits,
palette entries, bitplane pointers, DDF/modulo values and interlace/rainbow
instructions. Logical and physical lists are retained and swapped.

This behavior is AMIGA-specific because Copper instruction generation and
display DMA ordering are tied to custom-chip timing. Rusty Windows should
retain observable screen size, palette, clipping, double buffering and
priority behavior, but should not reproduce `$DFF` register mechanics or
hardware timing.

### Windows and text rendering

The graphics text-window subsystem is separate from the BASIC program output
screen, although it is source-defined here. It provides:

- window open/move/size/delete;
- cursor and text address state;
- border and title drawing;
- interior decoration buffers;
- clipping of overlapping windows;
- horizontal/vertical scrolling;
- PAPER/PEN/INVERSE/SHADE/UNDERLINE modes;
- zone and cursor lookup.

The custom border, saved background and window state are BASIC-visible concepts.
They can justify a custom Rust renderer for graphics output screens. Editor
and host UI remain a separate compatibility decision.

## 5. Hardware sprites

`HsInit` allocates the 64 hardware-sprite record table and a three-region
CHIP buffer: physical, logical and interlace. `HsRBuf` creates the
physic/logic/interlace split and derives column counts.

The routines cover:

- direct sprite slots 0–7;
- shared sprite slots 8–63;
- Y-sorted hardware-sprite insertion;
- sprite image/position/control words;
- sprite priority;
- mouse-sprite integration;
- VBL address changes and deferred updates;
- buffer resize and fallback to 16 or 2 lines.

Windows does not expose Amiga hardware-sprite registers. A Rust implementation
can preserve the BASIC `SPRITE` and hardware-sprite-visible behavior with
rectangular image compositing or a graphics-layer abstraction. It should not
claim that each AMIGA sprite register is a Windows primitive.

## 6. PAINT, patterns and fonts

The module includes pattern mask state, PAINT buffers, font setup and
disk-font loading.

Notable behaviors:

- pattern and PMask capture/free lifecycle;
- 8-plane/16-plane pattern data;
- font and diskfont lookup;
- fade, flash and palette-shift state;
- text/graphics draw mode patching;
- fast Blitter fill and copy operations.

These areas have BASIC-visible effects. Palette and glyph behavior are likely
portable at a higher level, but exact custom-chip timing and source fonts
remain an Amiga compatibility concern.

## 7. AMAL and VBL coordination

The graphics module participates in VBL processing and AMAL animation:

- deferred BOB/screen/sprite updates;
- AMAL channel actualisation;
- VBL palette fade/flash/shift;
- mouse display and hardware-sprite address changes;
- display double-buffer swaps;
- interlace plane-pointer switching.

This coordination is source-traced, but the implementation mechanism is
Amiga interrupt/Copper oriented. Rusty Windows would use frame callbacks,
event loops or timers, not custom Amiga interrupt vector behavior.

### Extension interactions: packed pictures and printing

The Compact extension connects
packed pictures to graphics screen and BOB state. `PACK` and `SPACK` obtain
the selected screen's planar bitmap and place packed data in an AMOS bank;
`SPACK` also records the original screen's display properties and palette.
These records are not the same thing as the graphics library's general
compressed-block state. `UNPACK` delegates to the main-library bitmap
unpacker and uses the graphics AUTOBACK entries when the current screen has
AUTOBACK enabled.

The graphics AUTOBACK routines
distinguish off, simple and total modes. Simple mode changes the current
plane pointers; total mode also coordinates BOB decoration, screen swaps and
display synchronization. In the Compact caller, a double-buffered screen
receives two bitmap-unpack calls separated by AUTOBACK coordination; only the
second result is checked. The autobacked single-buffer path unpacks once and
uses the fourth AUTOBACK entry. An unpack-to-new-screen path instead creates
the screen from an `SPACK` definition before unpacking, without rolling the
screen back if the bitmap operation fails. See
Compact unpack paths.
The exact visible result and failure behavior need runtime testing.

The IO Ports extension also
uses graphics state for `PRINTER DUMP`. It passes the current screen's
RastPort, a temporary 32-entry colour map derived from the screen palette,
rectangle and destination parameters to `printer.device`. The operation
is synchronous through the shared device helper. The source does not prove
that a Windows print operation would reproduce the original colours,
scaling or printer-specific flags. Some failure paths in the extension can
bypass normal colour-map cleanup; their runtime effects are unverified.
Dump implementation

### Extension interactions: requester and audio state

On AMOS 2.0-or-later graphics startup, `WRequest_Start` installs an Intuition
`AutoRequest` hook and, when the Exec version is at least 36, an
`EasyRequestArgs` hook. It retains the previous vectors and sets the default
requester mode to AMOS; shutdown attempts to restore those vectors. The
Requester extension
changes the mode through graphics system-vector entry 100; it does not
install those hooks itself.

For intercepted calls, the
graphics dispatcher suppresses
requests while a front-state flip is in progress or the mode is off. Other
routes depend on the mode, Workbench availability, AMOS front state and
whether an AMOS requester is already active. The AMOS path freezes AMAL,
isolates display state, creates a requester screen, handles keyboard/mouse
input, and restores state and unfreezes AMAL on its traced exit path. It
returns `-1` for the positive choice and `0` for a negative choice or
screen-creation failure. The saved-system path returns the previous
requester's result. This does not cover every kind of system or application
dialog, and the original hook mechanism is not an approved Windows design.
Setup,
AMOS requester

The Music extension registers its
own music VBL callback and uses PAL/NTSC timing values. Normal music and
tracker processing use that callback; sample interrupt handling is separate.
This is a shared timing and lifecycle boundary with graphics/VBL activity,
not evidence that freezing AMAL also pauses audio. Playback interactions
while a requester is visible have not been tested.
Music initialization

## 8. Memory and Blitter ownership

The graphics module allocates:

- fast-RAM BOB and screen structures;
- CHIP-RAM capture and sprite buffers;
- block and zone memories;
- Copper-list and work buffers.

It uses `OwnBlitter`, `WaitBlit`, `DisownBlitter`, channel A/B/C/D addresses,
modulos and `BltSize`. The Blitter is used for captures, fills, copies,
scrolling and mask operations.

Rusty Windows can use Direct2D/Direct3D/GDI/DirectX-style APIs or CPU buffer
compositing, depending on the measured compatibility requirement. The
memory-allocation API should not expose Amiga CHIP/FAST distinctions as
BASIC-visible concepts.

## 9. Deferred Windows/Rust compatibility questions

The following require separate user decisions:

1. **BOB vs native sprite abstraction:** preserve BOB semantics or expose
   a typed Rust image/sprite API.
2. **Hardware sprites:** preserve only BASIC-visible state or add a full
   hardware-sprite compatibility layer.
3. **Custom text windows:** use a custom renderer or native controls.
4. **Screen/Copper model:** preserve multiple program screens and priorities
   in an application viewport, or flatten them into a modern composition tree.
5. **Palette and fade timing:** preserve palette animation semantics or use
   a platform-friendly interpolation model.
6. **Blitter operations:** implement with safe Rust image APIs or lower-level
   Windows graphics APIs.
7. **AMAL frame synchronization:** use a host timer/event loop rather than
   VBL/Copper interrupts.
8. **Amiga block/zone memory:** preserve observable reserved zones and block
   capture/restore behavior without reproducing Amiga allocations.
9. **Packed pictures and printing:** decide whether original packed-picture
   interoperability is required and how screen, palette, buffer/BOB and
   printer-dump behavior should interact.
10. **System requesters:** discuss routing, suppression, results and
    front/background interaction separately from custom program menus.
11. **Graphics/audio timing:** investigate requester, AMAL and audio
    interaction without assuming that one subsystem's pause stops another.

No native-control or implementation choice is approved by this analysis.

## 10. Unresolved points

- Exact edge behavior of every soft-collision mask is not runtime verified.
- Some Copper wait and interlace edge cases depend on PAL/NTSC timing.
- The exact relation of every window border mode to the 8-pixel character
  grid needs a focused source/hardware comparison.
- Hardware-sprite fallback behavior and 2-line minimum need practical
  Windows substitution decisions.
- AUTOBACK unpack results, requester/audio interaction and printer-dump
  appearance and errors need controlled Amiga comparisons.
- License constraints for copying or translating third-party assets require
  separate review even if source text is MIT-licensed.

## Source map

| Area | Annotated source |
|---|---|
| Entry and table | `+W.s.txt` around entry setup |
| BOB and collision routines | `BbColl`, `SpColl`, `GetBob`, `BobSet`, `BobAct`, `BobAff` |
| Screen/Copper setup | `EcInit`, `EcIn`, `EcCopper`, `EcCree`, `EcView`, `EcOffs` |
| PAINT/font/pattern | PAINT, PMask, diskfont and pattern sections |
| AMAL/VBL | AMAL routines and vertical-blank handlers |
| Hardware sprites | `HsInit`, `HsSet`, `HsAff`, `HsOff`, `HsEnd` |
| Blocks/zones/windows | `CBloc`, `PBloc`, `WiStore`, `WiEff`, `WiOpen`, `WiMove`, `WiSize` |
| Mouse/joystick/input | `JoyTab`, mouse zones, CIA/input-device handlers |
| Packed-picture interaction | `TAbk1`-`TAbk4`; Compact `UPack` |
| Requesters | `WRequest_Start`, `WRequest_Stop`, `WRequest_OnOff`, `Req_In`, `Req_AMOS` |
| Printer screen dump | IO Ports `Dump`; screen RastPort and palette |
| Music timing interaction | Music `Mus_Cold`, `MusInt`, sample interrupt handlers |

