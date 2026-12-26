# AMOSPro Editor: source, tokens and menu state

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and reading guide

This analysis covers selected blocks of the
annotated AMOSPro editor source,
cross-checked against the
original editor source.
It explains the editor's source-storage, tokenization, detokenization,
menu-management, file-loading and monitor-loader behavior. It is not a
Rust implementation specification and does not claim runtime testing on
Amiga hardware.

The annotated editor file contains more behavior than this document
describes. This is a focused architecture trace of the areas established
by the current annotation work.

## Related module analyses

- AMOSPro graphics library:
  screen, BOB, sprite, Blitter, window and AMAL coordination.
- AMOSPro main library:
  token-to-routine dispatch and BASIC-visible routine groups.
- AMOSPro loader:
  cold start, program/editor/monitor loading and cleanup.
- AMOSPro monitor:
  debugger, listing, HELP and monitor lifecycle behavior.

## 1. Editor identity and entry structure

The editor component exposes a fixed relative-entry table at
`EDebut`. Callers add the table
base to a relative offset rather than invoking a stable named ABI.

| Entry | Relative target | Role |
|---|---|---|
| 0 | `Ed_Cold` | Full cold initialization |
| 1 | `Ed_Title` | Editor title-screen path |
| 2 | `Ed_End` | Editor shutdown |
| 3 | `Ed_Loop` | Main editor interaction loop |
| 4 | `Ed_ErrRun` | Return from running a program |
| 5 | `Ed_CloseEditor` | Close editor resources |
| 6 | `Ed_KillEditor` | Terminate editor state |
| 7 | `Ed_ZapFonction` | Editor function-call interface |
| 8 | `Ed_ZapIn` | Remote-control input interface |
| 9 | `Ed_RunDirect` | Direct-run path |
| 10 | `Tokenise` | Source text to tokenized line |
| 11 | `Detok` | Tokenized line to displayable text |
| 12 | `Mon_Detok` | Monitor-specific detokenization |
| 13 | `TInst` | Token-record payload-length helper |

Entry 13 is now traceable as `TInst`, although the table entry can only
prove an available offset. It does not establish a public contract beyond
the routine's traced register behavior:

- Input: `D0.W` contains the token.
- Input/output context: `A0` addresses the token's payload position.
- Output: `D1` is used as the payload/advance result.
- `A0` is advanced over the token payload according to token class.

This is the key bridge used by detokenization and other source-position
code. It does not perform bounds checking or validate an entire tokenized
line.

## 2. Initialization and component loaders

```mermaid
flowchart TD
    A[EDebut entry 0] --> B[Ed_Cold]
    B --> C{Cold or KILL EDITOR reload?}
    C -->|Cold| D[Ed_LoadAllConfig]
    C -->|Reload| D
    D --> E[Editor configuration]
    D --> F[Resource bank 6]
    D --> G[Macros/sounds/options]
    E --> H[Create editor windows]
    F --> H
    G --> H
    H --> I[Ed_Loop]

    J[Visible program load] --> K[Commit current edit]
    K --> L[Optional save confirmation]
    L --> M[Choose file]
    M --> N[L_Prg_Load]
    N -->|Success| O[Refresh editor]
    N -->|Buffer too small| P[Ed_GetPlace]
    P --> N
    N -->|Fatal status| Q[Ed_PrgLoadErr]
```

`Ed_LoadAllConfig` loads editor configuration, resources, macros and
sounds. Cold initialization and reload after `KILL EDITOR` share this path,
then return to editor window creation or a reload continuation.
Cold initialization,
configuration loader

Visible program loading commits the current edit first. `Ed_Load` can then
offer to save the old program, select a file, apply AMOS path rules, reset
the editor program state, and call `L_Prg_Load`.

The loader has several important observable statuses:

| Status | Editor handling |
|---|---|
| 0 / CPU Z set | Load succeeded |
| Positive | Requested text-buffer size or other insufficient-space status |
| `-1` or another negative | Dispatched as a fatal load error |
| `-2` | Out-of-memory path |
| `-3` | "Not an AMOS program" path |

Positive statuses can invoke `Ed_GetPlace` to resize or recover text-buffer
capacity and retry `L_Prg_Load`. Negative statuses are classified by
`Ed_PrgLoadErr`; unrecognized statuses enter disk-error handling.
Program loading,
load error classification

### Editor resources and extension interactions

The editor uses its own bank and dialogue lists, distinct from the current
program's lists. `Ed_Unpack` resolves an image from the editor resource bank
and calls the main-library `UnPack_Bitmap` for the editor text screen;
`Es_Unpack` selects the function/title screen instead. The
Compact extension calls the
same bitmap-unpack service for its BASIC `UNPACK` path, but the editor's
direct library call does not establish a dependency on loading that
extension. Resource indexing, bank lifetime and malformed-image behavior
need separate verification. Resource assets also require their own provenance
and license review before reuse.
Editor image helper

Editor sound is another extension boundary. `Ed_SamChanged` selects the
editor bank context, removes bank 5 when sounds are disabled, or attempts to
load it when sounds are enabled and the bank is absent. It does not report
the load result. `Ed_SamPlay` skips playback when sounds are disabled,
remote mode is active, the bank or requested sample is missing, or the first
extension data address is absent. For a matching sample, it invokes an entry
immediately before that data address with the sample address, length,
frequency and a four-voice mask. The standard
Music extension supplies that editor
entry. This is a playback attempt, not a confirmed audible result; sound-bank
lifetime and interaction with program audio remain to be tested.
Bank handling,
playback call

### Printing and requester boundaries

`Ed_PrgPrint` commits the current line, confirms the operation and
detokenizes stored lines for printing. `Ed_BlocPrint` similarly prints a
selected block; both check the Control-C flag during their loops.
`Ed_PRTOpen` opens the configured DOS printer stream, and `Ed_PRTPrint`
optionally compacts CRLF to LF before writing. Its write count remains based
on the original input length; the annotated trace identifies possible
trailing NUL or stale bytes after compaction, not a verified runtime result.
Program/block printing,
printer helpers

This editor stream, the main-library cached `LPRINT` handle and the
IO Ports extension's
`PRINTER`/`PARALLEL` device requests are related but distinct paths. The
extension closes the cached `LPRINT` handle on printer or parallel open; the
interactions with an independently opened editor stream are not established.
Similarly, the editor's own AMOS dialogue/file-selection paths must not be
assumed to be intercepted by the
Requester extension's
system-requester mode. The loader calls `Reset_Request` before its traced
editor-load path when the Requester callback is installed.

## 3. Tokenized program storage

### Initialization and cleanup

`Tok_Init` builds the editor's tokenization state lazily. It checks
`Ed_BufT`, allocates a cleared tokenization buffer, reserves a temporary
table workspace, and prepares:

- `AdTokens`: main, operator and extension token tables.
- `AdTTokens`: 26-letter fast lookup tables for main and extension slots.

The fast tables are rebuilt from token names. `EdlNext` and `TklNext`
advance through a token record's name and parameter metadata, even-align
the cursor, and test the following token word.

`Tok_Del` frees `Ed_BufT` and each allocated `AdTTokens` entry. It clears
owner pointers before calling `MemFree`, preventing stale pointers from
remaining in the editor state.
Token table initialization,
token table deletion

### Tokenized line header

The editor stores a tokenized line with a compact header:

```text
+0  line-length / length-derived byte
+1  indentation/tab count
+2  first token record or terminators
... token records
```

For normal detokenization, byte 1 becomes leading spaces. The stored byte
is decremented by 2; negative results add no indentation. Its valid storage
count is capped at 127 during tokenization.

The last portion of an ordinary line contains a two-word zero terminator.
The output header stores the tokenized length divided by 2, and
`>=510` bytes is treated as too long.

### Tokenization state machine

`Tokenise` receives a zero-terminated source line and a destination buffer.
It clears tokenizer flags and the token length word, saves source and output
register contexts, and imposes a 512-byte token-output limit.

```mermaid
stateDiagram-v2
    [*] --> Header
    Header --> REM: leading apostrophe
    Header --> NumericLine: leading digit
    Header --> Normal

    Normal --> String: opening " or '
    String --> Normal: matching closing quote

    Normal --> Variable: possible name start
    Variable --> Variable: letters, digits, underscore
    Variable --> Normal: suffix or terminating character

    Normal --> Numeric: numeric parser matches
    Normal --> FastLookup: alphabetic or operator lead
    FastLookup --> SlowLookup: no fast candidate
    FastLookup --> FoundToken: longest fast match
    SlowLookup --> FoundToken: exact slow match
    Normal --> FoundVariable: no keyword match

    FoundToken --> SpecialPayload: reserved token data
    FoundVariable --> VariableRecord
    SpecialPayload --> Normal
    VariableRecord --> Normal
    REM --> [*]: NUL end
    Normal --> [*]: NUL end
```

The main loop uses five state categories:

1. **REM/comments:** after a comment token, source bytes are copied
   verbatim rather than parsed as commands.
2. **Strings:** the opening quote sets the quote character and string
   token type. Closing text and a padding byte are written into a
   length-prefixed string record.
3. **Variables and labels:** names can contain ASCII letters, digits,
   underscore and bytes above 127 under the routine's source rules.
   `$` and `#` suffixes select string and integer/real type flags.
   A leading digit classifies line-number state until a colon or other
   terminating character changes it.
4. **Numbers:** `L_ValRout` parses integer, hexadecimal, binary and float
   forms. Decimal, hex and binary payloads are emitted with their token
   words; double floats use another 32-bit payload.
5. **Keywords and operators:** the source is matched against the main
   library table, operator table and extension tables.

### Fast and slow keyword lookup

Every keyword lookup starts by normalizing ASCII `A-Z` to lowercase.
The code distinguishes:

- **Fast lookup:** for lowercase `a-z`, a 26-letter `AdTTokens` table
  supplies candidate offsets.
- **Slow lookup:** linear table scanning is used for punctuation,
  nonletter names and missing fast tables.
- **Operator lookup:** the `Dtk_Operateurs` table is a special first
  candidate list.
- **Extension lookup:** extension slots 1 onward are searched as extension
  token tables.

Fast lookup records a longest match rather than immediately accepting the
first candidate. When no longer match is found, it advances candidates.
When a slow match is found, it can commit the source cursor immediately.
This distinction matters because token matching can recognize the longest
keyword in a source string instead of every prefix of that text.

After a match, `TklT`:

1. Emits `_TkExt` plus extension number and parameter placeholder for an
   extension token.
2. Emits an operator-relative or main-library-relative token value.
3. Clears or sets line-start and line-number state flags.
4. reserves 2, 4, 6 or 8 bytes for payload-bearing token classes.
5. Handles REM, double-precision, ELSE/THEN and variable fallback state.

`D7` selects the table range:

- Positive: extension slot.
- Zero: operator table.
- Negative: main library table.

This table classification is an implementation mechanism. A safe Rust
representation should use typed token variants and variable/string payload
structs rather than signed table offsets.

### Variable and string records

The variable/label record layout is:

```text
+0  token word
+2  name length byte
+3  type/suffix flag byte
+4  name bytes
even padding
```

The name is followed by suffix state:

- Ordinary variable: integer `#`, string `$`, or no suffix in some cases.
- `_TkLab` label name: colon suffix `:`.
- Numeric line/label classification: no suffix.

String records store a token word, length word and payload bytes. The
detokenizer closes the record with the original single or double quote
and skips an even-alignment padding byte.

### Numeric payload handling

Numeric token records are not reduced to display strings during tokenization.
Their payload remains in AMOS numeric formats and is converted only during
detokenization:

| Token | Payload | Detokenization |
|---|---|---|
| Integer | 32-bit value | `L_LongToDec` |
| Hexadecimal | 32-bit value | `L_LongToHex` |
| Binary | 32-bit value | `L_LongToBin` |
| Float | 32-bit value | `L_FloatToAsc` |
| Double float | two 32-bit words | `L_DoubleToAsc` |

The float/double display path then scans for `.`, `E` or end of text. A
whole-number result without a decimal point or exponent receives `.0`.

### TInst: token payload length

`TInst` returns to `A0` and `D1` an understanding of the payload size:

- 1 word for default/one-word tokens.
- 2, 4, 6 or 8 bytes for selected `FOR`, `IF`, `DATA`, structure, float,
  procedure and other payload-bearing tokens.
- Variable length for `_TkLGo` and below: read byte 2 as name length,
  then skip the 4-byte header/name area.
- Length word plus even alignment for strings and REM text.
- Double float and recognized numeric classes use their own fixed sizes.

The routine is used to advance after detokenized output is complete. It
does not validate a payload against the line buffer or against a full
tokenized-line length.

## 4. Detokenization

`Detok` is normal detokenization and `Mon_Detok` is the monitor-specific
entry. `Mon_Detok` sets a mode flag and joins the shared `Dtk` routine.
Both write output length into the reserved leading word; they also store an
optional cursor position separately when the caller provides address tracking.

The normal detokenizer:

1. Reserves output text after a leading length word.
2. Reads indentation and emits leading spaces.
3. Reads token words in sequence.
4. Dispatches variables/labels, constants, operators, main instructions,
   extension instructions or REM text.
5. Advances `A6` through payload data with `TInst` or class-specific logic.
6. Stores the text length and restores working registers.

```mermaid
flowchart TD
    A[Dtk entry] --> B[Save registers]
    B --> C[Read indentation]
    C --> D[Read next token word]
    D -->|Zero| Z[Write length and return]
    D -->|Low variable range| V[Variable/label/line]
    D -->|Constant range| C1[String or numeric constant]
    D -->|Negative| O[Operator table]
    D -->|Extension marker| X[Extension table or fallback]
    D -->|Main instruction| I[Main/keyword table]
    V --> P[Advance payload]
    C1 --> P
    O --> P
    X --> P
    I --> P
    P --> D
```

### Address detection and monitor callbacks

`Dtk` accepts `A3` as an optional source-address marker:

- Positive: if `A6` reaches `A3`, the current text offset is stored in the
  stack cursor-position word.
- Negative: `A3` is interpreted as a callback address. The callback is
  called before the next token is read.

The monitor uses `Mon_Detok` because it needs the monitor-specific mode
and callback/address behavior. Normal editor views use `Detok`.

### Keyword emission

The keyword table records contain:

- Text bytes, with the final text byte marked by `$80`.
- Metadata such as `O`, `V`, numeric function variants and `I`.
- Back-reference markers that allow a keyword to reuse an earlier spelling.

Detokenization:

- Replaces or follows back-references to recover the complete keyword text.
- Applies one of three keyword capitalization modes:
  0 = lowercase; 1 = uppercase; other = one capital per word.
- Skips leading space where a keyword metadata variant says not to separate
  it.
- Inserts a space before ordinary instructions unless the output is at the
  start or already separated.
- Removes a trailing space before an opening parenthesis.
- Adds a trailing space for instruction metadata marked `I`.

The operator table is separate and contains logical operators, comparisons,
arithmetic operators and MOD/power operators.

## 5. Editor buffer and commit lifecycle

Editing uses a 256-byte visible row model. The buffer row contains a leading
line-length word, text, and an editability marker at byte 255.

`Ed_BufUntok` detokenizes all visible source rows. `Ed_Untok` detokenizes one
selected source row into one visible row.

When a current line is edited, `Ed_TokCur` and `Ed_TokStok2`:

1. Clear the dirty flag.
2. Resolve the current source line.
3. Tokenize the text with `Tokenise`.
4. Reject output at or above the 510-byte limit.
5. Replace or insert the tokenized record.
6. Detokenize it back for redraw.
7. Optionally append a new program-line record.
8. Create an undo record containing old and new text lengths.
9. Save the program arithmetic mode.

The commit path is the source of truth for tokenization, undo and visible
text. A redraw does not replace the committed tokenized source; it is
generated back from tokenized data.

## 6. Menu management

The editor has separate editor-menu and program-menu state regions. It saves
one state in `EdM_Copie` and swaps it with the active `Mn_SSave..Mn_ESave`
range:

- `EdM_Editor` selects editor menu state.
- `EdM_Program` restores program menu state.
- `EdM_Flag` prevents repeated swapping.

### Menu initialization

`EdM_Init`:

1. Ends the old menu state with `L_MnRaz`.
2. Checks for at least 40 KiB before allocating menu tables.
3. Calculates a reserve for hidden programs, user-menu slots and normal
   definitions.
4. Allocates `EdM_Table`.
5. Builds default and AMOS-menu objects.
6. Marks menu layout for recalculation through `MnChange`.

Insufficient memory enters `EdM_Error`, which opens and announces a menu
error and waits for mouse-button release.

### Dynamic menu branches

`EdM_BranchAMOS` rebuilds the AMOS and hidden-program branch. It removes an
existing AMOS branch through `L_MnEff`, recreates normal AMOS objects, counts
hidden editor records, and builds a 12-entry page.

Hidden-program paging:

- `EdM_PosHidden` is the first hidden-record page position.
- `EdM_PrevHidden` moves back 11 entries and clamps to zero.
- `EdM_NextHidden` moves forward 11 entries.
- `EdM_BranchAMOS` clamps the position to the last valid page and sets
  previous/next paging flags.
- Each hidden program receives RUN/EDIT/NEW-style submenu objects.

The menu table is rebuilt rather than patched in place. Active and inactive
states are represented with menu-state marks and `MnOff`.

### Menu marks and shortcuts

`EdM_MarkAll` refreshes:

- Function-key display at menu command 104.
- Insert/replace mode at command 75.
- Sound enable at command 148.

`EdM_SetMark` finds the matching menu table entry, resolves its label/message
offset and definition, copies `MenuMark0` or `MenuMark1`, recreates the object,
and requests menu recalculation.

The shortcut formatter in `EdM_ObCree`:

- Resolves a function number to `Ed_Fonc2Ky`.
- Reads modifier and key/scancode bytes.
- Copies a 16-combination modifier prefix.
- Formats ASCII keys with quote characters.
- Resolves named Amiga scancodes from `Menus_Touches2`.
- Falls back to a two-digit hex scancode value for unknown codes.
- Adds a submenu label for lower-level menu nodes.

Editor shortcut rendering is tightly coupled to the Amiga custom menu
system and fixed menu tables. Rusty Windows menu representation remains
deferred by the project decision log.

## 7. ASCII import and machine-language loader

`Ed_LoadA` is the ASCII-import path. It commits the current edit, resets undo,
selects a file and reads it as one block. It converts:

- LF and CR to line separators.
- Tabs to spaces.
- Unsupported control bytes to an error path.

Each line is tokenized and inserted. Lines of at least 250 bytes and
unsupported control bytes are rejected. Control-C aborts the import.

The machine-language editor option is a separate Amiga compatibility path.
It is called `Ed_ProcML` and searches a selected file for HUNK-like longword
markers `$3F3` and `$3E9`, then uses the following longword as a code-length
field. The source describes this as a raw scan, not full HUNK validation or
relocation.

This is not an approved Rust/Windows loader. Amiga 68000 code, HUNK layouts
and AMOS procedure calling conventions are not native or inherently safe for
Windows. Preserve this as an explicit user-decision gate.

## 8. Monitor integration

The editor can close/hide its state and call `L_Mon_Load`, then enter the
monitor through `L_Mon_In_Editor`. It marks `Edt_Runned`, installs
`Ed_ErrRun` as the return/error target, starts the monitor, and later
reopens the editor and reports memory/not-found errors.

The monitor-specific detokenization entry is important:

- `Mon_Detok` is exported as editor entry 12.
- It changes normal indentation/address mode to monitor mode.
- It joins the same token dispatch and TInst payload logic as `Detok`.
- It can report the text position for an instruction address or invoke a
  negative callback address.

The monitor therefore depends on editor token storage and `TInst`, not on a
separate source-language implementation.

## 9. Rusty Windows considerations

The source evidence supports a typed Rust design built around:

- `ProgramLine { indent, token_records }`
- Typed token variants for variables, labels, strings, numbers,
  instructions, operators and extensions.
- Bounds-checked cursor advancement for variable and string payloads.
- Separate source text and tokenized storage, with one commit operation
  converting text to tokens and generating a visible detokenized view.
- A token table of keyword spellings and metadata.
- A payload decoder keyed by a typed token rather than signed D7 offsets.
- Separate editor-menu state and BASIC-program menu state, without assuming
  native Windows controls for custom AMOS menu behavior.
- Explicit host-window lifecycle for monitor/editor/program state rather
  than Amiga screen-patch vectors.

No implementation is selected by this analysis. In particular:

- Custom AMOS menus remain deferred.
- Amiga machine-language procedure insertion remains deferred.
- Printer, icon, DOS and low-level Amiga filesystem behavior remain
  platform-compatibility questions.
- The exact Windows UI and debugger representation remain open.

## 10. Suggested observations

If a suitable Amiga or legitimately acquired emulation is available,
test:

1. Tokenizing a long line at the 510-byte boundary.
2. Leading tabs, labels beginning with digits, and line goto/ELSE/THEN.
3. Upper/lower/initial-capital variable display modes.
4. Integer, hex, binary, float and double-float text formatting.
5. String quotes and even-address padding.
6. Extension names with a missing extension table.
7. Editor and program menu-state swapping.
8. Hidden-program paging and shortcut display.
9. The machine-language loader with an intentionally disposable HUNK file.
10. Editor-to-monitor entry and return without clearing program state.
11. Editor sound enable/disable, missing sample bank and interaction with
    program audio; compare editor bank state before and after each operation.
12. Print program and block with both line-ending settings, including
    interruption and an unavailable printer; compare separate `LPRINT` and
    IO Ports usage without assuming a shared handle.

These are proposed observations, not results already established.

## Sources and provenance

* The original `+Edit.s` contains
  the MIT copyright and permission notice in the reference repository.
* Supporting traces use:
  `+Edit.s` annotated,
  `+Monitor.s` annotated,
  `+Monitor.s` original,
  `+B.s` original,
  `+Lib.s` original.
* The project decision log
  keeps editor, monitor, menu, console and machine-language compatibility
  decisions separate. This document proposes no implementation and selects
  no Windows replacement.
