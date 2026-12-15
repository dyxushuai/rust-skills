# Failure analysis

Use the section that matches the contract at risk. For each claim, identify the code that enforces it and an input that would break it if the enforcement disappeared.

## Async cancellation and durable effects

Consider a worker that dequeues an item, writes it to a remote sink and then records completion.

| Interruption | What may already be true | Check |
| --- | --- | --- |
| After dequeue | The queue no longer owns the item | Who can redeliver it if the future drops? |
| During write | A prefix reached the peer | Can retry resume at the exact offset or must the connection reset? |
| After remote commit, before reply | The caller sees a timeout | Can the peer deduplicate a stable operation ID or answer a status query? |
| After reply, before local commit | A restart may replay the operation | Does recovery reconcile both records? |

A local mutex cannot make a remote commit atomic. Define delivery semantics and the lifetime of deduplication keys. If the peer offers neither reconciliation nor deduplication, surface the ambiguous outcome before retrying a non-idempotent action.

In a selection loop, identify which losing futures get dropped and which operations continue in spawned tasks. Check the exact API's cancellation guarantees. For example, restarting a partially completed Tokio write_all can repeat bytes. Test with a writer that accepts a short prefix, returns Pending and signals a barrier. Cancel there, resume and compare the full byte stream. Avoid sleep-based scheduling.

For bounded pipelines, track queued bytes, pending producers, spawned tasks and in-flight requests separately. A bounded channel with unlimited senders that each own a payload can still exhaust memory. Test downstream stalls and shutdown with a full queue. Specify who stops admission, releases permits, drains work and joins tasks.

## Shared state and atomics

Write down the linearization point of each operation and the ordering needed between threads. For a producer publishing a payload through a flag, identify the release and the acquire that observes it. Then prove the payload stays alive and cannot be overwritten during the read. Stronger ordering alone cannot establish either property.

For reuse, trace a delayed reader across removal, reclamation and reinsertion at the same address. Check generation wraparound and stale handles. Prefer a safe synchronization primitive when it expresses the contract. For a custom protocol, model a tiny state space with Loom-compatible primitives, two contenders and one reuse cycle. Record any scheduling bounds and unmodeled operations.

## Unsafe and FFI

For each dereference, raw slice, foreign callback or manual Send/Sync implementation, answer these questions.

- Which allocation owns the bytes? Check alignment, provenance, initialized range, validity of bit patterns, length arithmetic and aliasing across the whole borrow.
- Can safe code reallocate, drop or mutate the owner while the handle exists? Check panic paths and partially initialized elements. A null foreign pointer with length zero still needs explicit handling before constructing a Rust slice.
- Which allocator frees the value, on which thread and how many times? Can a callback race deregistration or reenter while a lock is held? Check ABI, unwind policy and foreign lifetime guarantees.
- Document the caller's obligations under Safety and the local justification at each unsafe operation. Run Miri on supported Rust paths and native integration tests for foreign behavior. State which paths neither check covers.

Primary references: [Rust Reference on undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html), [Rustonomicon on atomics](https://doc.rust-lang.org/nomicon/atomics.html), [Tokio selection and cancellation](https://docs.rs/tokio/latest/tokio/macro.select.html#cancellation-safety), [Loom](https://docs.rs/loom/), [Miri](https://github.com/rust-lang/miri).
