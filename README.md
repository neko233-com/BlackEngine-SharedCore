# BlackEngine-SharedCore

English | [简体中文](README-CN.md)

Deterministic, dependency-free shared foundation for BlackEngine, all platform modules and gameplay demos. Pure Wang, integer-only, safe for Hybrid AOT/WangLib hot updates and lockstep replay.

## Features

- **Math**: `Clamp`, `LerpInt`, `Approach`, `WrapInt`
- **Deterministic RNG**: Park-Miller `NewRng`, `NextInt`, `NextRange`, `NextPermille`, `StateOf`, `RestoreRng` (state save/restore for replay)
- **Fixed-step clock**: `NewClock`, `AdvanceMs` with accumulator, spiral-of-death guard and `DroppedMs`, `AlphaPermille`
- **Input edges**: `InputMap` with `SetAction`, `Pressed`, `Held`, `Released`, `EndInputFrame` shared by touch/keyboard/gamepad backends
- **Event bus**: `On`, `Off`, `Emit`, `Drain` with deterministic FIFO delivery limited to subscribed topics
- **Versioned save envelope**: `SealEnvelope`, `VerifyEnvelope`, `EnvelopeVersion`, `EnvelopePayload` (`BESC1|version|len|sha256|payload`)


## Bounded event mailbox (additive)

The existing subscribed `EventBus` keeps its semantics. For a game-system
handoff that must not grow without bound, use the separate one-owner
`EventMailbox`. It is a fixed-resident FIFO, not a thread-safe channel,
a coroutine scheduler, a transport, or a subscriber-dispatch system.

```wang
const mailbox = NewEventMailbox(64, 65536, 4096);
// Status values are explicit; the caller chooses retry, yield or drop.
const status = PublishEvent(mailbox, "damage", "target=17");
const received = ReceiveEvent(mailbox);
CloseEventMailbox(mailbox);
```

Allocate 1–65,536 slots at construction, a logical queued UTF-8 budget of
1 byte–64 MiB, and up to 1 MiB per event (topic and payload combined), with
the event maximum no greater than the queue budget.
The topic must contain 1–128 Unicode scalars. UTF-8 bytes, not Unicode scalar
counts, determine the byte budget; this is **not** physical RSS accounting.
The queue holds at most its configured resident count. Publication returns
`Ok`, `InvalidConfiguration`, `Closed`, `InvalidTopic`, `QueueFull`,
`EventTooLarge` or `ByteBudgetExceeded`. A refusal changes neither queued
items nor credits. Receive returns `Ok` with the copied topic/payload,
`Empty`, `Closed`, or `InvalidConfiguration`; retired string slots and
their charges are cleared before reuse. Close rejects new work but drains
previously accepted events in FIFO order; there is no cancel/discard API.
Mailbox state and resident lists are private. Use scalar getters `IsValid()`,
`IsClosed()`, `GetCapacity()`, `GetCount()`, `GetQueuedUtf8Bytes()`, and
`GetResidentSlotCount()`. Read receipts expose only `IsOk()`, `GetCode()`,
`GetTopic()`, `GetPayload()`; callers cannot change the private fields.

Target: Wang 1.1.0, CWANG=0; intended for BlackEngine >=0.5.0. Existing
package metadata and explicit `wang-toolchain.toml` (1.0.11) are unchanged
pending the 1.1.0 qualification; `blackengine-module.toml` already declares
`>=0.5.0`. The added mailbox source is scoped-verified on released Wang 1.1.0 for
macOS ARM64 development, CWANG=0; this is not a package release or another
platform qualification. No automatic
vendored engine migration or cross-thread compatibility claim.

## Test

```bash
wang test tests/SharedCore.test.wang
wang test --native tests/SharedCore.test.wang
```

Earlier baseline documentation reported 6/6 VM and native tests (not rerun).
The four new focused `tests/EventMailbox.test.wang` cases passed strict ownership
check (61 functions, 2 modules, zero diagnostics) and Source/WBC/native each
4/4, with zero failed, skipped or unsupported cases, on released Wang 1.1.0
macOS ARM64, CWANG=0. Only the affected test file was executed.

## Use

Vendored into BlackEngine at `packages/shared-core` and wired into all 8 platform modules as a shared capability.
