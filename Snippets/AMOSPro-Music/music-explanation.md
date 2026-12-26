# AMOSPro Music extension: sound, speech and music playback

**Standalone use:** This document summarizes its own source scope, findings and compatibility boundaries. Referenced source and documentation names are optional companion materials rather than required links.

## Scope and sources

This overview maps the Music extension's BASIC surface, playback paths,
state, dependencies and deferred compatibility questions. It is not a
Windows audio design or a complete module-format specification. Statements
about source behavior are static observations; no Amiga runtime, audible or
device tests were performed for this overview.

The primary references are the
annotated Music source and
original Music source.
The original identifies Francois Lionet as author and contains its own MIT
copyright and permission notices. This overview summarizes behavior rather
than copying source; check the applicable terms before reuse. Additional
references are the annotated main library,
AMOSPro Help
and the decision log. Annotated
copies may not compile. The external MED player's provenance, license and
call contracts are not established by this extension's own license.

## BASIC surface

The token table
defines the following command and function families. Optional argument forms
are summarized, not a complete parser specification.

| Area | Instructions | Functions |
| --- | --- | --- |
| Normal music | `MUSIC`, `MUSIC OFF`, `MUSIC STOP`, `MVOLUME`, `TEMPO`, `VOICE` | `VUMETER(voice)`, `MUBASE` |
| Notes and waves | `BELL`, `BOOM`, `SHOOT`, `PLAY`, `PLAY OFF`, `VOLUME`, `NOISE TO`, `SAMPLE ... TO`, `WAVE ... TO`, `SET WAVE`, `DEL WAVE`, `SET ENVEL`, `LED ON`, `LED OFF` | - |
| Samples and file I/O | `SAM BANK`, `SAM LOOP ON/OFF`, `SAM PLAY`, `SAM RAW`, `SAM SWAP`, `SAM STOP`, `SLOAD`, `SSAVE` | `SAM SWAPPED(voice)` |
| Tracker | `TRACK LOAD`, `TRACK PLAY` with zero, one or two arguments, `TRACK STOP`, `TRACK LOOP ON` and the loop-off entry | - |
| MED | `MED LOAD`, `MED PLAY` with zero, one or two arguments, `MED STOP`, `MED CONT`, `MED MIDI ON` | - |
| Speech | `SAY` with one or two arguments, `SET TALK`, `TALK STOP`, `TALK MISC`, `MOUTH READ` | `MOUTH WIDTH`, `MOUTH HEIGHT` |

`SAM PLAY` has one-, two- and three-integer forms; `SAM RAW` accepts a
voice mask, address, length and frequency. `PLAY` has two- and three-integer
forms; `PLAY OFF` and `SAM STOP` have no-argument and mask forms. The
`SAM LOOP ON` token table encodes two no-argument forms even though one
handler reads a mask. Its OFF form also has an unusual name-reuse marker.
Parser reachability is unverified.

The tracker loop-off token is encoded as `TRACK LOOP OF`, while its routine
is named as OFF; recognition needs testing. The MED source contains a
heading mentioning MIDI OFF, but the token table exposes **MED MIDI ON**,
not a MED MIDI OFF instruction.

## Lifecycle and shared audio

`Mus_Cold` checks the `APex` signature, installs extension slot 0's data
and reset, end and bank-check callbacks, and registers the music vertical
blank (VBL) callback. It selects PAL or NTSC timing constants and stores
the sample-handler address. The reset path stops tracker and MED playback,
initializes speech settings when available, installs sample handlers,
rebuilds default noise/wave state, selects sample bank 5 and resets normal
music. The end path closes narrator and MED resources, stops tracker and
music, removes VBL and sample handlers, frees wave records and disables
audio output. See initialization and callbacks.

The original has four audio voices. Normal music, effects, samples, tracker,
MED and narrator interact with shared audio resources; their stop/start
paths are not interchangeable. The VBL routine advances envelopes,
normal-music state and tracker activity; separate sample interrupts manage
sample chunks, looping and queued swaps. The code directly accesses Amiga
audio DMA, interrupt vectors and timing registers. This describes the
original, not a requirement to emulate custom chips.
See sample interrupt and VBL entry
and sample handler installation.

The bank-change callback checks tracker and MED state and looks for normal
music bank 3. Its normal-music check compares the address and a sum of the
first four data longwords, not the whole bank; it does not validate all
music-bank offsets. Bank notifications and pointer lifetimes therefore
matter to playback. See BkCheck.

## Normal music, notes and samples

`MUSIC number` selects a song from the registered music bank and uses up to
three stacked four-voice music states. `MUSIC STOP` clears the current
state's voice counters so an earlier state can subsequently resume;
`MUSIC OFF` clears the active state and stack count. `MVOLUME` sets master
volume, `VOICE` selects music voices, and `TEMPO` updates the active music
state. The source accepts tempo 0-100 although Help describes 1-100;
whether zero produces the intended audible behavior is unverified.

`VUMETER` returns and clears a stored per-voice volume byte, rather than
measuring output audio. `MUBASE` returns the music extension's raw data-zone
address as an integer, not its current music-table pointer. These observable
interfaces need their own compatibility discussion.
See normal music handlers.

`BELL`, `BOOM`, `SHOOT` and `PLAY` start sound effects or notes. `WAVE`,
`NOISE TO` and `SAMPLE ... TO` select a future PLAY source for chosen
voices; wave and envelope commands define or remove the associated data.
`VOLUME` controls voice levels. `PLAY OFF` operates through envelope state;
it is not equivalent to disabling every sample DMA path. `LED ON/OFF`
also changes an Amiga CIA port bit associated with the power light and
audio filter; model-specific visible and audible effects need verification.
See note/effect handlers,
sample selectors
and wave handlers.

`SAM BANK` selects bank 1-16; reset selects bank 5. `SAM PLAY` resolves a
sample from that bank, while `SAM RAW` supplies a direct memory address.
Playback proceeds asynchronously. `SAM LOOP` changes per-voice repeat
state, `SAM SWAP` queues replacement data, and `SAM STOP` disables selected
audio DMA and interrupt enables without clearing all queued state.
`SAM SWAPPED` can return `1`, `0` or `-1`, whereas Help describes a
true/false result. The sample interrupt handles chunks of up to 4096 bytes
and considers a queued replacement before looping.
See sample handlers
and swap and stop.

### SLOAD and SSAVE

`SLOAD` reads from an already-open AMOS file channel into a bank or direct
address; it accepts nonnegative lengths and does not expose a successful
short read's count. The source token encodes `SLOAD channel TO address,length`
and its handler receives that parameter order; Help instead describes
`SLOAD file,length TO address`. Actual parser behavior needs verification.
`SSAVE channel,start TO end` passes `end-start` bytes to DOS and does not
report a nonnegative short write. Help describes `end` as the final byte,
so endpoint behavior also needs testing. Both expose raw-memory and file
semantics requiring a safe compatibility decision.
See SLOAD and
SSAVE.

## Tracker playback

`TRACK LOAD` reads a file into a chip/data bank named `Tracker ` and stores
the selected bank; bank 6 is the initial default. It replaces any existing
same-number bank before allocation and returns after the read without a
local module-format check. `TRACK PLAY` resolves a bank or address and
checks the preceding bank-name bytes, then initializes internal tracker
state and reads and writes module data. It stops sample DMA/interrupts and
active tracker playback on this path; it does not itself call MED STOP.

Although Help describes a starting pattern, the two-argument handler does
not use the supplied pattern. Initialization scans all 128 position bytes
and writes to computed sample locations without local module-bounds checks.
`TRACK LOOP ON` and the loop-off handler set a persistent loop flag;
`TRACK STOP` clears active tracker state and, when active, all four audio
volumes and DMA enables. It does not itself disable audio interrupts.
Audible and interaction effects are unverified.
See TRACK LOAD and bank check
and tracker stop/play.

## MED playback and MIDI

`MED LOAD` opens `medplayer.library` if needed, selects a bank, reads the
file into a bank named `Med     ` and checks for an `MMD0` or `MMD1`
signature before calling the external relocation entry. It does not locally
validate the complete module structure. Existing same-number banks are
removed before replacement allocation, and selection may change before a
later failure. The size seeks and relocation result are not checked here.

`MED PLAY` accepts an optional bank and song; an omitted bank uses the
selected bank and an omitted song uses zero. After checking the bank name,
it stops sample output and active tracker playback, invokes the external
player, and records the module address and active flag without inspecting a
play result. `MED STOP` clears the active flag but retains that address;
`MED CONT` uses the saved address when inactive. The external library's
complete contracts, module ownership and runtime behavior are unverified.
See MED load and
MED stop/play.

`MED MIDI ON` records a setting passed when a new player is initialized;
reusing an already-open library does not reapply it. Reset/end cleanup
stops playback, clears the setting and saved address, and closes the
library. The initialization-failure path also calls player release; its
partial-initialization contract is unknown.
See MED open and close.

Two bank-lifetime observations require particular care: `MedCheck`
compares the two halves of the normal bank name in reverse order when
active, and skips its check while stopped. Consequently a normal active
bank fails its first comparison on a notification, while a stopped bank can
be erased or replaced without clearing the saved continuation address.
Whether and how these paths manifest at runtime is unverified.
See MedCheck and
MED CONT.

## Speech and mouth data

`SAY` opens Amiga `translator.library` and `narrator.device` as needed.
Ordinary text is translated to phonemes; a leading `~` can select a
direct-phoneme path. The one-argument form selects synchronous speech;
the second argument's low word controls synchronous versus asynchronous
submission. Speech changes shared sound/voice and sample-handler state.

`SET TALK` configures voice parameters, `TALK MISC` changes additional
settings, and `TALK STOP` stops recorded speech. `MOUTH READ` obtains
mouth data through the narrator request; `MOUTH WIDTH` and `MOUTH HEIGHT`
read cached bytes rather than performing a device read themselves.
See narrator and SAY
and mouth read.
Windows speech synthesis is an evaluation candidate, not an approved
replacement or proof of compatible direct phonemes or mouth data.

## Source-observed issues and verification limits

- Several voice masks, sample/bank indices and raw addresses have incomplete
  local validation; `SAM RAW`, `SAM SWAP`, `SLOAD` and `SSAVE` also raise
  buffer-capacity or lifetime questions. `SSAVE` can admit a negative
  computed count after signed subtraction overflow.
- `MUSIC STOP` temporarily clears only half of its saved pointer; interrupt
  timing could expose a truncated pointer. Reset does not check default-wave
  allocation results before later use. Runtime effects are unverified.
- Tracker and MED loaders use unchecked seek results and may replace or
  change the selected bank before a later failure. Tracker initialization
  and MED relocation do not establish full module bounds locally.
- Direct phoneme inputs of lengths 1021-1023 pass the local limit but append
  beyond the 1024-byte work buffer. Speech cleanup after partial
  initialization and sample-interrupt ownership also need verification.
- Sample handler installation/removal replaces Amiga interrupt vectors;
  removal's saved-enable write clears rather than re-enables those bits.
  Audible and system effects depend on runtime state and have not been tested.
- This is a subsystem map, not an exhaustive listing of edge cases. Further
  source findings and specific deferred questions are recorded in the
  decision log.

## Deferred compatibility and validation

The decision log permits evaluating appropriately licensed open-source
graphics/audio logic and records Windows-native audio generation and speech
as candidates, not selected implementations. Before any adaptation,
replacement or omission, discuss the BASIC-visible behavior of the four
voices, scheduling, mixing, samples, waveforms, envelopes, tracker/MED
formats, MIDI, speech and mouth data. Also review bank ownership, raw
addresses, file transfers, stop/resume interactions, errors and LED/filter
effects. No particular Windows audio API, codec, speech engine or
hardware-level emulation has been approved.

Future comparisons should exercise sound and timing on real Amiga hardware
or legitimately acquired emulation where feasible, including overlapping
playback, partial I/O, malformed modules, stop/resume, bank replacement,
speech modes and reset/cleanup. Event traces and audio recordings may help,
but their feasibility and fidelity remain unverified. No such comparisons
were performed for this document.
