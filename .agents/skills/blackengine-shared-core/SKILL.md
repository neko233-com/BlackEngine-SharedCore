---
name: blackengine-shared-core
description: Use deterministic BlackEngine-SharedCore primitives and the bounded one-owner game event mailbox from Wang.
---
# Use
Target Wang 1.1.0, CWANG=0, BlackEngine >=0.5.0. Keep dependency-free.

For subscribed events use the existing EventBus; for bounded handoff across game
systems on one owner use NewEventMailbox(capacity, maxQueuedUtf8Bytes, maxEventUtf8Bytes),
PublishEvent, ReceiveEvent, CloseEventMailbox. A publish is accepted only when it
returns Ok; callers decide explicit backpressure behavior. Closing rejects new
publishes and leaves accepted events available FIFO until Closed. Empty is distinct
from Closed. Topic 1–128 Unicode scalars; UTF-8 logical bytes count topic and
payload. Storage is private: inspect scalar getters; read receipts via IsOk(), GetCode(),
GetTopic(), GetPayload(). Close drains, no cancel/discard. Do not confuse aggregate
bytes with heap or share a mailbox across threads. No hidden retry/drop, no subscription dispatch from
mailbox, and no language/runtime behavior change.

Use small deterministic tests in tests/EventMailbox.test.wang; verify exact
released compiler/backend support before publishing; no automatic engine vendoring.
