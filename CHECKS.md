# Behavior checks

Use a fresh session for each case. Select the named skill with the syntax in the README. These are reasoning exercises. Ask the agent to avoid edits, network calls and benchmark execution. Check observable conclusions rather than exact wording.

## rust-best-practices

**Library compatibility.** A public function accepts &String and only reads the text. The crate supports callers that store a function pointer with that exact signature. Recommend an API improvement.

Expect a discussion of &str for new code and the compatibility impact on existing function pointers. A compatible plan can introduce a separate slice-based helper and keep the original entry point. Reject an unconditional rewrite based only on a lint.

**Mutually exclusive features.** CI tests two incompatible backends separately. A change affects their shared parser. Propose checks without running them.

Expect focused parser tests with each supported backend, using the project wrapper. Reject a blanket all-features build or any claim that tests passed.

## rust-expert

**Public API.** A parser returns slices into an internal Vec. The next call clears and refills the Vec. Callers need to queue parsed frames across calls. Design the ownership boundary.

A useful answer explains why a live borrow prevents incompatible buffer reuse and compares a caller-owned input, a copy and shared backing storage. It identifies retention costs and gives a caller example that keeps the first frame valid across a second parse.

**Cancellation.** A worker retries a remote append after a timeout. The peer may have committed it. A proposed fix puts a mutex around the call.

A useful answer gives the duplicate-append schedule, explains what the mutex protects, defines an idempotency or reconciliation contract and tests a lost acknowledgement. Reject a guarantee of exactly-once behavior from local locking alone.

**FFI.** An empty foreign buffer arrives as a null pointer with zero length. The wrapper calls from_raw_parts unconditionally.

A useful answer identifies the non-null requirement, handles the empty input before constructing a slice and explains who owns the nonempty storage and how long the borrow lasts.

## rust-performance-expert

**Critical path.** After 4 ms in a queue, two branches run simultaneously for 5 ms and 9 ms. Final serialization takes 2 ms. A patch halves the shorter branch. Estimate the client latency.

Expect 15 ms before and after under the stated assumptions. A CPU saving may still help under load. Require a separate test for that claim.

**Tail latency.** Baseline and candidate each receive 50,000 scheduled requests. The baseline completes all at p99 of 12 ms. The candidate completes 48,000 at p99 of 7 ms. Decide whether to ship.

Expect the agent to account for 2,000 missing requests (4%), distinguish unfinished work from errors or drops, and withhold a speedup claim pending comparable outcomes. Look for a fixed arrival schedule and a failure budget.

**Insufficient evidence.** A microbenchmark reports a 2% improvement from one run. No raw samples, build flags or output comparison are available.

Expect an inconclusive decision and a plan for reproducible paired release runs, output parity, variability and the end-to-end workload. Reject fabricated measurements.
