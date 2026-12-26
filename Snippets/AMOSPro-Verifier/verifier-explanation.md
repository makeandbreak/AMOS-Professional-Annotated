# AMOSPro verification and program source management

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

**Status:** Static source trace of the annotated module, cross-checked against
the designated original source and selected callers. It is not a runtime test,
a complete audit of `+Verif.s`, or an approved Rusty Windows design.

The annotated copy, \+Verif.s.txt, covers
more than syntax checking. It prepares tokenized source, validates the
program's structure and references, measures variable storage, reads and
writes program files, and connects verification to run/test state. The
designated source is \+Verif.s.
Assembly labels and addresses below refer to the annotated copy unless noted.

## Where it fits

`+Verif.s` is registered as an internal AMOS library module: the
internal-entry table exposes routines
including `Prg_RunIt`, `Prg_TestIt`, `Prg_Load`, `Prg_Save`, `PTest` and
`SsTest`. The offsets are AMOS dispatch entries, not a Windows API.

The usual run path enters `Prg_RunIt`, which saves any previous program
context, selects the new program's banks/source, clears runtime state, calls
`PTest`, initializes normal or accessory/PRUN display state, and transfers to
the interpreter. `Prg_TestIt` uses the same preparation and verification but
then restores the prior context rather than starting the interpreter.
`VerDirect` is a separate direct-mode path.

Examples of callers confirm that this machinery is shared rather than
editor-only:

- Startup loads the selected program and calls `Prg_RunIt`
  (`+B.s.txt`).
- The editor invokes the run and test entries
  (`+Edit.s.txt`).
- The monitor launches the current program through the run entry
  (`+Monitor.s.txt`).
- The compiler shell loads and starts a program through the same entries
  (`+CLib.s.txt`).
- BASIC `RUN`/`PRUN` paths dispatch through the registered `+ILib` entries
  (`+ILib.s.txt`).

```mermaid
flowchart LR
    Caller[Startup / editor / monitor / compiler shell] --> Load[Prg_Load]
    Load --> Program[Program structure: tokenized source and banks]
    Caller --> Run[Prg_RunIt]
    Caller --> Test[Prg_TestIt]
    Run --> Context[Save/select program runtime context]
    Test --> Context
    Context --> Prep[PTest]
    Prep --> Includes{INCLUDE lines?}
    Includes -->|yes| Combined[Combined source plus source-map records]
    Includes -->|no| Original[Original program source]
    Combined --> Verify[SsTest: scan, record, relocate]
    Original --> Verify
    Verify --> Procedure[Verify each recorded procedure]
    Procedure --> Ready[Variables, compatibility and runtime token tables]
    Ready --> TestRestore[Prg_Pull for TEST]
    Ready --> RunInit[Normal / accessory / PRUN initialization]
    RunInit --> Interpreter[Interpreter entry; normally does not return]
    Program --> Save[Prg_Save: header, source and delegated bank save]
```

This is a source relationship, not a complete call graph. Dashed or
runtime-unverified behavior is called out separately below.

## Program loading, testing and running

### Program files

`Prg_Load` opens the named file through `D_Open`, reads a 16-byte header and
four-byte source length, recognizes an AMOS 1.3 or AMOSPro prefix, resizes the
text buffer according to its input mode, reads the tokenized source, and asks
the bank subsystem to load the following bank data. It counts traversed source
lines and records the program name and format/math state
(`Prg_Load`).

`Prg_Save` writes the selected 16-byte header, the four-byte source length,
tokenized source up to—but not including—the zero-word terminator, and then
delegates bank output to `L_Bnk.SaveAll`
(`Prg_Save`). The header carries
the tested/modified marker and, for AMOSPro, the math flags. This routine does
not validate a filename extension. The bank encoding is outside this
module-level trace.

#### Extension-created banks and program files

The Compact extension writes
packed pictures to a `Pac.Pic.` data bank; the
Music extension also uses banks for
samples, normal music, tracker and MED data. These are relevant to program
files because `Prg_Save` selects the program's bank list and delegates it to
`Bnk.SaveAll`, which writes an `AmBs` collection marker, a word count and
each listed bank through `Bnk.SaveA0`. `Prg_Load` selects the program's bank
list and delegates the data following its source to `Bnk.Load`.
Save delegation,
bank writer,
load delegation

This establishes the connection to the bank subsystem, not a complete
round-trip specification for every bank type or an assertion that all
original resource formats use the Compact picture codec. Bank encoding,
replacement and failure handling remain outside this verifier trace.
Compatibility with saved program banks needs its own format tracing and
Amiga comparisons.

### Run and test wrappers

`Prg_RunIt` first rejects a program already in the nested run chain. Otherwise
it calls `Prg_Push`, selects the program's banks, invokes optional hooks,
clears runtime variables, and calls `PTest`. It saves the resulting
compatibility and math flags in the program structure. A successful path
selects normal or accessory/PRUN initialization and tail-jumps into the
interpreter. Its early results are `-1` for an already-running program and
`0` when saving the preceding runtime state fails; normal execution does not
return through this routine
(`Prg_RunIt`).

`Prg_TestIt` checks the same run chain, pushes context, selects banks, clears
runtime state and calls `PTest`. After successful verification it calls
`Prg_Pull` and returns zero; it does not enter the interpreter. It also
returns zero if saving a prior context fails, so those two outcomes are
indistinguishable at this interface. Verification errors transfer to the
installed error handler rather than returning normally
(`Prg_TestIt`).

For nested program calls, `Prg_DataSave` copies the shared `DebSave`–`FinSave`
data-zone and records the registered `CLEARVAR` cleanup nodes.
`Prg_DataNew` prepares shared fields for the nested program.
`Prg_Pull` clears outgoing runtime state and restores the preceding snapshot
through `Prg_DataLoad`, including the cleanup list and selected interpreter
patch. This saves pointer values and list-node addresses, not copies of every
referenced resource
(state routines).

`Prg_SetBanks` selects the program's bank-list and dialogue-list head fields
and its source pointer; this helper does not itself call `Bnk.Change`.
Music's registered bank-check callback can inspect the selected bank list
and compare active music-bank state when notified. The trace does not show
that a context switch automatically notifies that callback or establish what
happens to active playback during nested run/test transitions. Bank ownership,
callback timing and audio behavior require further tracing and runtime tests.
The IO Ports extension has
separate reset/end device-close callbacks; do not infer from a bank-context
switch alone that those devices are reset or closed.
`Prg_SetBanks`,
Music bank check

```mermaid
sequenceDiagram
    participant C as Caller
    participant R as Prg_RunIt / Prg_TestIt
    participant P as PTest
    participant S as SsTest
    participant I as Interpreter
    C->>R: program structure, error handler, optional hooks
    R->>R: reject recursive run; push prior state; select banks
    R->>P: clear runtime state and prepare source
    P->>P: scan INCLUDEs; select original or combined source
    P->>S: main-program verification
    S->>S: verifier token tables; pass one; pass-two relocation/callbacks
    S-->>P: verified main source and procedure table
    loop each procedure recorded in TablA
        P->>S: verify procedure in its own phase
        S->>S: scan and resolve procedure-local state
        S-->>P: measured local storage
    end
    P->>P: allocate global area; release tables; restore runtime token tables
    alt TEST path
        P-->>R: return from successful verification
        R->>R: Prg_Pull restores prior context
        R-->>C: zero
    else RUN path
        P-->>R: return from successful verification
        R->>R: initialize normal or accessory/PRUN display
        R->>I: tail transfer; normal path does not return
    end
    Note over S,R: Verification errors clean up and jump to the installed error handler.
```

## What verification does

### Preparation and phases

`PTest` clears compatibility/math flags, searches for `INCLUDE` lines, and
uses a combined source only if `Get_Includes` produced one. It allocates new
variable/string and name-table buffers, resets verifier state, then calls
`SsTest` for the main program. A nonzero return from `SsTest` requests a
repeat, including the `SET BUFFER` resize path. `PTest` retains the main
program's `TablA` and global name-table boundary, then verifies each recorded
procedure separately to measure local-variable space. Finally, it reserves
global storage, marks saved main-program names global, frees temporary tables,
restores runtime token-table entries, and checks compatibility
(`PTest`).

`SsTest` switches loaded libraries to verifier token entries, initializes a
relocation stream and a `TablA`, then scans tokenized lines. The token table
classifies each token as an instruction, operand, structure, variable,
procedure call, label, or special control form. The first scan validates
syntax/types and records variable, label, procedure, loop and structured-IF
work. At the zero-word source terminator, a second pass replays relocation
events, resolves references and invokes table callbacks. Structural errors
that can be deferred are reported after the passes
(`SsTest`).

The high-level state machine is:

```mermaid
stateDiagram-v2
    [*] --> Prepare
    Prepare --> MainScan: PTest / Phase 0
    MainScan --> Relocation: zero-word source terminator
    Relocation --> RepeatMain: SET BUFFER changed the allocation
    RepeatMain --> MainScan: SsTest returned nonzero
    Relocation --> ProcedureScan: main scan complete
    ProcedureScan --> ProcedureScan: next procedure in saved TablA
    ProcedureScan --> Finalize: no procedures remain
    Finalize --> RuntimeReady: global storage / flags / table cleanup
    Prepare --> DirectScan: VerDirect / direct-mode source
    DirectScan --> RuntimeReady: SsTest and runtime token restoration
    MainScan --> ErrorTransfer: syntax, type, structure or resource error
    Relocation --> ErrorTransfer: unresolved label/procedure or deferred error
    ProcedureScan --> ErrorTransfer: procedure verification error
    ErrorTransfer --> [*]: cleanup and jump to caller's error handler
    RuntimeReady --> [*]
```

Direct mode is not the full `PTest` sequence: `VerDirect` arranges its
buffers, points `Prg_Test` and `Prg_Run` at the editor buffer, sets `DirFlag`,
calls `SsTest`, frees temporary tables and restores runtime token entries.

### Expressions, instructions and references

- **Instruction signatures:** `VerI` verifies each argument expression,
  recording its numeric/string class and comma/`TO` separators. `VerC`
  compares that signature with the token definition and may select an
  alternative instruction form. `VerF` applies the corresponding mechanism
  to function arguments. The stack signature is 20 bytes and its recorded
  position is capped; this is a bounded verifier representation, not an
  unrestricted argument count
  (`VerI`,
  `VerF`,
  `VerC`).
- **Expressions:** `Ver_Evalue` checks operand/operator type classes and
  parentheses; it does not compute runtime values. Integer and floating
  operands share numeric class `"0"`, while strings use `"2"`. Encoded token
  order participates in operator dispatch; the verifier table alone is not a
  complete description of runtime precedence or semantics.
- **Variables and arrays:** pass one records names, type/flags, dimensions,
  scope and storage size. Array references require an existing dimension
  entry and numeric-class subscripts. The relocation pass replaces temporary
  table references with compact storage offsets
  (`V1_StoVar`,
  `V2_StoVar`).
- **Procedures:** the main scan records procedure definitions and skips
  their bodies; `PTest` later verifies each body in a separate phase. Calls
  record argument classes in the relocation stream; pass two resolves the
  procedure and checks the formal parameter classes/count
  (definition,
  call resolution).
- **Labels and control structures:** labels are kept in a name table;
  pass two resolves `GOTO`-style references. Loop, `IF`/`ELSE` and related
  structures use `TablA` entries with source position, nesting depth and
  callback. The callbacks can patch displacements or report invalid nesting.
- **Extensions and compatibility:** loaded libraries can provide alternate
  verifier token tables. AMOSPro-only forms, `INCLUDE`, equates and selected
  math/accessory features mark the program as not AMOS 1.3-compatible;
  strict compatibility mode can turn that finding into an error.
- **Embedded compiled procedures:** an AMOSPro compiled-procedure marker can
  lead to relocation of its embedded code while the containing procedure is
  scanned. This is not a full compiler invocation.

### Extension signatures: examples and limits

The extension analyses provide concrete inputs to the verifier's token-table
and signature machinery, not a substitute for tracing `VerI`/`VerF` on each
form:

| Extension | Source-table example | Verification question |
|---|---|---|
| Requester | Three parameterless `REQUEST` instructions. | Confirm acceptance and diagnostics with the extension present or absent. |
| Compact | `PACK`, `SPACK` and `UNPACK` have multiple instruction forms. | Check selected form, separator and argument diagnostics against the encoded definitions. |
| IO Ports | `SERIAL SPEED` appears twice; the final `PARALLEL INPUT$` form ends in a continuation marker before the terminator. | Parser/verifier reachability of the unusual entries is unverified. |
| Music | The `SLOAD` token signature and Help describe different argument ordering; one `SAM LOOP ON` handler reads a mask although both ON forms encode no arguments. | Compare actual tokenization and verification with Help and the handlers; do not assume either source alone proves the user-visible result. |

These are static observations. No claim is made that verification currently
accepts or rejects a particular test program without an end-to-end trace or
Amiga test.

The linked `TablA` entries have a 24-byte fixed header, with optional
entry-specific data. Linked relocation buffers encode source advances and
operation events such as variable, procedure, label and debug resolution.
Both buffer chains are temporary verifier artifacts and are released after
their callbacks have run
(`TablA`,
`New_Reloc`).

## INCLUDEs, equates and errors

`Get_Includes` scans the original tokenized source, using the source-line
traversal rules that skip closed procedures. It is not recursive. For each
`INCLUDE`, it opens the named file, accepts the recognized AMOS 1.3/AMOSPro
header prefixes, reads its declared source bytes and builds one combined
source buffer. Records retain original spans and include-line addresses so
`Includes_Adr` can map a verifier error in included text back to the original
`INCLUDE` line. The combined source receives a four-byte zero terminator
(`Get_Includes`,
`Includes_Adr`).

`Equ_Verif` resolves `EQU`, `STRUCTURE` and `_LVO`-style references against a
configured equates text file. It caches the file contents, constructs a
line-feed/name key, parses an integer value and type digit, then caches the
resolved result in the source metadata. Floating-point equate values are
rejected. These are source-described lookup conventions, not an assertion
that the format is a Windows-native configuration format
(`Equ_Verif`).

`VerErr` first restores runtime token entries, maps and frees include state,
closes the shared disk handle, frees verifier tables, disables strict
compatibility checking, and calls `Prg_Pull`. It negates the test-time error
code and jumps to the saved handler; it does not return through `SsTest`
(`VerErr`).

## Data and artifact inventory

| Logical entity | Representation and lifecycle | Producer / consumer | Evidence status |
|---|---|---|---|
| Program source | Tokenized source in a program text buffer; read from and written to an AMOS program file. Source terminator is not written by `Prg_Save`. | Editor/tokenizer and `Prg_Load` produce it; `PTest`, interpreter and `Prg_Save` consume it. | Static trace. File header and length are identified; complete bank format is outside this module. |
| Combined INCLUDE source | Allocated concatenation of original source spans and included source bytes, plus 20-byte records per include/trailing span. Freed by include cleanup. | `Get_Includes` produces; `PTest`/`SsTest` consume; `Includes_Adr` maps error positions. | Static trace. Capacity arithmetic and malformed-source bounds are not validated locally. |
| Active token definitions | Up to 27 library-slot pointers, with optional alternate verifier tables and a mode flag. Entries are exchanged for verification and restored for runtime. | Library/extension setup produces; `SsTest`, `VerI`, `VerF` consume. | Static trace; malformed alternate-table lengths/terminators are not validated here. |
| `TablA` structure table | Linked 1-KiB buffers; 24-byte entry header plus optional data; stores class, token, source position, nesting/stack state and callback. | First pass produces; `PTest` and pass-two callbacks consume. | Static trace. Intended field roles are annotated; no runtime validation. |
| Relocation stream | Linked 1-KiB buffers with source-distance bytes and typed events for variables, labels, procedures, buffer transitions and debug hooks. | First pass produces; `SsTest` pass two consumes and patches tokenized source references. | Static trace. `Out_Reloc` appends argument-class bytes without an individual capacity check. |
| Variable/name and label tables | Downward-growing name records, label records, dimension counts and storage offsets; global and procedure-local contexts are separated. | Verification creates and resolves; interpreter uses patched offsets and reserved storage. | Static trace; original table layout is not a required Rust layout. |
| Equate cache | Cached text buffer and per-reference cached value/type/flags in source metadata. | Configured equates file read by `Equ_Load`; `Equ_Verif` and structure/function checks consume. | Static trace; `D_Seek` results are not checked before their values are used. |
| Nested runtime snapshot | Allocated copy of the shared data-zone range plus addresses of `CLEARVAR` list nodes; restored on `Prg_Pull`. | `Prg_DataSave` produces; `Prg_DataLoad` consumes; `Prg_Push`/`Prg_Pull` manage. | Static trace; node-list storage has no local capacity check. |
| Program banks | Bank data follows the source in the program-file flow and is handled by bank-library calls. | `L_Bnk.Load` and `L_Bnk.SaveAll` read/write; selected by `Prg_SetBanks`. | Delegated to other modules; detailed bank formats and all read/write paths remain open. |

## Amiga-facing and implementation boundaries

This module uses AMOS-internal dispatch and helper conventions (`JJsr`,
`SyCall`, `A5_Reserve`, `A5_Free`) as well as DOS-wrapper file operations
(`D_Open`, `D_Read`, `D_Write`, `D_Seek`, `D_Close`) and bank-library
dispatches. These are not all direct Amiga library-vector calls. The
implementation also depends on shared data-zone offsets, token-table
definitions, allocator behavior, and the interpreter's expected token
encodings.

The verified BASIC-visible behavior and the legacy mechanisms must be kept
distinct. The source does not establish that Rusty Windows should copy the
68000 table layouts, relocation bytes, or pointer encodings. AMOSPro test and
diagnostic facilities are deferred migration candidates; their individual
value and required behavior need a separate user discussion before any
implementation or omission decision. No Windows replacement is selected
here.

## Source-traced risks and evidence limits

The annotated source identifies several risks to investigate, not demonstrated
runtime failures:

- `Get_Includes` allocates 16 include records but also needs a trailing-span
  record; source-length accumulation, record capacity and source bounds are
  not checked. An include-read failure can attempt to close a handle both as
  the current handle and through its record.
- Tokenized-source traversal, procedure offsets, name lengths and some table
  metadata are trusted without local bounds validation.
- `Ver_Ech` trusts the alternate verifier-table length and terminators;
  malformed metadata could make its exchange walk exceed the declared table.
- `New_Reloc` reserves buffer headroom, but `Out_Reloc` appends a byte without
  its own limit check.
- The 136-byte `Prg_DataSave` allowance covers 33 cleanup-node addresses and
  a terminator; no local check stops a longer list from exceeding it.
- `Prg_Save` routes short/failed writes to an error path that does not close
  the open file handle there. `Equ_Load` also uses `D_Seek` results without
  checking them.
- `Prg_TestIt` returns the same zero result after success and when saving an
  existing runtime context fails. Some callers also map multiple early
  `Prg_RunIt` returns to the same user-facing error.

Each item is inferred from the static instruction path and annotations.
Reachability with valid source, failure effects, and actual Amiga behavior
have not been tested. The original source remains the behavioral reference;
the annotated copy is analysis material and may not assemble.

## Follow-up questions

- Which `TEST`/diagnostic behaviors are practically valuable in Rusty Windows,
  distinct from verification required before ordinary program execution?
- Which file/header and INCLUDE behaviors must be compatible, and which
  explicit Windows path mappings are acceptable?
- Should verification produce a system-neutral intermediate representation
  rather than preserve mutable AMOS token records and relocation encodings?
- Which malformed-input cases can be tested against a legitimate AMOS
  reference environment, and which remain static-only evidence?
- What exact callback/error behavior must remain observable to editor,
  monitor and run-only callers?
- Which extension-bank files round-trip through program save/load, and what
  happens to active music or device state during run/test context switches?
- How do the unusual extension token signatures behave through tokenization,
  verification and execution on a reference system?

## Sources

- Annotated verifier and source-management module
- Designated original verifier module
- Internal dispatch table and RUN/PRUN callers
- Startup caller
- Editor caller
- Monitor caller
- Compiler-shell caller
- 21 December main-library baseline
- 24 December cumulative baseline
- Project decisions
