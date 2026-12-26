# Cumulative AMOS source analysis

**Snapshot:** 2026-12-26 13:56 (+01:00, local time)

**Scope:** Reconciled top-down summary of the completed AMOS source analysis,
focused explanations and selected source/annotation work. This is static
source analysis, not a complete source audit, runtime compatibility report or
authorization to implement Windows replacements.

No Amiga hardware, legitimate emulator, device, audio, printer or Windows
runtime tests were performed for this summary. None of the source observations
below is promoted to a confirmed runtime defect without target verification.

## Summary of the source corpus

AMOSPro is a tokenized BASIC application/runtime with several cooperating
subsystems: application startup and control, editor and monitor, program
verification and execution, a main library, graphics, compiler, and optional
extensions. The original implementation is 68K assembly and relies heavily on
Amiga OS, graphics, libraries, devices and custom application-level state.

The Rusty Windows project is to preserve selected BASIC-visible behavior and
product relationships without assuming that Amiga memory layouts, custom-chip
registers, raw addresses, interrupt vectors or OS-specific devices are native
Windows requirements.

The cumulative evidence is strongest for source relationships and selected
routine lifecycles. It is not a whole-file audit. Missing annotations,
malformed-input behavior, caller invariants, target verification and complete
file formats remain separate work.

## Source context

The primary application source is the AMOS reference-source repository.
Its root README describes the public distribution and requests a boot-screen
copyright notice for applications derived from the release. Its root LICENSE
provides repository-level MIT terms; it does not establish the license or
provenance of third-party files or external libraries.

Annotated copies under `src annotated/` are working analysis references and
may not compile. They preserve the source-tracing context for startup,
interpreter, verifier, main library, editor, monitor, graphics, compiler,
Compact, IO Ports, Music and Requester behavior.

The Windows-hosted AMOS build provides modern build scripts and generated
label/size artifacts for the same application source. Generated files are
build evidence, not authoritative runtime-behavior specifications.

AMOSPro Help is a separate local BASIC-facing description and is used below
for command behavior comparisons. The repository decision log remains the
authoritative record for conversion decisions and deferred compatibility
questions.

The detailed subsystem explanations cover the library, interpreter, verifier,
loader, editor, monitor, graphics, Compact, IO Ports, Music, Requester,
numeric conversion and compiler workflow. This cumulative document incorporates
their findings and does not require those explanations to be reproduced
inline. The source package may provide them beside the annotated source and
standalone explanations as an optional reference set.

## Top-down system architecture

```mermaid
flowchart TD
    Start["+B startup and loader"] --> Editor["Editor"]
    Start --> Monitor["Monitor"]
    Start --> Libraries["Library and extension registry"]

    Editor --> Tokenize["Tokenization"]
    Tokenize --> Program["Prepared tokenized program"]
    Program --> Verifier["+Verif preparation and verification"]
    Libraries --> Verifier

    Verifier --> Runtime["+ILib interpreter"]
    Runtime --> MainLib["+Lib main library"]
    Runtime --> Compact["Compact"]
    Runtime --> IO["IO Ports"]
    Runtime --> Music["Music"]
    Runtime --> Requester["Requester"]

    MainLib --> Banks["AMOS banks and resources"]
    MainLib --> AmigaOS["Amiga OS libraries and devices"]
    MainLib --> Dialogue["PUZZLE/DBL dialogue"]
    MainLib --> FileIO["Files and devices"]

    Editor --> SourceView["Detokenized visible source"]
    SourceView --> Monitor
    Monitor --> Debug["Listings, breakpoints and expressions"]
    Runtime --> Debug

    Runtime --> Graphics["+W graphics library"]
    Graphics --> AmigaGraphics["Screens, Copper, BOBs, sprites and Blitter"]
    Graphics --> Menu["Custom graphics menu subsystem"]
    MainLib --> Menu

    Program --> Compiler["Compiler"]
    Compiler --> Compiled["Compiler object stream"]
    Compiled --> Header["Compiled startup/loader"]
    Compiled --> Standalone["Standalone executable hunks"]

    Start --> Cleanup["Resource, bank, patch and callback cleanup"]
    Verifier -->|nested context| Runtime
    Runtime -->|nonlocal callback/error| Start
```

This is a selected relationship map, not an exhaustive call graph or an
approved Rust module layout.

## Coverage inventory

| Subsystem | Selected source and findings |
|---|---|
| Startup/application control | `+B.s`: CLI/Workbench startup, initialization, editor/program hand-off, monitor loading, recovery, resources, banks, extension setup and cleanup. |
| Program preparation/verifier | `+Verif.s`: load/save, source and INCLUDE handling, equates, two-pass verification, labels, procedures, relocation, nested run/test context and cleanup. |
| Interpreter/runtime | `+ILib.s`: dispatch, expressions, variables, arrays, strings, DATA, I/O, graphics, machine calls, errors and callbacks. |
| Main library | `+Lib.s`: token table and routines for files, devices, banks, graphics, strings, resources, AREXX, menus, numeric conversion and file selection. |
| Editor | `+Edit.s`: source and program records, tokenization/detokenization, commit/undo, menus, visible rows, import, loader/monitor integration and hidden programs. |
| Monitor | `+Monitor.s`: startup/exit, listing, execution modes, breakpoints, expression evaluation, preview, hooks and HELP resources. |
| Graphics | `+W.s`: external entry table, BOB/collision, screens/Copper, blocks/windows, hardware and soft sprites, PAINT/pattern/font state, AMAL/VBL and Blitter/memory ownership. |
| Compiler | `+APComp.s`, `+CLib.s`, `+Compiler_Config.s`: source preparation, handlers, configuration, output, routines, relocation and cleanup. |
| Compiled startup/compression | `+Header.s`, `+Header_Backstart.s`, `+CompExt.s`: hunk startup, backstart, extension and PowerPacker/Squasher behavior. |
| Compact | PACK/SPACK/UNPACK, packed-picture/screen records, resource and AUTOBACK interactions. |
| IO Ports | SERIAL, PRINTER and PARALLEL request lifecycles, device helpers, printer dump and cleanup. |
| Music | Normal music, effects, voices, waves/envelopes, samples, tracker, MED, speech, banks and shared audio callbacks. |
| Requester | REQUEST ON/OFF/WB routing and graphics-level Intuition hook/AMOS-screen display behavior. |
| Shared definitions | Equates, macros, structures, offsets, include declarations and generated list/size artifacts. |

This inventory is a list of selected source coverage, not a claim that every
routine or branch in a named file has been analyzed.

## Startup, loader and application control

`+B.s` coordinates cold start, CLI/Workbench startup, program/editor selection,
library and extension initialization, recovery, panic cleanup and shutdown.
It passes the `APex` signature to extension initializers and determines the
library slot and callback behavior registered by an extension.

The loader distinguishes editor, program, monitor and compiler-shell contexts.
It can retain or release banks, patches and resource state depending on the
caller and cleanup path. The exact nested-run and callback lifecycles require
target verification.

The platform boundary is explicit: startup's Amiga OS, CLI/Workbench, resource,
memory, custom-chip and display dependencies are evidence for a compatibility
contract, not requirements to reproduce those mechanisms in Rust.

## Program verification and execution

The verifier is not only a syntax checker:

1. It prepares or combines original and included tokenized source.
2. It scans the source in passes.
3. It records variables, arrays, procedures, labels and structure metadata.
4. It creates relocation streams and patches source references.
5. It reserves runtime storage and restores the active token-table mode.
6. It transfers to the interpreter or returns through the installed caller
   and error context.

Program files contain a recognized header, source length, tokenized source and
delegated bank payload. INCLUDE files are combined with source-position records
for error mapping. The combined source, `TablA` records, relocation stream,
names and nested runtime state are distinct representations.

`Prg_RunIt` and `Prg_TestIt` push and restore prior runtime context.
Successful tests may return without starting the interpreter, while run paths
normally transfer permanently. Error paths clean up and jump to an installed
handler. Verifier table setup can switch alternate verifier entries by mode.

Source-traced concerns include source/buffer bounds, omitted capacity checks,
node-list length, deferred-error cleanup, INCLUDE expansion limits and
malformed or truncated token streams.

## Interpreter and runtime

The interpreter dispatches token-table words to instruction handlers.
Startup restores a stack baseline, reserves loop/procedure stacks, initializes
math and DATA state, and reads tokenized source. Monitor patches can redirect
handler lookup.

Periodic `Test_Normal` and `Test_Force` work can dispatch pending menu, break,
system, screen, dialog and animation work. `ON MENU`, `ON BREAK`, `EVERY`,
`TRAP`, `ON ERROR` and `RESUME` add callback and nonlocal-control-flow paths.

Expression evaluation uses an interpreter stack and typed operands. Control
flow, loops, procedures and local frames share runtime storage. `Demande` can
compact managed strings and replay or restart an instruction. This means
expression side effects cannot automatically be assumed to occur once.

Managed strings use AMOS length-prefixed storage and a separate allocation
boundary. Variables, arrays and typed values use runtime storage not directly
equivalent to modern Unicode or type-safe Rust values. DATA cursors, file
channels, I/O continuation and errors are separate runtime state.

Source-traced concerns include:

- stack reservation without a local result check;
- array-size arithmetic and cumulative-product overflow;
- procedure/local storage counts;
- zero-divisor handling in integer arithmetic;
- FFP/IEEE argument or condition-code conflicts;
- `FN`, `MIN`/`MAX`, `SORT` and `MATCH` register/type/element assumptions;
- string compaction, aliasing and instruction replay;
- malformed or truncated token streams;
- callback nesting, error cleanup and pending event ordering.

## Editor and tokenized source

The editor does not keep ordinary BASIC text as the compiled source of truth.
It creates tokenized source containing line headers, typed records, keywords,
operators, extension markers, variables, labels, strings and numeric payloads.

The committed tokenized source is used by the verifier, interpreter and
monitor. Visible text is a derived detokenized view. Commit:

1. clears the dirty state;
2. terminates visible text;
3. tokenizes it;
4. rejects or replaces the 510-byte limit result;
5. detokenizes it back into the 256-byte visible row;
6. updates undo and arithmetic state.

### Tokenization

`Tok_Init` constructs main/operator/extension pointers and fast letter lookup
tables. `Tokenise` normalizes ASCII letters for matching, keeps the longest
candidate, emits typed payloads and even-aligns records. REM text, strings,
variables, labels and numeric values use different record layouts.

Fast lookup handles `a-z`; slow lookup covers punctuation and other names.
Positive, zero and negative dispatch markers distinguish extension, operator
and main-library tables. `_TkEqu.._TkStruS` and selected instruction families
reserve fixed or variable payload sizes.

### Detokenization

`Detok` and `Mon_Detok` dispatch token classes, apply keyword formatting and
advance the cursor through `TInst`. Normal mode emits indentation and leading
spaces according to keyword metadata. Monitor mode also preserves source
address/callback behavior.

The 256-byte editor row contains a length word, text and an editability marker.
The 510-byte tokenized-line limit is an important compatibility boundary.
Rust should use checked typed token records rather than preserving the original
even-alignment layout.

### Editor lifecycle

The editor maintains visible and hidden program records, commit/undo state,
configuration, menu state and monitor integration. Loading/importing an ASCII
file reads lines and tokenizes them. `Ed_LoadA` checks control bytes and
line/file bounds but should be replaced by bounded byte-safe parsing in Rust.

Editor menu state is separate from program-menu state. `EdM_Editor`,
`EdM_Program` and `EdM_Flag` swap active menu regions on hide/run. Menus are
generated from normal, hidden-program and paging objects. Shortcut formatting
combines modifier prefixes, ASCII keys, a named Amiga scancode table and a
hexadecimal fallback.

The custom menu model, editable source-row layout and 68000 address callbacks
are source implementation details, not automatically required Rust layouts.

### Monitor integration

The monitor:

1. commits the current line;
2. hides or closes editor state;
3. establishes program bank/source context;
4. loads monitor resources;
5. installs editor error/run targets;
6. calls monitor entry code;
7. restores the editor and reports status.

The monitor uses editor tokenization/detokenization for listing text and
source-address mapping. Breakpoint and expression behavior therefore depends
on token record boundaries and TInst cursor advancement.

Machine-language procedure loading scans for selected markers and code-length
words rather than performing complete HUNK validation or 68000 relocation.
Its 68000 machine code, calling convention and HUNK assumptions are a
platform-compatibility gate. They must not be executed directly on Windows.

## Main library and language surface

The main-library token table maps instructions/functions to routines in the
same source. The library region supplies selected implementations for:

- file channels and buffered/random I/O;
- DOS devices and assigns;
- directories and path/filter handling;
- banks and bank load/save;
- screens, graphics, BOB/sprite and animation calls;
- IFF/image and packed-bitmap handling;
- strings and byte-oriented text operations;
- integer, FFP and IEEE numeric conversion;
- resources, PUZZLE and DBL dialogue;
- AREXX named ports and messages;
- custom menus and file selection.

### Strings, files and banks

AMOS uses both length-prefixed managed strings and NUL-terminated buffers.
Disk-byte cache comments and requested read sizes do not always agree; source
comment discrepancies are not proof of an actual runtime failure.

Bank and file state must be kept separate from program text and runtime
string storage. `Bnk.Reserve` replaces a same-number bank before allocation;
allocation failure does not restore the old bank. Raw addresses and packed
streams are not established as universally validated inputs.

Amiga devices and assigns require explicit Windows mappings if compatibility
is selected. Existing AMOS applications may refer to device names and ASSIGN
paths, but low-level filesystem behavior must not be silently reproduced.

### Numeric representation

Motorola FFP and IEEE formats have separate register/library paths. Integer,
hex, binary, single- and double-precision text formatters use different
representations.

The double formatter shifts/scales values, selects decimal or exponent mode
and writes digits. The parser accumulates integer/fraction digits and an
decimal exponent. Infinity/NaN, sign, rounding and exponent boundaries need
runtime verification; the source's all-ones exponent and sign-bit checks do
not establish complete modern IEEE behavior.

FFP conversion and integer/division wrappers retain separate edge cases:

- signed division/remainder uses unsigned helpers and does not establish an
  explicit zero-divisor guard;
- selected multiplication/carry paths update different saved addresses;
- single-precision min/max and comparison register order is locally disputed;
- exact rounding, range and textual formatting have not been target-tested.

### Resources, PUZZLE and DBL

PUZZLE is a resource-bank structure, not an embedded AMOS BASIC application.
It can contain graphics, messages and length-prefixed DBL Interface programs.
A dialogue channel connects resource/program text, variables, a buffer, a
screen and zones. DBL is a source-traced Interface/dialogue language, but its
abbreviation expansion is not established.

`RESOURCE UNPACK` resolves a positive one-based image number and uses the
packed-bitmap path. The original file selector uses dialogue and filesystem
machinery. Complete resource layouts, malformed-resource behavior and DBL
terminology remain open.

### AREXX

The traced AREXX path uses a named message port, `rexxsyslib.library`,
optional pending messages and replies. Close replies/drains pending messages
before releasing the port and library.

AREXX is an interoperability candidate rather than an approved Windows
protocol. A typed Windows transport or service bridge requires a separate
scope decision.

### Menu subsystem

The custom menu model includes:

- linked menu nodes and branches;
- menu objects, item state and zones;
- layout, drawing and open-level state;
- mouse/keyboard selection;
- stored `ON MENU` callbacks;
- saved/restored screen rectangles;
- AMAL freeze/unfreeze and monitor patch interactions.

The custom engine is not assumed suitable for Rusty Windows. A custom
graphics renderer may remain appropriate for BASIC program output, while the
Editor/Debug host UI may use native controls. Native Intuition analysis is
not a menu implementation decision.

Deferred questions include:

- why AMOS did not rely more heavily on native Intuition menus;
- which visual and timing features require custom behavior;
- how Windows controls compare;
- where custom rendering is justified;
- whether native substitutions are acceptable;
- when omission/deprecation is preferable.

## Graphics subsystem

The Graphics external entry table dispatches startup/shutdown, collision,
BOB, screen, Copper, block, zone/window, hardware-sprite and AMAL operations.

### BOBs and collisions

BOB records contain image/mask data, hotspot, position, movement limits,
active state, owner screen, priority links, decoration capture and AMAL links.
BOBs are ordered linked records.

Hard collision state packages enable, sprite-mask and comparison fields.
The BASIC-visible collision helpers distinguish BOB/BOB, BOB/sprite,
sprite/BOB and first/indexed modes. Soft collisions may use mask-aware
Blitter operations.

Rust should model typed rectangles, optional masks and stable priority. It
should not reproduce custom-chip register packing or collision mechanics.

### Screens, Copper and windows

Screens retain logical/physical plane pointers, double-buffer views, palettes,
zones and display offsets. Copper records bind Amiga hardware timing and
display instruction state to observable screen modes.

Text windows retain open/move/size/delete state, cursor, clipping, border,
title, saved interior, scrolling and PEN/PAPER/INVERSE/SHADE/UNDERLINE state.
Overlapping-window redraw is AMOS-managed.

### Sprites and AMAL

Hardware-sprite data uses 64 activation records and CHIP buffers. The source
sorts, activates and updates direct/shared sprite slots and mouse/VBL
relationships. AMAL channels and VBL coordinate deferred BOB, screen, sprite,
palette and double-buffer updates.

Windows can use frame/event/timer coordination rather than Copper timing,
interrupt vectors or custom sprite registers.

### Memory and rendering ownership

The module allocates FAST/CHIP structures and buffers, sprite/display buffers,
decoration capture, block/compressed-block data, fonts, patterns and PAINT
state. The source proves allocation and cleanup paths, but pointer/register
conventions are Amiga implementation details. Rust should use typed,
RAII-managed state and explicit renderer/device resources.

## Editor/host and BASIC program viewport

The project direction is to preserve a separate Editor/Debug component and
separate BASIC program viewport. Console-only BASIC applications require an
interactive Windows console/terminal viewport.

The standalone editor/debugger should preserve AMOS editor modes and full
debug behavior. It may use Windows-native host UI where appropriate, while
BASIC program-screen menus and graphics remain custom/graphics-oriented
candidates subject to approval.

## Compact extension

`PACK` encodes a screen rectangle into a `Pac.Pic.` data bank. `SPACK` adds a
90-byte screen definition containing dimensions, display fields and palette.
The bitmap record is separate.

X handling uses byte-sized pixel groups. The default rectangle upper bound is
10000 rather than unlimited. Packed estimates select candidate tile heights.
Bank reservation replaces a same-number bank before allocation; failed
allocation does not restore the old bank.

`UNPACK` delegates to the main-library bitmap unpacker:

- with AUTOBACK off, unpack once to the current screen;
- with AUTOBACK/double buffering, coordinate two unpacks and check the latter
  result;
- unpack-to-screen creates a screen before decoding and does not locally
  roll it back after a decode failure.

Editor and monitor resource images use the shared main-library unpacker, but
that fact does not prove Compact must be loaded.

Packed stream and in-memory bounds, malformed data, partial placement,
estimate correctness and failed screen creation remain to be tested.

## IO Ports extension

Serial, printer and parallel commands use main-library device helpers to
create ports/request records, open devices, submit requests and release
resources.

Serial and printer sends use asynchronous `SendIO`; `PARALLEL SEND` uses
synchronous `DoIO`, despite selected Help text. Both record families wait for
a prior request but do not consistently expose or check that wait's error.
`CHECK` returns zero for pending and -1 for complete or absent operation.
`ABORT` requests cancellation and waits but does not prove cancellation.

### Printer

`PRINTER OPEN` closes the cached main-library `LPRINT` handle before opening
`printer.device`. `PARALLEL OPEN` also closes that handle. Printer open may
modify a named printer task's assumed DOS requester field. Explicit close and
reset/end paths do not restore it identically.

`PRINTER DUMP` uses the current RastPort, a temporary 32-colour map, source
rectangle and destination settings with a synchronous printer request.
Editor/block printing uses a configured DOS stream instead, distinct from
the graphics printer-device and Intuition requester paths.

### Parallel

The traced parallel send/output/status path shares numeric commands and
device request fields that also correspond to `PRD_RAWWRITE` and
`PDCMD_QUERY`. Actual `parallel.device` behavior and status meanings need
target verification.

Deferred work includes COM/serial mapping, virtual parallel input/files,
Windows printing, parity, short reads/writes, cancellation, async buffer
lifetime, close/restoration and requester interaction.

## Music extension

The Music extension shares four original audio voices among normal music,
effects, waves/envelopes, samples, tracker/MED playback and speech.
The music VBL advances normal music/envelope and tracker activity; separate
sample interrupts manage chunks, looping and queued swaps.

PAL/NTSC timing, DMA, interrupt vectors, CIA/LED/filter bits and audio
registers are Amiga implementation dependencies, not requirements to emulate
hardware.

The Music label list contains 109 named routines, with slot 1 intentionally
empty because `Lib_Empty` advances the count. Its values are 0 and 2-109.
The historical and Windows-generated label lists match it. These indices are
library routine slots, not Amiga OS LVO offsets.

### BASIC surface

- Normal music: MUSIC, MUSIC OFF/STOP, MVOLUME, TEMPO, VOICE, VUMETER, MUBASE.
- Notes/effects: BELL, BOOM, SHOOT, PLAY/PLAY OFF, VOLUME, NOISE TO,
  SAMPLE TO, WAVE TO, SET WAVE, DEL WAVE, SET ENVEL, LED ON/OFF.
- Samples/files: SAM BANK/LOOP/PLAY/RAW/SWAP/STOP, SLOAD, SSAVE.
- Tracker: TRACK LOAD/CHECK/STOP/LOOP/PLAY.
- MED: MED LOAD/CHECK/STOP/PLAY/CONT/MIDI/CLOSE.
- Speech: SAY, SET TALK, TALK STOP/MISC, MOUTH READ/WIDTH/HEIGHT.

### Normal music and notes

Normal music uses up to three stacked four-voice states. MUSIC STOP clears
voice counters and can allow a previous state to resume; MUSIC OFF clears the
active state and stack.

MUSIC accepts a song index, MVOLUME scales stacked voice volumes, VOICE
selects voices and TEMPO updates active music. TEMPO accepts 0-100 in source
while Help describes 1-100.

VUMETER reads and clears stored volume bytes rather than measuring output
audio. MUBASE returns the extension data-zone address rather than the active
music-table pointer.

PLAY/BELL/effects and wave/envelope state share voice resources. PLAY OFF
acts through active envelopes and is not equivalent to stopping every sample
DMA path.

### Samples

SAM BANK selects banks 1-16; reset selects bank 5. SAM PLAY uses bank data,
SAM RAW uses a direct address and SAM SWAP queues replacement data. Samples
can loop, stop and be replaced asynchronously.

SAM SWAPPED can return 1, 0 or -1 according to interrupt-enable, pending
address and position state, differing from a simple binary Help description.

SLOAD and SSAVE use already-open AMOS file channels and can expose raw memory
addresses. Short I/O counts and negative/overflow computed lengths are not
adequately reported.

### Tracker

TRACK LOAD reads a module into a bank named `Tracker ` and stores a selected
bank. TRACK PLAY resolves a bank/address, checks the preceding bank-name
bytes and initializes tracker state. It ignores the optional starting-pattern
argument despite Help description.

Initialization scans 128 position bytes and writes computed sample locations
without complete module-bounds validation. TRACK LOOP sets a persistent
loop flag. TRACK STOP changes audio volumes/DMA but does not disable all
audio interrupts or clear every request.

### MED

MED LOAD opens `medplayer.library`, selects a bank, reads a module and checks
`MMD0`/`MMD1` before relocation. MED PLAY checks the bank name and starts the
external player. MED STOP retains a continuation address while MED CONT uses
it.

The external MED library's complete contract and license/provenance are not
established by the AMOS source. Bank replacement, file seek failure,
relocation result and pointer lifetime remain incomplete.

### Speech

SAY opens translator/narrator services. Ordinary text is translated to
phonemes; a leading `~` may select direct phonemes. The second SAY argument
controls synchronous/asynchronous submission. SET TALK and TALK MISC change
voice settings; MOUTH READ obtains mouth data and the width/height functions
read cached bytes.

Windows speech synthesis, direct phonemes and mouth data require separate
compatibility decisions.

## Requester extension

REQUEST ON, OFF and WB set a routing flag; they do not themselves show a
requester. Graphics startup hooks Intuition `AutoRequest` and, when available,
`EasyRequestArgs`, retaining saved vectors for restoration and fallback.

The routing modes distinguish:

- suppressed/front-state cases;
- AMOS-requester display;
- saved-system-vector fallback;
- Workbench-open versus closed behavior.

The AMOS route freezes AMAL, uses a dedicated screen and keyboard/mouse zones,
and returns 0 or -1-style state. The saved-system route calls the previous
Intuition vector and restores the front state.

Unverified questions include hook order, null IDCMP pointers, nested requests,
disk-change behavior, monitor interaction and printer/system dialog overlap.
Requester mode is distinct from the custom menu engine and main-library file
selector.

## Compiler

The compiler is a separate extension with source preparation, token handlers,
configuration, routine linking, relocation and standalone/AMOS-format output.

Compiled programs and interpreted programs share some language behavior but
not execution representation. The compiler emits DATA entries, helper calls,
machine-code trampolines and resource/bank references.

### Compiler startup and output

Standalone output uses separate program, library, relocation and resource
hunks. AMOS-format output embeds compiled code as a procedure and patches
program headers. Hunk and relocation streams are not a portable Windows object
format.

The standalone loader performs program/library relocation and reads resources,
banks and startup fields. Source-traced concerns include unchecked decode
results, allocation-failure stack paths and relocation scanning beyond
recorded table bounds.

### Compiler configuration and control

The compiler configuration uses a `CCt1` signature and length-prefixed records.
Human-readable labels do not determine every entry index; the settings string
is entry 73.

`Step`, `Conf`, `Cont` and `Stop` are case-sensitive control strings.
Stop/continue assume an appropriate suspended compiler session. `SET STACK`
is source-marked unfinished and does not store a value in the traced handler.

### Compiler findings

- source access can use RAM, disk-backed windows or include-source paths;
- output starts in RAM and can switch to disk-backed storage;
- copy helpers operate in words and have odd-remainder alignment assumptions;
- routine loading builds address/offset tables and redirects selected IDs;
- standalone and AMOS output have explicit alignment and terminator behavior;
- standalone/libray relocation sections and resource sections need separate
  bounds verification;
- `AMOS.library` and mouse-bank headers are not all locally validated;
- dialog/input-only resource banks have differing construction and seek paths;
- machine-code procedures use a register trampoline and copied 68000 procedure
  bytes;
- `COMPCALL` explicitly reports that AMOS 1.3 compiled procedures cannot run
  under AMOSPro;
- `COMP OPTIONS` and `COMP TEST` handlers do nothing.

## Compiler and bank compression

PPLOAD/PPSAVE use external PowerPacker library facilities. SQUASH/UNSQUASH use
the separate built-in Squasher; the formats must not be assumed interchangeable.
Rusty Windows will not use PowerPacker logic until an implementation with a
license permitting the intended use is identified. A suitable open-source
alternative may be evaluated, but is not yet selected or approved.

A PowerPacker bank file has a 16-byte `PPbk` header, followed by a PowerPacker
header and compressed payload. Ordinary banks and sprite/icon banks have
different serialization. PPSAVE defaults efficiency to 2 and accepts 0-4.

Source-traced concerns include negative/omitted-number handling, sprite/icon
zero-count palette behavior, unchecked seeks, Squasher pre-scan semantics,
bit-writer bounds and Unsquasher source/destination bounds.

`PPBASE` and compiler extension declarations include version differences that
require source/build verification. The annotated third-party PowerPacker
headers are omitted from this distribution because redistribution permission
has not been verified.

## Verifier artifacts and program files

Logical entities include:

- tokenized program source;
- combined INCLUDE source and source-position records;
- 27-slot alternate verifier/token tables;
- TablA structure/procedure/name records;
- relocation streams;
- equate cache and resolved offsets;
- variable/array/procedure/label records;
- nested runtime-state copies;
- main/global and procedure-local storage;
- program-bank payloads;
- object streams and final compiled outputs.

The original layouts are 68000 source evidence, not preferred Rust layouts.
The complete cross-source file-type and read/write register remains incomplete.

## Preliminary file/representation register

| Representation | Direction in traced paths | Purpose and limitations |
|---|---|---|
| AMOS program file | Read/write | Header, tokenized source and delegated bank payload. Full bank subformats remain open. |
| INCLUDE program file | Read | Recognized header/source bytes for combined source and include mapping. |
| Equates text | Read | Cached configured values/type lookup. |
| AMOS bank payload/file | Read/write | Ordinary/sprite/icon and program contexts. Complete round trips and type coverage remain open. |
| Compact packed picture/screen | Created/read in memory and banks | Bitmap/screen data consumed by shared unpackers. Persistence uses bank I/O. |
| Tracker module | Read | Tracker bank load; complete format validation is not established. |
| MED module | Read | MMD0/MMD1 check and external relocation; complete format is unverified. |
| SLOAD/SSAVE bytes | Read/write via open channels | Raw sample or memory transfer, not a general audio file format. |
| Editor sample data | Read | Configured sample bank loaded through bank services; load status is not reported in one helper. |
| Monitor HELP map/text | Read | Configured map and text resources. |
| IFF/ILBM chunks | Selected read/write | Image, screen and palette behavior is only partially traced. |
| PUZZLE/DBL resources | Bank/resource read | Graphics, messages and Interface programs; complete formats and DBL acronym remain open. |
| HUNK/68000 procedure data | Read on editor/compiler paths | Selected marker and length handling, not complete executable validation. |
| Compiler object program | Write and later consume | Standalone or AMOS-format output. |
| Copper/hardware-sprite records | In-memory Amiga display state | Not required portable file formats or Windows layouts. |

## Static findings requiring target verification

The following are source observations, not confirmed runtime failures:

- startup and stack reservation do not validate every result;
- 68000 word/byte and signed/unsigned comparisons differ across routines;
- array size and cumulative product checks can be incomplete;
- procedure/local counts, `DBRA` counters and word arithmetic can wrap;
- `InStruc` byte storage and empty-string stack behavior need runtime checks;
- numeric overflow, zero divisors and FFP/IEEE condition codes need target
  verification;
- FFP/double text formatting, rounding, exponent, infinity/NaN and sign
  behavior may differ from modern expectations;
- string compaction can replay or restart instructions;
- PRINT, palette, FADE and polygon wrappers have possible state/return mismatches;
- menu lookup, state swap and callback behavior may differ from Help or intent;
- Verif source-size, table, relocation and INCLUDE buffers need bounds tests;
- nested run/test cleanup and callback state need target verification;
- detokenization and TInst may advance past malformed/truncated token records;
- editor commit may reject 510-byte and 256-byte boundary states differently;
- machine-language procedure loading must not be assumed a valid Windows code
  loader;
- bank reservation can replace old data before allocation/load success;
- IFF, packed-picture and packed-stream bounds are incomplete;
- serial status/parity and parallel command ambiguity need device tests;
- printer, device and async buffer lifetimes need target verification;
- tracker module initialization and MED continuation need format/runtime tests;
- music pointer-update windows, shared-voice timing and sample swap timing need
  Amiga or emulation traces;
- requester hooks need front-state, nested, null-input and Workbench-state tests;
- compiler relocation, hunk lengths, loader fields and resource copies need
  reproducible build tests;
- third-party and external software assets require individual license and
  provenance review.

## Deferred Windows compatibility decisions

The following decisions remain subject to user discussion and scope approval:

- separate Editor/Debug and BASIC program viewport responsibilities;
- interactive terminal viewport for console-only BASIC programs;
- Unicode, text encoding and numeric formatting compatibility;
- legacy machine addresses and `CALL`/`STRUC` alternatives;
- AMIGA DEVICES, ASSIGNS and directory listings;
- menu architecture: custom graphics menus for program output versus native
  controls for editor/host UI;
- custom menu visual behavior and acceptable native substitutions;
- Windows-native audio, mixing, scheduling and voice semantics;
- speech engine, direct phonemes and mouth-data behavior;
- tracker/MED module support and external player replacement;
- raw sample address and bank/address ownership;
- serial, parallel and printer abstractions;
- AREXX interoperability transport;
- 68000 machine-code procedure support/deprecation;
- icon migration and Windows shortcut/metadata equivalents;
- open-source graphics/audio alternatives, requiring separate license,
  provenance and integration review;
- migration of AMOS compiler test/diagnostic facilities.

Do not silently remove or replace non-native behavior. Source-traced
BASIC-visible behavior is the compatibility target. Platform changes require
the repository compatibility gate and explicit implementation approval.

## Product history and provenance context

The product-history appendix records reported origins and release context for
AMOS, AMOS 1.0-1.3, AMOSPro, compiler and later AMOS-related products.
The historical dates and product relationships remain working research:

- AMOS BASIC/The Creator dates and ownership records require separate source
  review;
- AMOS Pro 2.0 and update histories are incomplete in a few places;
- compiler and source-compatibility claims need local release/build evidence;
- later AMOS products and redevelopment history should not be inferred from
  the selected source alone.

The reference-source README contains a boot-screen notice request. The MIT text
applies to the designated distribution; each third-party file, binary and
external library must be checked individually before reuse.

## Outstanding work

The post-annotation Amiga OS/ROM/hardware audit and complete file-direction
register remain outstanding. Future work should prioritize:

1. completing unannotated source blocks selected by the user;
2. auditing Amiga OS calls actually used and hardware/I/O accesses;
3. compiling exact BASIC-visible behavior and Windows alternatives;
4. testing representative valid and boundary programs;
5. validating generated/build artifacts and source provenance;
6. checking every third-party or external library license;
7. discussing each compatibility gate before implementation.

No runtime test or implementation decision is introduced by this summary.
