# AMOSPro IO Ports extension: serial, printer and parallel devices

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and sources

This overview traces the extension's BASIC surface, device lifecycle, I/O
paths, Amiga dependencies and compatibility questions. It is not a Windows
implementation design. Source observations and Help descriptions are
distinguished below; no device or Amiga runtime tests were performed.

The primary references are the
annotated extension and
original extension.
The original identifies Francois Lionet as author and contains its own MIT
copyright and permission notices. This overview summarizes behavior rather
than copying source; check the relevant terms before reuse. Additional
references are the annotated main library,
AMOSPro Help,
and the original parallel
and printer
device includes. The Commodore includes carry their own notices; do not assume
the extension's license applies to them. Annotated copies may not compile.

## BASIC surface

The token table
defines these instructions and functions. Arguments are schematic; see Help
and the source entries for details.

| Area | Instructions | Functions |
| --- | --- | --- |
| Serial | `SERIAL OPEN channel,unit` or `channel,unit,shared,xdisabled,7wires`; `SERIAL CLOSE [channel]`; `SPEED`, `BITS`, `PARITY`, `X`, `BUF`, `FAST`, `SLOW`, `SEND`, `OUT`, `ABORT`, each prefixed `SERIAL` | `SERIAL CHECK(channel)`, `ERROR(channel)`, `STATUS(channel)`, `BASE(channel)`, `GET(channel)`, `INPUT$(channel)` |
| Printer | `PRINTER OPEN`, `CLOSE`, `SEND`, `OUT`, `ABORT`; `PRINTER DUMP`, `DUMP x1,y1 TO x2,y2`, or `DUMP x1,y1 TO x2,y2,px,py,s` | `PRINTER CHECK`, `ONLINE`, `BASE`, `ERROR` |
| Parallel | `PARALLEL OPEN`, `CLOSE`, `SEND`, `OUT`, `ABORT` | `PARALLEL CHECK`, `STATUS`, `BASE`, `ERROR`, `INPUT$(length)` or `INPUT$(length,stop)` |

Abbreviated instruction and function names in each row retain that row's
prefix. `SERIAL SPEED` occurs twice in the source token table.
The final `PARALLEL INPUT$` form ends with `-2`, normally a continuation
marker, immediately before the table terminator; its effect on parsing is
unverified. `LPRINT` is a related main-library facility, not a token defined
by this extension.

## Shared lifecycle and request handling

`IOCold` checks the `APex` signature, registers the extension data and
screen-reset/quit callbacks, and returns zero-based slot 5 and version word
`$0200`. Its data zone contains four serial channel records and one each for
printer and parallel. The two callbacks share a cleanup path that closes all
six records. See IOCold and cleanup.

The main-library device helpers
create an Exec message port and extended IORequest, open the named device
and track open/operation state. The close helper attempts abort/wait when
an operation is recorded, closes the device and releases the request and
port. The helpers also register a generic device cleanup callback; the
extension's reset/quit callbacks explicitly close its own records.

`Dev.SendIO` starts asynchronous work; `Dev.DoIO` waits synchronously and
routes nonzero results to device error handling. Both wait for a previously
recorded asynchronous request before submitting the next operation, but
ignore that wait's error result. `CHECK` returns `0` when a request is
pending and `-1` when complete or no operation is recorded; checking does
not reap the reply. `ABORT` requests cancellation and waits but does not test
whether cancellation succeeded. Operation state is not cleared there.
These observations do not establish device-level completion or cancellation
guarantees.

## Serial device

### Open and configuration

`SERIAL OPEN` accepts logical channels 0 through 3 and a physical unit. The
two-argument form supplies zero for `shared`, `xdisabled` and `7wires`. In
the source, zero `xdisabled` sets the disable-XON/XOFF flag, while nonzero
clears it. Unit zero retains device-provided settings before `SETPARAMS`;
nonzero units receive the source's Minitel defaults: 1200 baud, seven data
bits, one stop bit, even parity and disabled XON/XOFF. A failed
`SETPARAMS` after opening does not explicitly close the device on that path.
See serial open.

`SPEED`, `BITS`, `PARITY`, `X`, `BUF`, `FAST` and `SLOW` update IORequest
fields and submit synchronous `SETPARAMS`. Baud and buffer lengths receive
no local range check; bit counts use low bytes. `SERIAL X` disables
XON/XOFF for the full longword value `-1`; other values enable it and set
the control-character longword.

`SERIAL FAST` clears parity enable and mark/space mode, disables XON/XOFF,
selects eight read/write bits and sets a high-speed flag. Help instead says
even parity. `SERIAL SLOW` clears only the high-speed flag; it does not
restore those other settings. For parity selectors 2 and 3, the source sets
mark/space flags but does not set the parity-enable flag. Actual device
behavior and the Help discrepancy need testing.
See serial configuration.

### Input, output and status

- `SERIAL SEND` submits a nonempty AMOS string asynchronously, pointing at
  the string bytes. `SERIAL OUT` submits a raw address and positive length
  asynchronously. Neither path establishes the buffer's lifetime here.
- `SERIAL GET` synchronously queries available input and returns `-1` if
  none is reported, otherwise reads one byte and returns it as 0-255.
  `SERIAL INPUT$` queries the count, returns an empty string for zero, or
  reads that count into a newly allocated string. Counts at or above
  `$FFC0` are rejected.
- `SERIAL STATUS` queries and returns the status word; `SERIAL ERROR`
  returns the existing IORequest error byte zero-extended. `SERIAL BASE`
  exposes the IORequest address as a BASIC integer.

The input and output implementations are in the
serial I/O entries;
status and base are in the
serial status entries.

## Printer device

`PRINTER OPEN` first closes the cached DOS printer handle used by `LPRINT`,
then opens `printer.device` unit 0. It looks up a task named
`printer.device`, assumes it is a DOS Process and replaces its requester
window pointer with `-1` if found. `PRINTER CLOSE` attempts to restore the
saved value before closing. A saved zero skips restoration; reset/quit
uses the generic close helper directly rather than this restoration path.
The consequences and task lifetime are unverified.
See printer open/close
and PRT_Close.

`PRINTER SEND` asynchronously sends a nonempty string with `CMD_WRITE`.
`PRINTER OUT` asynchronously submits a raw address with `PRD_RAWWRITE`;
only zero length is rejected locally, so negative longwords also reach the
device. `PRINTER ONLINE` performs a synchronous query and returns `-1` only
when the reported actual count is one and bit 0 of the first result byte is
clear. `CHECK`, `ERROR`, `BASE` and `ABORT` use the shared mechanisms above;
`BASE` exposes the printer IORequest address.

### Screen dumps

The three `PRINTER DUMP` forms use the current screen. The no-argument
form requests the full screen with full-page/aspect flags. The four-argument
form prepares a rectangle and calculates destination fractions with integer
division; the seven-argument form also supplies destination dimensions and
special flags. Rectangle width and height are word-sized differences; the
shared preparation helper does not itself check rectangle ordering or screen
bounds.

The shared dump allocates a 32-entry graphics colour map, copies the screen
palette, supplies the AMOS raster port, source rectangle, mode fields and
destination settings to `PRD_DUMPRPORT`, and normally frees the map after
the synchronous request. This depends on Amiga screen, graphics and printer
structures; it is not evidence that Windows printing will provide identical
rendering. See dump preparation
and dump execution.

## Parallel device

`PARALLEL OPEN` closes the cached `LPRINT` handle and opens
`parallel.device` unit 0. `PARALLEL SEND` synchronously calls `CMD_WRITE`
for a nonempty string, contrary to Help's description of an immediate
multitasking send. `PARALLEL OUT` passes a raw address and nonzero length
to a synchronous request; negative lengths are not locally rejected.

The source selects printer `PRD_RAWWRITE` for `PARALLEL OUT`, but its
numeric command is also `PDCMD_QUERY` for `parallel.device`. Actual device
behavior is unverified: do not assume this path performs a raw write.
See parallel output
and the separate printer
and parallel
command definitions.

`PARALLEL INPUT$(length)` clears the request's EOF-mode flag without issuing
a separate `SETPARAMS`. The optional-stop form uses the low byte of `stop`,
enables EOF mode and, when needed, fills eight termination entries and sends
`SETPARAMS`. Parameter changes can precede length validation. The shared
read accepts lengths 1 through `$FFBF`, requests a synchronous read and
sets the returned string's length to the requested count before reading.
It does not adjust that length from `IO_ACTUAL` after a short successful
read. Help describes waiting for data and an optional stop character;
actual device timing, timeout and early-termination behavior need testing.
See parallel input.

`PARALLEL STATUS` returns the queried `IO_PARSTATUS` byte. The included
`parallel.i` defines bit 0 as busy, bit 1 as paper out, bit 2 as selected,
and bit 3 as direction; Help lists bits 0 and 2 in the opposite order.
The include notes older definitions had those bits swapped. Determine the
correct device/version behavior before selecting a compatibility mapping.
`PARALLEL ERROR`, `CHECK`, `BASE` and `ABORT` follow the shared behavior;
`BASE` exposes the IORequest address.

## Source-observed issues and verification limits

- Serial and printer asynchronous output sets request data/length fields
  before the shared helper waits for an earlier asynchronous operation on the
  same request. The effect, and the lifetime of passed string/raw buffers,
  require runtime investigation.
- Serial and parallel string reads set their result length before the read
  and do not adjust it to the actual count. For requested or queried counts
  32766-65471, signed-word indexing in string-space bookkeeping calculates
  a high-water mark before the allocation start. Runtime consequences are
  unverified.
- The seven-argument printer dump saves registers without a matching restore
  on its normal success path; the return path appears stack-unbalanced.
  Colour-map allocation failure also reaches a stack pop without the normal
  preceding push, and a device-error transfer can bypass map cleanup.
  Reachability and runtime effects remain unverified.
- A no-argument printer dump does not reset stored source X/Y after a
  parameterized dump. `PRINTER ONLINE` and `PARALLEL STATUS` do not locally
  initialize every request field before querying. Effects depend on device
  behavior and prior state.
- Error-returning device calls, asynchronous completion, cancellation,
  partial reads/writes, requester restoration and reset/quit behavior have
  not been tested on hardware or emulation.

## Deferred Windows compatibility

The decision log permits
considering a Windows `COMx` mapping for serial devices, proposes file-backed
parallel output and virtual input as options, and calls for investigation of
Windows printing for printer text and possible graphics. These are not
complete designs or approval to implement. Physical parallel ports and
connections to an Amiga remain separate questions.

Before adapting, replacing, deprecating or omitting behavior, discuss port
selection and configuration, input sources and stop bytes, blocking versus
asynchronous behavior, completion/abort/status/error semantics, lifecycle
and device contention. The BASIC-visible `BASE` addresses and raw-memory
`OUT` arguments require an explicit safe compatibility decision. Printer
text, raw control sequences, graphics, palette and scaling also need separate
evaluation. No Amiga IORequest, message-port, task-field or hardware layout is
prescribed as a Rust representation.

Future validation should compare Help, source and real device behavior using
serial loopback, parallel input/output and printer or controlled device
substitutes, including empty and partial I/O, pending operations, errors,
reset/close and screen-dump variants. Use legitimately acquired hardware or
emulation where feasible; none of these tests has been run for this overview.
