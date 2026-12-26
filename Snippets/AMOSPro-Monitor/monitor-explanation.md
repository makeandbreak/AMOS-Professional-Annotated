# AMOSPro monitor: functionality and HELP

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and reading guide

This explains the whole annotated monitor file,
using the original monitor source
and its callers for cross-checking. It describes the original AMOSPro behavior
at a human-readable level, not a Rust implementation plan or a claim that the
code has been tested on an Amiga.

The monitor is a debugger-like environment connected to the AMOS editor and
interpreter. It can show a program listing and information while inspecting
program screens, set a breakpoint, step or run the program, evaluate selected
expressions, and request HELP for text in the listing.

## Related module analyses

- AMOSPro graphics library:
  screen preview, sprite/BOB, VBL and Copper integration.
- AMOSPro main library:
  token/function dispatch and BASIC evaluation support.
- AMOSPro loader:
  monitor/editor/program loading and cleanup.
- AMOSPro editor:
  tokenized source, detokenization and editor-monitor integration.
- Compact extension:
  packed-picture commands and the shared bitmap unpacker.
- Requester extension:
  system-requester routing and its graphics-library implementation.

**Important distinction:** this file's HELP path is one part of AMOSPro HELP.
The source also configures a separate editor-launched HELP accessory. Their
complete relationship and all user-visible entry points are not established
by this trace.

### A few terms

| Term | Meaning here |
|---|---|
| Monitor | The debugging and inspection component described by this file. |
| Bank | An AMOS-managed collection of resources or other data. |
| Resource / PUZZLE | A resource-bank structure containing sections such as graphics, messages and Interface programs. It is not itself a BASIC program. |
| DBL / Interface program | A small text-based program interpreted by AMOS's dialogue system. The expansion of “DBL” is not established by this source. |
| Zone | A numbered interactive region used for mouse hit-testing or dialogue controls. |
| Tokenized program | BASIC stored in an internal form; detokenization turns it back into displayable listing text. |

## 1. The monitor in the larger application

```mermaid
flowchart LR
    Editor[AMOS editor] -->|Monitor menu| Loader[Monitor loader]
    Running[Running BASIC program] -->|monitor entry| Loader
    Loader --> Monitor[Monitor]
    Monitor <--> Interpreter[Interpreter and token services]
    Monitor <--> Banks[Program and monitor bank contexts]
    Monitor <--> Screen[Screen, window and mouse services]
    Monitor <--> Dialogue[Interface dialogue services]
    Monitor --> Help[HELP map and text files]
    Help --> Reader[Resource-based HELP reader]
    Editor -->|configured autoload| Accessory[Separate HELP accessory]
```

The arrows show source-level dependencies, not necessarily direct calls on
every interaction.

* The editor's monitor command prepares and closes the editor, loads the
  monitor, and enters its editor-origin entry point.
  Editor entry
* The interpreter's monitor path loads the component and calls its
  program-origin entry point.
  Program entry
* The loader works with a monitor module and a monitor resource bank. The
  configured system filenames and actual delivery depend on the AMOS
  configuration.
  Loader,
  configured names
* The monitor's entry table contains editor, program and instruction-monitor
  entries. They are offsets into the component, not a modern public API.
  Entry table

The monitor also temporarily changes shared AMOS contexts. It saves the
program's current bank and dialogue references at startup, switches to its
own lists for monitor work, and switches back for program execution and
expression evaluation. These operations change references to list heads;
they do not duplicate the banks or dialogues.
Context helpers

The context-switch helpers do not themselves call `Bnk.Change`. The
Music extension has a bank-check
callback that uses the currently selected bank context. Whether monitor
entry, evaluation or resume affects active music/sample banks or notification
timing has not been established; changing a list reference alone is not
proof that a bank changed or that playback stopped.

## 2. Entry, startup and exit

### How the monitor starts

There are two different entry situations:

1. **From the editor:** `In_Editor` obtains the current program, initializes
   the monitor, and enters its interaction loop.
2. **From a running program:** `In_Program` initializes the monitor if it is
   not already present, records that it came from a running program, and
   installs an error target. If a monitor already exists, it increments a
   stop-request field instead of creating another instance.

See entry routines.

`Tt_ColdStart` allocates monitor state, a listing buffer, a token/line
workspace and an information buffer. It then selects the monitor bank
context, obtains resource bank 16, creates its screens and controls, installs
hooks, and prepares the preview.
Startup

The original display is split into:

* An **upper screen**, 640 by 116 in the declared configuration, containing
  the program-screen preview and monitor buttons.
* A **lower screen**, 640 wide with a calculated height, containing the
  listing and information windows.

These are AMOS/Amiga screens, not necessarily equivalent to modern desktop
windows. The project already requires separate Editor/Debug and program
viewport components; the old screen arrangement is evidence to study, not an
approved Windows design.
Dimensions

The upper screen uses the monitor resource bank. The lower screen uses editor
resource graphics and a short Interface program defined at the end of this
file. Startup selects **evaluate mode** initially, rather than HELP mode.
Startup resources

### Interaction loop

```mermaid
flowchart TD
    A[Select monitor bank and dialogue context] --> B[Activate upper monitor screen]
    B --> C[Wait and read mouse buttons]
    C --> D{Where is the interaction?}
    D -->|Upper-screen zone| E[Dispatch monitor button]
    D -->|Lower-screen zone| F[Listing, separator or information]
    D -->|Dialogue control| G[Slider or centre control]
    E --> H{Continue or leave?}
    F --> A
    G --> A
    H -->|Continue| A
    H -->|Resume or quit| I[Restore appropriate program/editor context]
```

The real loop also tracks active buttons and waits for release. Its mouse
mask checks both left and right buttons; listing code treats a right-button
case as a breakpoint shortcut. The diagram omits those details for clarity.
Main loop,
listing click

### Cleanup and return

`Tt_Free` removes hooks, closes the monitor dialogue and screens, releases
buffers including cached HELP data, and restores the saved program bank and
dialogue references. `Tt_Quit` then follows different return paths depending
on the monitor's origin and program state. The source also refuses the normal
quit in one running/break-control condition and displays an alert instead.
Cleanup,
quit

The cleanup is source-traced, not proof that every partial-startup or error
path is safe. In particular, some helpers assume a valid monitor base or
screen pointer.

## 3. User interface and listing

### Upper-screen controls

The button table describes
16 entries. Each entry supplies image numbers, position information and a
mouse zone. The corresponding dispatch table assigns these roles:

| Zones | Function |
|---|---|
| 1-5 | Stop, single-step, semi-fast, fast and ultra-fast execution. |
| 6-10 | Move the preview up, down, left or right, or choose another program screen. |
| 11-13 | Initialize, quit, or temporarily view the program display. |
| 14-16 | Select HELP, breakpoint or expression-evaluation mode. |

Zone 1 is specially handled in the execution/stop paths; its dispatch-table
entry alone is a no-op. Zone 13 has an interactive region but zero image
numbers. A button can therefore create a zone without unpacking a bitmap.
Dispatch,
button drawing

`Tt_UPack` looks up a packed image in the monitor resource graphics section
and calls the main-library `UnPack_Bitmap` on the current screen. This is the
same unpacker used by Compact's `UNPACK` command, but the monitor calls the
library routine directly: it does not prove that the Compact extension must
be loaded. The helper does not locally validate the resource index and
restores its original `D0`, discarding the unpack result. The effects of
invalid or failed resource images have not been runtime-tested.
Resource image helper

The monitor has separate menu/presentation state from the editor and BASIC
program. The editor's menu system maintains editor and program menu workspaces
and swaps them through `EdM_Editor` and `EdM_Program`; the monitor cleanup
path restores editor/program contexts as it enters and leaves. Menu objects,
hidden-program paging, shortcut labels and mark states are described in the
editor menu analysis.
The original custom menu engine and AMIGA-specific Intuition/graphics
state remain outside the source-traced monitor mechanism; no Rust/Windows
menu implementation is selected here.

### Listing and information areas

The listing is built from the monitored tokenized BASIC program:

1. Find the requested program line.
2. Call the editor detokenizer with normal or monitor-specific mode.
3. Translate every token record into display text.
4. Print visible rows with the current horizontal and vertical positions.
5. Add markers or highlighting for the next instruction, a breakpoint or a
   selected text span.

The editor is not only a source of the listing text. It also owns the token
tables and token-size/advance rules used by the monitor. This connection is
now source-traced in more detail:

* `Detok` expands a normal editor line.
* `Mon_Detok` joins the same detokenization loop with monitor mode and
  optional address/callback handling.
* `TInst` advances past variable, string, REM, numeric and fixed-payload
  token records.
* `DtkLoop` can detect whether the token cursor reaches an instruction
  address and store the resulting text offset.
* The monitor's breakpoint and selection paths map listing positions back
  toward tokenized instruction addresses; this is not a plain string search.

The monitor's listing is therefore a representation of tokenized BASIC
records, not an independent BASIC parser. Keyword names are recovered from
the editor's main, operator and extension tables. Variables and labels keep
name/type records; constants keep numeric payloads or string lengths;
instructions and control structures keep fixed or variable payload widths.

### Token handling in detokenization

The shared editor detokenizer dispatches token classes before emitting text:

| Token class | Source behavior |
|---|---|
| Line/label/variable range | Reads the variable record header and name, applies configured capitalization, and adds `:`, `#` or `$` as applicable. |
| String | Reads the length word, copies payload bytes, skips even alignment and restores matching quotes. |
| Integer/hex/binary | Advances over one 32-bit payload and calls the corresponding library converter. |
| Single/double float | Converts numeric payloads to text and ensures whole values display `.0` when no decimal/exponent form exists. |
| Operator | Resolves a negative token through the operator table. |
| Opening parenthesis | Removes a preceding separator space and emits `(`. |
| Extension | Uses an extension slot table and token offset, or emits `Extension A/B/...` fallback text. |
| Main instruction/keyword | Resolves the library table, applies metadata and case mode, adds instruction separation and follows any back-reference spelling. |
| REM | Skips a stored length word and copies the raw comment bytes to the end of the record. |

The output cursor also controls the monitor's source/line mapping. If
`A3` is positive and equals `A6`, `Dtk` calculates the output text offset
and stores it in the cursor-position word. If `A3` is negative, it calls
the callback address after sign conversion. This source mechanism should
not be copied as an Amiga address convention in Rust; a typed source-map
callback or address-to-offset lookup is a separate design choice.

`TInst` can advance over:

- The default one-word token plus fixed 2/4/6/8-byte payload classes.
- Variable and label records based on byte 2 of the 4-byte-plus-name header.
- String/REM payloads based on a length word and even alignment.
- Double float and selected numeric classes through their fixed payload
  layouts.

It has no bounds validation. Rust conversion should reject malformed records
and maintain an explicit cursor/instruction-address map instead of assuming
the source data is always valid.

The editor detail is described in
AMOSPro Editor: source, tokens and menu state.

The buffer uses 256-byte slots for display rows. Scrolling by one row can
move existing rows and detokenize only the newly exposed line; larger jumps
rebuild the displayed buffer.
Listing buffer,
scrolling

The lower screen has a draggable separator between listing and information
areas. A small, length-prefixed Interface program draws the background and
defines a horizontal slider, two vertical sliders and a centre button.
The source sets its variables from the current window sizes and line counts.
This **monitor-layout** Interface program is distinct from the **HELP-reader**
Interface program obtained from a resource bank later.
Separator,
layout setup,
layout program

The information area holds variable-sized records. Their metadata includes a
size, type and displayed-row field. The monitor can insert or remove records,
format messages and expression values, count visible lines and update the
information slider. Alerts are records too. Deletion removes the first
contiguous run of a matching type, rather than promising to remove all
separated occurrences.
Information display,
record insertion and deletion,
alerts

## 4. Debugging and program execution

### Execution modes and breakpoints

The monitor supplies single-step and several run speeds. Its installed
instruction hook, `MonitorChr`, cooperates with the interpreter to decide
whether to continue, refresh the monitor, or stop at a requested position.
It records interpreter state and locates the current source line before
displaying the next instruction. Resume restores program context and
continues through the interpreter's saved execution path.
Instruction hook,
resume

In breakpoint mode, a listing click is translated back through a
detokenized-line map to an instruction address. The monitor stores the
address and marks the corresponding listing range. This is a source-location
and token-address relationship, not just a visual highlight.
Breakpoint selection,
line decomposition

Error handling also distinguishes errors while testing from errors while
running. It can display an alert, return to the monitor loop, or redirect
execution through monitor/step paths. Some unusual error cases and pointer
assumptions are explicitly marked in the annotation and need runtime
confirmation.
Error entry

### Expression evaluation

In evaluate mode the user selects a listing span. The monitor checks and
maps it back to tokens, checks relevant procedure context, and calls the
AMOS evaluator using the **program's** bank and dialogue context. It then
returns to the monitor context and displays the result.

This is not necessarily a harmless “read variable” operation: evaluating an
expression can have side effects. The cleanup path can retry evaluation
once, without undoing effects of the first attempt. Hooks and retry state are
shared, so the source does not establish reentrant behavior. Redrawing the
information area can evaluate visible expression records again.
Selection,
evaluator

## 5. Program-screen preview and AMOS integration

The upper monitor screen can preview one of the program's screen slots 0-7.
The monitor tracks the selected slot, a per-screen scroll position, source
dimensions and other cached properties. If a screen disappears, it searches
for another open slot; if none is found, the preview is cleared.
Preview selection,
preview drawing

The original uses different copy paths for high- and low-resolution source
screens. Its movement acceleration table contains steps 1, 2, 4 and 8.
Vertical-blank processing also updates part of the upper-screen palette.
These operations are tightly coupled to AMOS screen structures and Amiga
display behavior; they should not be mistaken for required Windows
implementation mechanisms.
Acceleration,
palette callback

The monitor temporarily installs or replaces several hooks:

* **Screen and system vectors:** redirect or forward selected operations
  while the monitor is present, including some coordinate and zone queries.
* **Show/hide and screen-copy patches:** coordinate the monitor's display
  with program activity and refresh its preview where requested.
* **Instruction, error and cyclic-test hooks:** support stepping, error
  recovery and periodic refresh/stop checks.

The hide/show patch has two entries. Its actual use is context-dependent;
not every caller should be assumed to form a simple paired sequence.
Vector installation,
show/hide patch,
copy patch,
cyclic test

The patched system table's `Request_OnOff` entry is one of the ordinary
`TT_SPatch` entries: while that table is installed, it forwards by index to
the saved system table. The Requester extension uses this entry to change
the graphics requester's mode. Forwarding the mode change does not establish
how every intercepted requester appears while the monitor is visible, or
that monitor HELP and Interface dialogues are system requesters. Those
interactions and front-state restoration need separate testing.
Forwarding entry and helper

## 6. HELP: from a listing selection to a reader

### Two related entry paths, not one proven implementation

**Monitor path.** The HELP button selects HELP mode. A subsequent listing
selection enters `Tt_RunHelp`; the monitor uses its own loader and opens a
resource-based reader.
Mode selection,
HELP request

**Editor path.** The editor has a separate autoload mechanism. Its source
routes an editor HELP function through that mechanism, and the supplied editor
configuration names an `AMOSPro_Help.AMOS` accessory. This demonstrates a
configured relationship, not that the accessory's internal code, all HELP
features, or its file formats are identical to the monitor path.
Editor HELP dispatch,
editor configuration

The reference tree contains the accessory and several `.Map`/`.Txt` pairs,
including AMOSPro HELP, compiler HELP and release-news pairs.
HELP asset directory
The monitor path traced here specifically gets its base path from system
message 12 and appends `.Map` or `.Txt`; the supplied interpreter
configuration names the AMOSPro HELP base. Different installations or
configurations may change that path.
Filename configuration,
suffix definitions

### Monitor HELP flow

```mermaid
flowchart TD
    A[Select HELP mode] --> B[Select a span in the listing]
    B --> C{Selection accepted?}
    C -->|No or too short| D[Wait or show alert]
    C -->|Yes| E[Copy search text and show loading alert]
    E --> F[Reuse or load HELP map]
    F --> G[Search progressively longer normalized keys]
    G --> H{A matching map position exists?}
    H -->|No| D
    H -->|Yes| I[Read two text offsets from map]
    I --> J[Open HELP text and load the chosen section]
    J --> K[Open resource screen and HELP-reader dialogue]
    K --> L[Pass text and title data to reader]
    L --> M[Poll dialogue, then cleanup and redraw monitor]
```

This chart is the intended broad path through the source. It is not a
guarantee that every selection, failed read or dialogue-return condition
works as intended.

### Step by step

1. **Select text.** `Tt_Souligne` tracks the mouse drag and returns a start
   and length in the listing. The HELP entry rejects lengths below two bytes.
   The subsequent copy actually continues to the source NUL, rather than
   stopping at the selected length. Thus the copied search text may extend
   beyond the selected span.
   Selection,
   copy
2. **Load or reuse the map.** `Hlp_GetMap` gets the configured base name,
   appends `.Map`, opens the file through DOS, obtains its length, allocates
   memory and reads it. A nonzero cached map pointer is reused on later
   requests. The matching `.Txt` is opened when an entry is selected.
   Map loader,
   filename helper
3. **Search a key.** The loader uppercases ASCII letters and skips spaces
   while building a key, starting with two non-space bytes for an initial
   letter, or one for another initial byte. It searches for progressively
   longer keys and remembers the latest successful position. Each search
   starts at the beginning of the map: successive matches need not be the
   same entry. The first-pass count and bounds are not cleanly validated, so
   this is not a general specification for a safe prefix-search algorithm.
   Key search
   For example, with a listing beginning `PRINT ...`, the code ordinarily
   starts by searching for `PR`, then `PRI`, and so on. If a later search
   fails, it can use the previous successful position. This is illustrative:
   it does not assert that a particular topic exists in any supplied map.
4. **Locate text.** For a normal match, the code reads a three-byte
   big-endian offset before the map marker, finds the next entry's offset,
   and subtracts the two to obtain a text-section length. The code does not
   locally validate that offsets are ordered or within the text file.
   Offset handling
5. **Prepare the display buffer.** It allocates the section length plus
   extra space, constructs title lines, reads a title prefix and then reads
   the remaining text. Some seek and title-read results are not checked;
   the returned buffer length is based on the allocation, not simply the
   number of bytes read.
   Text loading
6. **Run the reader.** The monitor obtains graphics and a program from the
   default resource bank, opens a separate resource screen and a dialogue
   channel, and passes the HELP text pointer and title-related values as
   dialogue variables. It then runs that resource-supplied Interface program.
   This is not the inline monitor-layout DBL.
   Reader setup,
   default resource sections
7. **Return to the monitor.** The normal cleanup path closes the reader
   channel, attempts screen cleanup, frees the loaded text buffer and
   redraws the monitor listing and information. The map can remain cached
   for another HELP request and is freed during monitor cleanup.
   Reader loop and cleanup,
   map cleanup

### HELP uncertainties worth testing

* The reader loop continues for nonnegative dialogue return values and exits
  for a negative value. The traced `Dia_GetReturn` returns `-1` when a
  channel flag is clear; its relationship to the reader's actual lifecycle
  should be checked on a running system rather than assumed.
  Monitor loop,
  dialogue return implementation
* Opening the HELP dialogue uses a dispatch register also used by the
  dialogue-opening implementation. The annotated trace identifies a possible
  mismatch with the expected message-base input; its runtime effect is
  unknown. Do not silently correct it in a description of historical behavior.
  HELP dialogue call
* Some failure paths do not check every pointer or return status; a map-read
  failure path can leave an opened file unclosed. These are source findings,
  not claims that a particular Amiga session will reproduce a failure.
  Map error paths
* The editor accessory and additional HELP/news files need their own
  source/behavior and provenance review. This document does not establish
  that every HELP feature is implemented by the monitor.

## 7. Data at the end of the file

The final section is configuration and presentation data, not a separate
main routine:

* `Tablacc` supplies the four preview movement steps.
* `Info_View`, `Info_Buf` and `Info_ViewOff` describe screen-number labels.
  An empty `Info_Buf` text selects a shared scratch buffer.
* `Ttt_*` and `Inf_*` strings include AMOS window control sequences for
  scrolling, colors, inverse/underline and alert display.
* `NomMap` and `NomTxt` supply the HELP filename suffixes.
* `DBL` is the lower-screen layout program described above.

Data section

One notable source detail: `Tt_Text` calls the graphics text-width routine,
but its call macro restores the original character count over the returned
width. The following X adjustment uses that count rather than the measured
pixel width. An empty fallback string can also cause repeated retries.
These are observations about the original routine, not recommendations to
reproduce them.
Text helper

## 8. Suggested observations on an Amiga

If suitable hardware or legitimately acquired emulation is available, a
human-assisted investigation could compare:

1. Entering the monitor from the editor versus from a running program, and
   returning in each case.
2. The single-step, run-speed, stop and breakpoint workflows, including
   program-screen preview and the view-display action.
3. Selecting a harmless expression and observing its value; use a deliberately
   controlled test before investigating expressions with side effects.
4. Entering HELP mode and selecting a full word, a partial word, text with
   spaces and an unknown term. Observe whether selection extent affects the
   result, how long the reader stays open, and how the monitor is restored.
5. Invoking editor HELP separately and comparing its presentation and entry
   behavior with monitor HELP, without assuming shared internals.
6. Missing `.Map` or `.Txt` files in a disposable test setup, including
   recovery and subsequent HELP requests.
7. Entering and leaving the monitor while controlled music or samples are
   active, observing bank context and playback without assuming a pause.
8. A controlled intercepted system request with the monitor visible under
   each requester mode, compared with the monitor's own HELP dialogue.

These are proposed observations, not tests already performed.

## Sources and provenance

* The original `+Monitor.s`
  contains an MIT copyright and permission notice, also reflected in the
  reference repository's root license.
  This document paraphrases the behavior and identifies the source materials;
  it does not copy HELP-file contents.
* Supporting traces use the original
  editor,
  editor token and menu analysis,
  runtime/loader,
  library and Interface interpreter,
  window system, and the
  editor and
  interpreter
  configurations.
* The HELP accessory and text/map assets are present locally, but their
  individual provenance and reuse permissions have not been established by
  this explanation. Do not infer permission to redistribute or translate
  their contents from their presence or from the root license alone.
* The project decision log
  keeps HELP investigation and conversion decisions separate. No runtime
  implementation or Windows UI choice is approved by this document.
