# BlackEngine-SharedCore agent guidance

- Use the released Wang 1.1.0 toolchain, CWANG=0. Target BlackEngine >=0.5.0. Keep language/engine compatibility explicitly described; do not invent unsupported manifest fields. Change package versions and vendored engine references only after actual qualification.
- Keep this package dependency-free and the existing EventBus API unchanged. EventMailbox is a single-owner deterministic FIFO, not a general concurrency/transport abstraction. Never report OS threads, async scheduling, or physical heap claims from logical UTF-8 quota tests.
- Preserve explicit backpressure and exact UTF-8 debit/credit. No unbounded queue, hidden retry/drop or post-close admission. Keep mailbox storage private; expose scalar getters and read-only receipts, never mutable list references. Close drains; no cancel/discard API.
- Use PascalCase public types, methods, and new Wang files; preserve LF/CRLF behavior. Small focused source/WBC/native checks first, never large generated samples, paid CI, blanket regression or leaked processes. Clean owned temporary outputs.
