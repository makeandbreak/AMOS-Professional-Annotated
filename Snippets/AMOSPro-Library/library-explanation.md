# AMOSPro library: dispatch and routine structure

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope

This source-traced overview covers the
annotated main library,
cross-checked against the
original library source.
It explains the library header, token table, function offsets, routine
dispatch and major BASIC-visible subsystems.

It is not a complete catalogue of every routine. It is a structural map for
future conversion work and identifies the original AMOS-visible behavior that
needs compatibility review.

## 1. Library identity

The library header identifies:

- AMOSPro 2.0 main-library format;
- a `C_Tk` token table;
- a `C_Lib` routine implementation table;
- a title and end marker;
- one copy-on-demand flag.

The header also defines:

- `C_Off`: start of function-offset table;
- `C_Tk`: token table;
- `C_Lib`: routine implementations;
- `C_Title`: title data;
- `C_End`: library end marker.

This is a 68K library-style dispatch structure, not a Windows DLL. A Rust
implementation can replace it with typed token/opcode dispatch and extension
registration, but it should preserve BASIC-visible token names and routine
semantics.

## 2. Token-table to routine dispatch

The `C_Tk` table is paired with `C_Lib` implementations. It contains token
entries with instruction and function contexts, not just a simple keyword
list.

Typical token groups include:

- variables and labels;
- procedure calls and GOTO;
- integer, float and string constants;
- operators;
- extension tokens;
- instruction names;
- function names;
- control structures.

The token table distinguishes instruction and function forms. That is
important because a BASIC name can:

- be valid as an instruction;
- be valid as a function;
- have one handler for both;
- have no instruction or no function handler.

A Rust dispatcher should use typed AST nodes or a token enum rather than raw
relative offsets. The original signed relative offsets are not a portable
ABI requirement.

## 3. Library macro and routine conventions

The routine implementation section uses macros such as `Lib_Par`, `Lib_Def`,
`Rjsr`, `Rbra`, `Ret_Int`, `Ret_Str` and related helpers.

These conventions provide shared behavior for:

- argument parsing;
- integer/string/float result creation;
- error entry;
- branch/return dispatch;
- bank and list validation;
- AMOS register and data-zone conventions.

A future Rust implementation should use explicit value/result types and
parameter guards rather than preserving the macro-driven register convention.

## 4. Major routine groups

The library source has many documented and named routine groups. Major areas
include:

| Area | Examples |
|---|---|
| Errors and conversion | `ERRN`, `ERR$`, `SGN`, `STR$` |
| Math and floating point | sign, integer/float conversion, random and numeric helpers |
| Strings | copies, concatenation, substring, case, length and ASC/CHR-style operations |
| Disk and files | pathname preparation, directory access, file open/read/write, disk lists |
| Banks and memory | reserve/free, bank replace/delete, bank size and bank lookup |
| BOB/sprite/graphics | image, hotspot, palette, scroll, block and graphics helpers |
| Sliders | format, range and action state |
| Dialogue and Hypertext | Interface/DBL-style text, node and link handling |
| Lists and collections | name, list and dynamic record operations |
| AREXX | port, message, result and response handling |
| Animation | AMAL/animation channel helpers |
| Editor integration | token/EDIT-facing routines and source text helpers |

The exact routine list is source-traceable but large. This document should
be expanded only from selected code blocks, not treated as a complete command
catalogue.

## 5. Internal library inclusion

`C_Lib` includes `+ILib.s`, then marks `MainLibrary` and starts routine
definitions. This means the main library is composed of:

- external/basic-visible routines;
- internal routines embedded in `+ILib.s`;
- shared helpers/macros;
- AMOS data and register context.

Some routines are library entries, while others are implementation helpers
only reachable through relative branches or shared macros.

## 6. Disk and filesystem behavior

The disk routines show AMOS-specific pathname handling:

- `Name1` stores prepared names;
- `PathAct` stores the current AMOS path;
- `Dsk.DNom` and `Dsk.PathIt` resolve names and paths;
- colon is used as a volume/device separator;
- slash is used as a directory separator;
- wildcard filters are supported in name/filter resolution.

The source has unchecked scratch-buffers and length behavior in some paths.
The Windows-compatible design should use explicit path objects and bounded
validation rather than reproduce the scratch-buffer assumptions.

## 7. String and text routines

The library has string conversion and path/text helpers. Major patterns include:

- allocating an AMOS string buffer;
- storing length words and NUL/terminator state;
- integer/float to ASCII conversion;
- buffer alignment and length finalization;
- disk and name NUL handling;
- filtering and wildcard matching.

Rust should use `String` or a validated string wrapper, with explicit
length/encoding rules. NUL-terminated Amiga text is an implementation detail,
not a safe public representation.

## 8. AREXX

The library contains AREXX routines and message handling. It opens/closes a
port, allocates and replies to RexxMsg messages, handles arguments, returns
values and cleanup errors.

This is a platform-compatibility candidate for Rusty Windows:

- preserve BASIC-visible AREXX commands/functions if selected;
- define a Windows/Rust command bridge;
- do not silently replace AMOS AREXX behavior with arbitrary process APIs;
- investigate an authorized AREXX-compatible abstraction only after scope
  approval.

The source traces observable behavior but not a complete Windows design.

## 9. Slider and list routines

The library includes slider, list and gadget-like routines. These are
internal routines or BASIC-visible functions that maintain:

- slider ranges and positions;
- HyperText/list state;
- list item NUL/length data;
- pointer and selection state;
- formatting and text output.

Their Windows equivalents may be native controls or custom rendered controls.
No control implementation is approved here.

## 10. External and extension routines

The library title and routine end markers include external/extension routines.
The main table has:

- internal routines;
- disk routines;
- AREXX routines;
- external-routine boundaries;
- title and end records.

This supports the AMOS extension model: BASIC-visible names are mapped into
library offset tables and implementation routines. Rusty Windows should model
the extension registry as typed modules or a host interface, not as one
monolithic switch table.

### Shared packed-picture and bank routines

The Compact extension is a
concrete example of an extension using main-library services rather than
owning every operation. Its `PACK` and `SPACK` create a `Pac.Pic.` data
bank; its `UNPACK` paths call `UnPack_Bitmap` or `UnPack_Screen`.
`UnPack_Bitmap` accepts a bitmap record or skips an initial screen record,
checks the bitmap signature and destination plane count, and writes to the
selected screen's current planes. `UnPack_Screen` requires a screen record,
creates a screen from its properties and palette, then calls the bitmap
unpacker. Creation is not locally rolled back after a later unpack failure.
These are shared routines: the editor and monitor also call the bitmap
unpacker for resource images, without proving that the Compact extension
itself must be loaded.
Bitmap unpacker,
screen unpacker

`Bnk.Reserve` removes an existing same-number bank before allocating its
replacement. Compact and the Music tracker/MED loaders use this bank
mechanism, so allocation or later load failure can leave different bank
state than before the operation. `Bnk.OrAdr` uses a signed comparison with
1024: values at least 1024 pass through as addresses; lower values are
resolved as bank numbers. This differs from Compact's destination-bank
validation and is not a safe native pointer interface. Packed-data lengths,
bank lifetimes and malformed inputs require separate validation.
Bank reservation,
bank-or-address resolver,
Music analysis

### Shared device and printer routines

The IO Ports extension
uses main-library device helpers for serial, printer and parallel operations.
`Dev.Open` creates a message port and IORequest and opens a device;
`Dev.CloseA2` closes and releases a record. `Dev.SendIO` starts asynchronous
work; `Dev.DoIO` waits synchronously and routes device errors. Both first
wait for a previously recorded request, but the prior wait's error is not
used there. `Dev.CheckIO` returns zero for pending and `-1` for complete or
no recorded operation; `Dev.AbortIO` requests abort and waits without
establishing that cancellation succeeded.
Device helpers

The main-library `LPRINT` facility has a cached DOS printer handle.
`PRINTER OPEN` and `PARALLEL OPEN` in the extension close that cached handle
before opening their respective devices. The editor's own print-program and
print-block paths open a DOS stream separately. These are related printer
surfaces, not one interchangeable operation; concurrent use and restoration
need testing.
Cached printer close,
editor printer open

### Requester boundary

`FSEL$` is a main-library file-selector surface, distinct from the
Requester extension, whose
three instructions select routing for intercepted system requests. The
relationship of file selection to those hooks is not established by this
overview. Do not treat all AMOS dialogues or filesystem errors as covered by
the requester-mode flag.
File selector entries

## 11. Deferred Windows/Rust questions

1. **BASIC string/number types:** preserve AMOS numeric and text coercions.
2. **Disk assigns/devices:** translate AMOS paths through explicit mappings.
3. **AREXX:** decide whether to implement a compatible bridge or deprecate.
4. **Dialogues:** retain BASIC-visible behavior and assess native/custom UI.
5. **Error routing:** map AMOS error numbers to Rust typed errors and BASIC
   observable error text.
6. **Bank/resources:** define safe Rust resource objects rather than Amiga
   bank pointers.
7. **Dynamic library loading:** replace Amiga library/extension segment loading
   with explicit Rust modules or a documented plugin system.
8. **Packed pictures and bank lifetime:** determine required file/asset
   interoperability and behavior when a bank is replaced during playback or
   a load fails; do not assume all packed formats share one codec.
9. **Device and printing interactions:** discuss asynchronous buffers,
   completion, abort and error semantics, plus editor, `LPRINT`, device and
   screen-dump printing as related but distinct workflows.
10. **Requester scope:** decide system-prompt behavior separately from file
    selectors and AMOS dialogue/menu behavior.

## 12. Source map

| Area | Annotated source |
|---|---|
| Header/token table | `+Lib.s.txt` header |
| Routine dispatch | `C_Off`, `C_Tk`, `C_Lib` |
| Disk routines | disk section around `Dsk.DNom`, `Dsk.PathIt`, `NomDisc`, `NomDir` |
| AREXX | AREXX routine section |
| String/conversion | string-management/conversion section |
| Editor-zone/hypertext | `ZonEdit`, hypertext and dialogue sections |
| List/slider routines | list and slider sections |
| External routines | external and final routine boundaries |
| Packed pictures/banks | `UnPack_Screen`, `UnPack_Bitmap`, `Bnk.OrAdr`, `Bnk.Reserve` |
| Extension device helpers | `Dev.Open`, `Dev.CloseA2`, `Dev.SendIO`, `Dev.DoIO`, `Dev.CheckIO`, `Dev.AbortIO` |
| Printer boundary | `PRT_Close`, IO Ports printer/parallel open, editor printer open |
| Title/end | `C_Title`, `C_End` |

