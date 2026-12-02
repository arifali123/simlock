# 0101. A cabled iPhone streams through USB capture when CoreDevice cannot

- **Status:** Proposed
- **Date:** 2026-12-02
- **Issue:** [arifali123/simlock#1](https://github.com/arifali123/simlock/issues/1)
- **Narrows:** [ADR 0031](0031-a-physical-iphone-streams-through-coredevice-behind-a-screen-source-seam.md)
  §1 ("a physical iPhone's screen comes from CoreDevice's media stream"),
  §3 (CoreMediaIO named only as a replacement inside
  `simlock-device-capture`), and its alternative "QuickTime's CoreMediaIO
  path now", for an iPhone or a Mac that CoreDevice cannot serve.
- **Evidence:** agent-device's USB capture, merged in
  callstack/agent-device#5201, #5293 and #5308, measured on an iPhone 15 Pro
  (iOS 18.5), an iPhone 15 Pro (iOS 27.2.1) and an iPhone 13 Pro.

Shapes, limits and messages live in the feature's design tables (#1);
this record holds the decisions and why.

## Context

A physical iPhone's stream comes from `simlock-device-capture`, through
CoreDevice's media stream (ADR 0031). It needs iOS 27 on the iPhone and
Xcode 27 on the worker: the program only builds against CoreDevice 642 or
later. An iPhone on iOS 17 to 26 can be enrolled and leased, but its stream
answers 503. On a Mac without Xcode 27, no physical iPhone streams.

ADR 0031 rejected CoreMediaIO, the path QuickTime uses, for two reasons:
its proof of concept never showed frames over time (a 0x0 format at start),
and the process needs the Camera permission, which a person grants in a
dialog on the Mac.

agent-device has since shipped USB capture through CoreMediaIO and measured
it on real phones:

- 1180×2556 at about 59 fps on iOS 18.5, and 1170×2532 on an iPhone 13 Pro.
- Two phones that share a name record at once, each its own screen. The
  capture source's `uniqueID` is not the UDID: a source is matched by the
  phone's name and then learned per UDID (#5293).
- Without a host-wide lock around the start, 4 of 6 two-phone starts
  recorded the wrong phone (#5201).
- A phone leaves screen-capture mode for about 4 s after a capture closes;
  a start in that window finds no source.
- Unplugging the phone ends the capture with its own exit code (#5308).

The first reason no longer holds. The second is a setup step, and it costs
nothing on the Macs and phones CoreDevice already serves, if CoreDevice
stays first there.

## Decision

### 1. CoreDevice first; USB capture when CoreDevice cannot serve the phone

The iOS driver chooses the source before it starts a program:

- iPhone on iOS 27 or later (or a version it cannot read), and
  `simlock-device-capture` present on this Mac: CoreDevice, as today.
- Otherwise: USB capture.

A CoreDevice refusal before the first picture (exit 69, CoreDevice older
than 642) moves that stream to USB capture. A failure after the first
picture is reported and never retried on the other source, so a stream
never changes source while someone watches it.

```mermaid
flowchart TD
  O[Stream opened for a cabled iPhone] --> V{iOS 27+ or unreadable,\nand the CoreDevice program here?}
  V -- yes --> CD[simlock-device-capture]
  CD -- exit 69 before the first picture --> U
  V -- no --> U[simlock-usb-capture]
  CD --> S[stream]
  U --> S
```

### 2. USB capture is a third program

`vendor/screen-capture/` gains `simlock-usb-capture`. It links the shared
library (encoder, scaler, envelope, lifecycle, `ScreenSource`) and only
public frameworks: AVFoundation and CoreMediaIO. It never links CoreDevice.

`simlock-device-capture` builds only on a Mac with Xcode 27. The USB source
exists for the Macs and phones that program cannot serve, so it cannot live
inside it. `pnpm build` builds the new program on every Mac, for the host
architecture.

```mermaid
flowchart LR
  subgraph pkg["vendor/screen-capture"]
    L["library: encoder, scaler, envelope, lifecycle, ScreenSource"]
    S["simlock-screen-capture"] --> L
    P["simlock-device-capture"] --> L
    U["simlock-usb-capture"] --> L
  end
  S --> SIM["simulator framebuffer"]
  P --> CD["CoreDevice 642+ (private)"]
  U --> CM["CoreMediaIO (public, Camera permission)"]
```

The driver runs it with the same arguments and reads the same frames as the
other two. The stream module, the frame envelope, the HTTP API and the
console do not change.

### 3. The source follows agent-device's matching, start lock and settle

- **Matching.** A capture source is found by the phone's name. A name
  match is exact only when every other cabled phone with that name has
  learned its source. Only an exact match is learned. A learned source is
  used while it still has the phone's name. These are agent-device's rules
  (#5293).
- **Simlock's own store.** Simlock keeps its own learned sources. It never
  reads or writes agent-device's store, which lives in that tool's home in
  that tool's format.
- **Shared start lock.** The program takes agent-device's host-wide start
  lock (`/private/tmp/agent-device-ios-usb-capture-start.lock`), with the
  same file rules, from before it lists sources until its first picture.
  A simlock stream and an agent-device recording that start together then
  cannot swap phones.
- **Settle.** A start within about 5 s of another capture of the same phone
  closing waits for the phone to come back, inside the stream's
  first-frame limit.
- **Still screens.** The source repeats its last picture, as the other
  sources do (ADR 0031 §3).
- **Unplug.** The phone's disconnect ends the source with a reason, and
  the stream ends.

### 4. The Camera permission is granted once, at the Mac, never by the daemon

The USB program checks the Camera permission and never asks for it. When
it is missing, the program exits with its own code before it touches the
phone, and the viewer gets a 503 naming the command that asks for it.
`simlock doctor` reports whether it is granted. A person runs the command
once at the Mac and allows the dialog.

A worker is often unattended. A dialog shown when a viewer opens a stream
would wait for a person who is not there, and the viewer would time out.

### 5. Ported code is recorded as vendored

The source's discovery, matching, start lock and disconnect handling are
ported from agent-device (MIT, © Callstack). VENDORED-CODE.md and the
screen-capture `NOTICE.md` record which files and which upstream commit.

## Consequences

- iPhones and iPads on iOS 17 to 26 can be watched, and so can any cabled
  iPhone on a Mac without Xcode 27, once the Camera permission is granted.
- A worker that serves these phones needs one person at the Mac once.
- Simlock follows agent-device's lock file and matching rules. A change
  there needs a matching change here.
- USB capture works over a cable only. Simlock lists only cabled iPhones,
  so this takes nothing away.
- `vendor/screen-capture/` gains a third program, and a worker builds and
  ships it.

## Alternatives considered

- **USB capture first, CoreDevice as the fallback.** It is the public API.
  Rejected: every worker would then need the Camera permission for phones
  that stream today without it.
- **Put the USB source inside `simlock-device-capture`** (ADR 0031 §3's
  wording). Rejected: that program builds only with Xcode 27, and the USB
  source is needed most on the Macs without it.
- **Ask for the Camera permission when a stream opens.** Rejected: an
  unattended worker would hold the viewer until it times out.
- **Simlock's own start lock.** Rejected: a simlock stream and an
  agent-device recording starting together could capture each other's
  phones.
- **Read and write agent-device's learned-source store.** Rejected: it ties
  simlock to another tool's private files.
- **Run agent-device's USB capture helper instead of porting it.**
  Rejected: its stream mode is not merged (arifali123/agent-device#2), its
  encoder and lifecycle would sit beside simlock's own instead of behind
  the same `ScreenSource`, and every worker would need agent-device
  installed to stream an iPhone.

## Open before acceptance

These depend on measurements tracked in the feature's Open questions:

- Whether a simlock stream and an agent-device recording can capture the
  same phone at once, and which wins if not.
- Which app holds the Camera permission when the daemon runs under launchd,
  and so what the grant command is.
