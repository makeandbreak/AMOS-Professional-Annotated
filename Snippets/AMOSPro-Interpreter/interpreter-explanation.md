# AMOSPro interpreter library

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and evidence

This is a static, source-traced analysis of the annotated
\+ILib.s.txt, cross-checked against the
designated original \+ILib.s and
selected related modules. It maps the file's responsibilities and highlights
questions for later tracing. It is not a complete command reference, a
runtime test, or approval to convert the interpreter or select a Windows
architecture. Named labels and routine headings provide stable landmarks
within the annotated copy; exact line positions may change when annotations
are edited.

The original file has its own MIT license and copyright notice for Europress
Software and Francois Lionet. The reference repository's
README describes the source
distribution and requests a boot-screen notice. This document independently
describes the source; it does not establish licensing for other files or
third-party material.

## Where the file fits

The main library includes `+ILib.s` at the beginning of its `C_Lib` routine
area (original inclusion).
It starts the shared library-entry numbering, declares many numbered entries,
and supplies interpreter handlers and helpers. A declaration reserves an
entry; it does not necessarily supply an implementation. Some entries are
installed from other modules, while others are reserved for the compiler or
other loaders. Some indexed entries represent data rather than callable
routines (entry map).

The main-library analysis
describes the token table and library structure. The
verifier analysis describes
program preparation and the transition to execution. Neither an AMOS
library entry nor its register convention is a Windows API.

```mermaid
flowchart TD
    Caller[Editor / monitor / startup / BASIC RUN] --> Verify[Verifier and run setup]
    Verify --> Start[New_ChrGet: initialize runtime state]
    Start --> Source[Tokenized source]
    Source --> Tokens[Token table]
    Tokens --> Handler[Instruction handler]
    Handler --> Expression[Expression evaluator]
    Handler --> Services[AMOS libraries, extensions and OS]
    Expression --> Outcome[Result or error]
    Services --> Outcome
```

This is a simplified relationship, not a complete call graph. Handlers can
change the source cursor, enter callbacks, restart an instruction, or
transfer through error handling rather than returning directly to the loop.

## Initialization, dispatch and shared state

`Init` supplies the main-library identity and version. `DefRun1`, `DefRun2`
and `DefRunAcc` reset different parts of display and runtime state; the
normal reset can remove screens and other graphics state, invoke cleanup
callbacks and create a default screen. Extension screen initialization is
also dispatched through callbacks. Exact cleanup and display effects depend on
the called subsystems
(initialization,
normal reset,
accessory reset).

The verifier transfers to `New_ChrGet`. It restores the interpreter stack
baseline, reserves loop/procedure stack space, opens the selected math
libraries, initializes DATA-related state and starts the token loop. `A6`
advances through tokenized source, `A4` addresses the main token table, and
`A3` is used for interpreter expression, loop and procedure state. `A5`
addresses shared runtime data. These are execution conventions, not
independently owned objects
(startup and loop).

The loop consumes a line header and token words. A zero token ends a line;
a zero line header ends the source. A token-table word selects a handler
address, which is called. `SetChrPatch` can redirect dispatch through a
monitor hook. The code does not perform local bounds checks on the table
lookups; that observation is not proof that ordinary verified programs can
produce an invalid index
(patch,
dispatch).

Extension instructions and functions have separate entries for old and
AMOSPro II calling paths. Argument collection can occur through shared
parameter helpers, while extension-specific behavior remains in the
extension. `Open_MathLibraries` selects precision-dependent values and
routine tables; the float-swap and cache-maintenance mechanisms are
Amiga-specific
(extension dispatch,
math setup,
parameter helpers).

## Periodic work, errors and control flow

`Test_Normal` enters the forced test when the relevant pending update bit is
set. `Test_Force` coordinates cyclic system work, dialog and menu checks,
break handling, screen and animation updates, and other pending actions.
`Test_PaSaut` sets a no-jump flag around the normal test; that flag suppresses
some dispatches, not every possible side effect or error
(tests,
forced test).
`ON MENU`, `ON BREAK` and `EVERY` can transfer into BASIC control flow
(menu,
break and timer).
Callback timing, nested execution and nonlocal exits need particular care in
future behavioral tests.

Named error entries select error numbers and enter shared runtime handling.
The handler interacts with callbacks, patches, `TRAP`, `ON ERROR` and
`RESUME`, with eligibility depending on the error and current state. An
error is therefore not always a simple return from the current handler
(error entries,
error handling,
`ON ERROR` and `RESUME`).

The file implements interpreter-side `RUN`/`PRUN`, editor calls, conditionals,
loops, procedure calls, subroutines, labels and branches. Loop and procedure
frames, the current source cursor and local/global variable areas interact;
they should be traced as a lifecycle rather than treated as independent
keyword handlers
(RUN,
FOR/NEXT,
WHILE/DO,
IF/GOSUB,
procedures,
GOTO/ON).

## Expressions, values and storage

`New_Evalue` collects operands, saves pending operators and values on `A3`,
and dispatches operators according to encoded token ordering. The current type
is carried in `D2` and its value in `D3`/`D4`. Helpers reconcile numeric
types, invoke the selected floating-point implementation and compare
length-prefixed byte strings. Verification normally constrains expressions;
runtime handlers do not locally validate every token, type, address or length
(evaluator,
operators,
`Compat` and string comparison).

Variable access resolves local or global storage and supports scalar and
array values. `DIM` evaluates inclusive upper bounds and allocates an array
header and elements; `GetTablo` resolves indexed access. The element size
depends on the value type and selected precision. `DEF FN` and `FN` associate
a definition with a variable and evaluate arguments against formal parameters.
`SORT` and `MATCH` use array metadata and shared comparison code
(variables,
`DIM`,
array access,
functions,
`SORT`/`MATCH`).

Strings use a word-sized byte length and managed storage. `Demande` checks
space against the variable/array boundary and can invoke `Menage` to compact
strings. If pointers move, an instruction may be restarted, making
side-effect ordering relevant. `LEFT$`, `RIGHT$` and `MID$` include both
expression and assignment paths
(allocation and restart,
compaction,
substring operations).
The original byte-oriented operations do not by themselves define the
future Unicode behavior.

Single-precision paths use Amiga fast floating point (FFP); double paths use
the selected IEEE double libraries. The ending section includes conversions,
comparisons, arithmetic wrappers and angle conversions. Their register and
operand conventions must be checked per operation, not inferred from a
single wrapper
(setup,
conversion,
comparison,
angle wrappers).

## BASIC-facing interfaces and dependencies

| Area | Interpreter-side responsibility | Boundary |
|---|---|---|
| DATA and files | `DATA`, `READ`, `RESTORE`, `FIELD`, `INPUT` and `PRINT` manage cursors, values and output chunks. File paths ultimately use DOS helpers, including `Seek` and `Write`. | DATA, FIELD, INPUT, PRINT |
| Graphics | Palette and fade handlers prepare parameters; polyline and polygon paths use the current screen/RastPort and other graphics routines. | palette, fade, polygon |
| Animation and bits | Channel mapping, bit operations and AMAL-related entry points connect token evaluation to existing AMOS subsystems. | channels, bits, AMAL |
| Addresses and structures | `CALL`, equate and `STRUC` paths expose machine-oriented addresses, cached field offsets and typed memory accesses. | `CALL`, `STRUC` |
| Resources and conversion | `VAL` shares a number parser with input; resource selectors use message tables and the system path. | `VAL`, resources, parser |
| Menus | `MENU KEY`, `ON MENU`, menu definition/deletion, flags and menu procedure dispatch connect BASIC and the menu subsystem. Rendering, input and background handling extend beyond this file. | menu entries, menu lookup, menu procedure |

These are subsystem boundaries, not complete specifications. OS-facing
examples include Exec library opens, `dos.library` file calls and
`graphics.library` area routines. AMOS vector macros and extension calls are
distinct from direct OS library calls. Debug-only paths can additionally
touch Amiga-specific diagnostics. A complete OS and hardware dependency
inventory is deferred to the separately decided post-annotation audit.

## Static findings requiring verification

The following are source observations or possible defects, **not confirmed
AMOS runtime behavior**. Reachability through verified BASIC, effects of
called helpers, build configuration and error handling must be checked before
making compatibility decisions:

- Startup does not test the result of `Stack_Reserve` before using its
  pointers; the source's failure branch is commented out
  (startup).
- `DIM` checks non-final cumulative products but not the final product at
  the same point; subsequent size arithmetic can wrap. A procedure-variable
  clear loop also has a potentially problematic two-byte count
  (DIM,
  procedure setup).
- Numeric operations have different overflow and zero-divisor behavior
  across paths. For example, the traced integer `MOD` loop does not locally
  reject a zero divisor. Floating comparison argument order is unresolved
  because local single-precision references disagree; FFP division ordering
  and double angle wrappers also need target verification
  (multiplication,
  `MOD`,
  comparison,
  angle wrappers).
- `FN` saves the formal type in `D1` but conversion helpers can overwrite it
  before the double-value store decision. String `MIN`/`MAX` compares
  restored registers rather than the string-comparison indicators
  (`FN`,
  `MIN`/`MAX`).
- `SORT` and `MATCH` load a second longword even for four-byte array
  elements; a read can extend beyond the final element
  (`SORT`,
  `MATCH`).
- A PRINT string chunk's `DBRA` loop can copy 121 bytes with its initial
  count of 120. `Plt` calls integer-to-float conversion for ordinary type
  bytes 1 and 2, while the verifier constraints and effect are unresolved
  (PRINT,
  palette helper).
- The local `FADE` duration branch rejects zero but does not itself reject
  negative values. Polygon area calls restore `D0`, hiding their returned
  status from this caller
  (fade,
  area calls).
- `MnDim`'s direct-index path does not locally set `A2`, although a
  `MENU KEY` caller subsequently uses it. Valid-source reachability is
  unestablished
  (caller,
  lookup).
- `STRUC` byte assignment appears to store the doubled type index instead
  of the evaluated value. An early `STRUC$` empty-marker path appears to
  return with a saved address still on the CPU stack
  (numeric write,
  string write).

The annotated file records additional input-length, array, literal,
stack, arithmetic and callback edge cases. The list above is a navigation
aid, not a complete defect inventory.

## Deferred compatibility and test questions

1. Trace representative verified programs through expression evaluation,
   mixed types, procedure frames, instruction restarts and error callbacks;
   compare externally visible results with an identified AMOSPro version on
   the user's Amiga or legitimate emulation.
2. Compare integer boundaries, division and modulo by zero, FFP versus
   double conversions and comparisons, and angle handling. Record precision,
   operand order, error results and the tested math-library versions.
3. Exercise array bounds and dimensions, string lengths and compaction,
   `FN`, `MIN`/`MAX`, `SORT`/`MATCH`, `INPUT`/`PRINT`, and the identified
   edge paths where safely reproducible. Keep malformed token streams
   separate from normally verified programs.
4. Trace host-facing graphics, file, extension, resource and event paths
   before proposing Windows equivalents. Address-based `CALL` and `STRUC`,
   hardware-specific behavior and executable extension ABIs require
   explicit compatibility discussions; do not silently substitute or omit
   them.
5. Menu architecture remains deferred. The agreed future menu overview must
   cover BASIC surfaces, nodes/zones, rendering, input, callbacks, backgrounds
   and Amiga dependencies, then discuss native controls versus custom
   behavior and possible deprecation or omission. This file analysis does not
   authorize menu conversion or select an implementation.
6. Preserve the existing decisions for separate editor/debug and BASIC
   viewport responsibilities, and the required interactive terminal viewport
   for console-only BASIC programs. Numeric text modes, Unicode semantics,
   floating compatibility and safe handling of legacy addresses need their
   own scoped discussions.

The current decision log is the
authority for agreed decisions and deferred work. No new implementation
decision is made by this analysis.
