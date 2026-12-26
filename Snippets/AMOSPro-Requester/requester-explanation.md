# AMOSPro Requester extension: system requester routing

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and sources

This overview traces the Requester extension's three BASIC commands and
the graphics-library routes they select. It concerns intercepted Amiga
system requesters, not AMOS's general menu engine or a complete catalogue of
all dialogs. Source observations below are static; no Amiga runtime or
interactive requester tests were performed for this overview.

The primary references are the
annotated Requester extension
and original source.
The original identifies Francois Lionet as author and contains its own MIT
copyright and permission notices. This overview summarizes behavior rather
than copying source; check the applicable terms before reuse. Additional
references are the annotated graphics library,
annotated loader,
AMOSPro Help
and the local Intuition autodocs.
The autodocs and other reference material have their own provenance and
terms; do not assume the extension's license applies to them. Annotated copies
may not compile.

## BASIC surface

The token table
defines three parameterless instructions and no functions:

| Instruction | Value sent | Intended routing |
| --- | ---: | --- |
| `REQUEST ON` | -1 | Prefer the AMOS requester. |
| `REQUEST OFF` | 0 | Suppress intercepted requesters. |
| `REQUEST WB` | 1 | Prefer the previously installed Workbench/system requester. |

These commands set a mode for **later** requests; they do not themselves
open a dialog. Each calls system vector `Request_OnOff`, entry 100, whose
graphics-library implementation stores the low word in `T_ReqFlag`. The
actual route also depends on AMOS/Workbench state, as described below.
Help describes `REQUEST ON` as the default and `REQUEST OFF` as suppressing
system requesters, for example prompts to insert a disk. This applies to
the traced interception paths, not necessarily every requester in the system.

`FSEL$` is a separate BASIC file-selector surface in the
main library, not a token defined
by this extension. Its relationship to these system-requester hooks is not
established by this overview.

## Initialization, reset and shutdown

The extension's `Cold` routine checks the `APex` signature, installs `Warm`
as the reset callback in zero-based extension slot 2, and returns slot 2
and the shared version word. `Warm` branches to `REQUEST ON`. The loader's
`Reset_Request` explicitly invokes that callback, if present, before the
traced editor-load path. See
extension lifecycle
and loader reset.

Separately, graphics startup calls `WRequest_Start` for AMOS version 2.0 or
later. It installs Intuition requester hooks using Exec `SetFunction`, saves
the previous vectors and sets the default routing flag to -1. It patches
`AutoRequest`; when Exec's version check is at least 36, it also patches
`EasyRequestArgs`. Graphics shutdown restores the saved vectors. The
extension's `Cold` routine is therefore not the code that installs or
removes those system hooks. See
graphics startup/shutdown and
hook setup.

The saved-vector restoration does not locally check whether another component
changed a vector after installation. Ordering and effects in a multitasking
system require separate verification; the original patching mechanism is
not a prescribed Windows design.

## Routing behavior

The requester dispatcher handles
calls reaching the patched vectors:

1. If an AMOS/Workbench flip is in progress, return zero without displaying
   an AMOS requester. A zero routing flag also returns zero.
2. With a negative flag, try the AMOS route. With a positive flag, use the
   previous system route unless Workbench is marked closed, in which case
   the code tries the AMOS route.
3. If the AMOS route is selected while AMOS is not in front, fall back to
   the previous system route. If AMOS is in front but an AMOS requester is
   already active, return zero rather than nest it.
4. On the previous-system route, if AMOS was in front the code moves it back,
   calls the saved vector, and then restores the prior front state. The saved
   routine's result is returned. A fallback call does not prove a requester
   will actually be visible if Workbench is unavailable.

These are routes through the intercepted `AutoRequest` and, on supported
versions, `EasyRequestArgs` vectors. They do not prove that alerts, other
Intuition entry points, application-specific dialogs or all filesystem
requesters are intercepted.

## AMOS requester display and interaction

On the AMOS route, `Req_Auto` prepares IntuiText and gadget labels;
`Req_Easy` formats the title, message and gadget text using `RawDoFmt`.
The Easy path splits the gadget text at its first `|` into positive and
negative text. The display routine creates a dedicated AMOS requester
screen, draws its supplied picture/palette, prints the text and creates two
interaction zones. It freezes AMAL while active and restores display state,
frees requester text storage and unfreezes AMAL on the traced exit path.
Screen-creation failure returns zero through that cleanup path.

The input loop accepts Return or an Amiga-qualified V for the positive
choice, Escape or an Amiga-qualified B for the negative choice, and mouse
zone/button input. It also checks for a disk-state change when its requester
flag requests that behavior. The AMOS path returns `-1` for the positive
choice and `0` for the negative choice. See
AMOS display setup,
input and cleanup and
text preparation.

## Contract differences and verification limits

- The local Intuition autodoc permits a null `EasyRequestArgs` IDCMP pointer,
  but `Req_Easy` reads `(a2)` without a local null check. The AutoRequest
  autodoc permits a null positive-text pointer; `Req_Auto` can record a null
  positive label, while the AMOS display path later scans that pointer.
  Reachability and runtime effects require testing.
- The AMOS Easy path implements two result zones and returns `-1`/`0`,
  while the Intuition autodoc specifies numbered gadget results and `-1`
  for a caller-supplied IDCMP event. More than two gadget labels, other
  IDCMP events and callers relying on exact return values need separate
  investigation; do not assume equivalent behavior.
- `ResData` obtains fixed-size text storage without a local allocation
  result check; `Format` and `IT_Print` show no local destination-length
  checks while copying or formatting into its sections. The possible
  failure and long-text effects are unverified.
- Suppression, a negative choice and screen-creation failure can all produce
  zero on the AMOS interception path. Do not infer the original cause from
  that result alone. Behavior of the saved system requester is separate.
- Graphics startup patches shared Intuition library vectors, whereas the
  printer extension also has a distinct requester-suppression mechanism
  involving the printer task's assumed DOS Process field. Their combined
  runtime behavior has not been verified.

## Deferred compatibility and validation

The decision log requires
discussion before adapting, replacing, deprecating or omitting Amiga-specific
requester and callback behavior. Decide separately which system-prompt
cases matter to BASIC programs, how ON/OFF/WB and front/background state
should behave, how to represent suppressed requests and errors, and what
input, multiple-choice and disk-change behavior is required. Native Windows
dialogs, a custom renderer and omission are possibilities for discussion,
not selected implementations. This does not decide the separate AMOS menu
architecture.

Future testing should cover each mode, AMOS front/back and Workbench
availability, reset, nested requests, disk insertion, keyboard/mouse
responses, null optional inputs and multi-gadget requests on legitimately
acquired Amiga hardware or emulation where feasible. Compare the AMOS and
saved-system paths; no such tests were performed for this document.
