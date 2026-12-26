# AMOSPro loader: startup and module loading

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope

This overview covers the
annotated general loader/startup source,
cross-checked against the
original boot/loader source.
It is a source-trace of startup, program loading, editor/monitor loading,
library loading, cleanup and panic handling.

It does not assume the source was runtime-tested. It also does not approve a
Windows loader design or define a Windows executable format.

## 1. Module identity

`+B.s` is the general loader/boot module. It is not the graphics library.
The graphics library is
+W.s; the main BASIC library is
+Lib.s.

This separation is important:

- `+B.s`: process startup, program structure, resource loading and cleanup;
- `+W.s`: screens, BOBs, sprites, Blitter, windows and graphics;
- `+Lib.s`: BASIC token/function routine dispatch;
- `+Edit.s`: editor mode and tokenization;
- `+Monitor.s`: debugger-like monitor.

## 2. Cold-start flow

```mermaid
flowchart TD
    A[Hunk_1 jump to Cold_Start] --> B[Remove init hunk]
    B --> C[Create program structure]
    C --> D[Load AUTOEXEC or requested program]
    D -->|Success| E[Run program]
    D -->|Load failure| F[Verify installation]
    F --> G[Load editor]
    G --> H[Initialize editor]
    H --> I[Enter editor loop]
    E -->|Returns| F
```

`Hunk_1` jumps to `Cold_Start`. `Init_Fin` removes the initialization hunk
from the segment chain and frees its memory.

Cold start then:

1. creates a program structure/text buffer;
2. initializes default program state;
3. loads `AUTOEXEC.AMOS` or the requested program;
4. attempts run-only execution;
5. if loading or run setup returns, enters the editor path.

The run-only path passes `RunErr_RunOnly` for errors and does not pass
test-time display patches.

## 3. Program structure and loading

The loader creates the program structure with `L_Prg_NewStructure`, then
calls:

- `L_Prg_New`: reset/apply default program state;
- `L_Prg_Load`: load a selected program;
- `L_Prg_RunIt`: start/run the program;
- `L_Prg_DelStructure`: clean up a program structure.

The program can be loaded as a segment list by DOS `LoadSeg`. Built-in
Debug=2 paths can bypass that and use a known address.

The Windows equivalent should use explicit process/program state objects,
not BPTR/LoadSeg segment lists. A loaded BASIC program can become a typed
program structure with text, bank, include and execution state.

## 4. Editor and monitor loading

`Edit_Load` and `Mon_Load` use `Program_Load` and a segment-slot address.
The helper:

- reuses an existing segment slot if present;
- otherwise gets the system message name;
- adds the system path;
- calls DOS `LoadSeg`;
- patches routine-entry relative offsets into a library/function table.

`Mon_Load` additionally:

- saves the current bank pointer;
- loads resource bank 16 if needed;
- restores the saved bank pointer;
- cleans up banks and monitor segments on failure.

## 5. Library and extension loading

The loader module owns library initialization and extension loading.

Key areas include:

- `Libraries_Load` startup list;
- `Libraries_Reloc` relocation of library offsets;
- `Libraries_Init` library initialization;
- `Library_Load` individual library loading;
- `Library_Patch` internal routine patching;
- `Library_Reloc` library entry relocation;
- `Library_Init` external/internal initialization;
- extension count and token-table mapping.

Libraries are loaded into the same AMOS function table system. Extension
tokens are included in the BASIC token dispatch and are not independent
processes.

### Traced extension lifecycle examples

`Library_Init` obtains the initializer from the loaded library, passes the
`APex` signature, AMOS version and initialization text, and checks its
returned extension number against the expected slot. A missing library is
skipped; a rejected signature or wrong returned number enters bad-extension
handling. The following are zero-based extension slots, not the
one-based configured slot names:

| Extension | Slot | Source-observed registration |
|---|---:|---|
| Music | 0 | Data, reset, end and bank-check callbacks; also registers a music VBL callback. |
| Compact | 1 | Cold entry returns its slot/version; no persistent device or playback callback is registered there. |
| Requester | 2 | Reset callback selects `REQUEST ON`; the graphics library separately owns the Intuition hooks. |
| IO Ports | 5 | Data and reset/end callbacks; both callbacks enter the device-close path. |

Library initialization

In the run/error path that reloads the editor, `Reset_Request` calls slot
2's reset hook if it exists before attempting `Edit_Load`. This is a
specific call site, not proof that every editor or program transition
performs the same reset.
Editor-reload path

On the library-started general-exit path, `Libraries_Stop` visits all 26
extension stop slots in descending order and calls each nonzero end callback;
it does not check callback results. This is separate from the earlier
registered end-routine calls and from graphics shutdown. Music's end callback
stops and releases its audio-related resources; IO Ports closes its records.
The IO Ports reset/end path does not use its explicit printer-close routine's
requester-restoration step. Exact cleanup results, partial-startup behavior
and device/audio effects require runtime verification.
General exit,
extension stop traversal

Rusty Windows can model this as:

- a built-in routine registry;
- loadable extension modules or plugins;
- explicit token registration;
- initialization and shutdown lifecycle hooks;
- typed error and duplicate-name handling.

## 6. Startup configuration and assignments

The loader reads startup configuration and assigns system directories.
The +B source identifies AMOS directory groups such as:

- AMOSPro_System;
- AMOSPro_Accessories;
- AMOSPro_Productivity1;
- AMOSPro_Productivity2;
- AMOSPro_Tutorial;
- AMOSPro_Examples;
- AMOSPro_Compiler;
- AMOSPro_Extras.

The source also creates ASSIGN-style mappings through DOS commands.

On Windows, these should not become Amiga low-level DOS emulation. A bounded
configuration object and explicit path mapping can preserve observable
device/assign behavior without reproducing DOS/`Assign` internals.

## 7. Workbench, CLI and startup mode

Cold start distinguishes CLI and Workbench startup:

- CLI startup keeps command-line state;
- Workbench startup receives a startup message;
- AUTOEXEC.AMOS or the selected program is loaded;
- `WOption` selects/adjusts Workbench display behavior;
- panic messages are retained for startup cleanup.

The loader is a host integration layer, not a BASIC interpreter. Rusty
Windows can use command-line arguments and a host window/console without
matching the Amiga startup message internals.

## 8. Error and panic cleanup

The loader has dedicated failure paths for:

- cannot load editor;
- out of memory;
- installation failure;
- bad extension;
- cannot read system files;
- automatic program load failure.

The general exit path:

1. calls registered end routines;
2. closes open files/printer/equates/includes;
3. shuts down editor and monitor;
4. frees remaining editor/program structures;
5. frees mouse/file-selector data;
6. restores Workbench and system libraries;
7. closes DOS/graphics/Intuition/icon/math libraries;
8. unloads the AMOS segment;
9. displays the panic message.

Rusty Windows should replace this with a structured cleanup/lifecycle API,
not a flat panic exit. It should release all resources even after partial
startup failure.

## 9. Deferred Windows/Rust compatibility questions

1. **Executable format:** how to represent loaded AMOS segments in a Windows
   process without running Amiga code.
2. **AUTOEXEC/ASSIGN:** bounded explicit path mapping vs full Amiga
   assign emulation.
3. **Workbench/CLI startup:** host window, console or VS Code launch.
4. **Program structure:** preserve text/banks/includes independently of
   Amiga HUNK memory.
5. **Editor/monitor load:** load host components as modules/components,
   not executable segment lists.
6. **Library loading:** use typed Rust registries or plugin modules rather
   than relative offsets and patched jump tables.
7. **Resource banks:** use open text/structured data for formats where
   practical.
8. **Panic handling:** expose typed startup errors and an optional
   retry/editor fallback.
9. **Extension lifecycle:** discuss reset versus end, callback ordering,
   device/audio cleanup, bank-change notification and requester restoration
   before replacing Amiga extension hooks.

No Windows loader format, plugin format or resource format is approved by
this analysis.

## 10. Source map

| Area | Source |
|---|---|
| HUNK startup | `Hunk_1`, `Cold_Start`, `Init_Fin` |
| Program structure/load/run | `L_Prg_NewStructure`, `L_Prg_New`, `L_Prg_Load`, `L_Prg_RunIt` |
| Editor loading | `Edit_Load`, `Ed_Cold`, `Ed_Loop` |
| Monitor loading | `Mon_Load`, `Mon_Free`, resource-bank handling |
| Program/monitor segments | `Program_Load`, `Program_Free` |
| Library loading | `Libraries_Load`, `Library_Load`, `Library_Patch`, `Library_Reloc` |
| Extensions | `Ll_*`, `Library_Init`, `Ext_*` |
| Assigns/path startup | `AutoAssigns`, `DoAssign`, `Sys_AddPath` |
| Cleanup | `TheEnd`, `TheEndMm`, `Libraries_Stop`, `Libraries_Free` |

