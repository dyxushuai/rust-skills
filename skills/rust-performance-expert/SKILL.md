---
name: rust-performance-expert
description: Diagnose Rust CPU, memory, allocation, contention, async throughput and tail latency problems. Use for profiling, benchmark design, performance regressions and evidence-based optimization of Rust hot paths. Skip style reviews and routine release builds.
---

# Rust performance investigation

Frame the decision as a measurable question. Name the workload, unit of useful work, target metric and correctness constraints. If the request is read-only, produce a ranked investigation plan from available evidence. Never invent a baseline or a speedup.

## Freeze the comparison

1. Record the revision, dirty changes, locked dependencies, compiler and backend, release profile, features, target CPU, allocator, worker count and resource limits. Follow the repository's toolchain and build wrapper. Use release builds for timed runs. Keep profiling builds separate if symbols or instrumentation change code generation.
2. Fix the input distribution, arrival schedule, warm-up, cache state, repetitions and stopping rule. Include a representative workload and a stress case. Reserve an independent workload when tuning parameters repeatedly.
3. Define acceptance before editing. Pick a primary metric, meaningful improvement, tolerable regressions and output equivalence. Count attempted, completed, failed, dropped and outstanding work. Detect reordered outputs, hidden retries and deferred cleanup.
4. Run the unchanged baseline repeatedly to estimate noise. If the setup cannot distinguish the target improvement, fix the experiment first.

## Find the limiting resource

Trace one request from arrival to observed result. Draw parallel branches, serial dependencies and queue boundaries. Time the critical path separately from total CPU work. Mark external waits and work after acknowledgment. Read [Measurement and diagnosis](references/measurement.md) for the relevant probe and failure checks.

Choose the next experiment by its ability to distinguish competing explanations. For example, if throughput plateaus with idle cores, compare queue wait, lock wait and downstream service time before changing the worker count. State what observation would disprove the leading hypothesis.

## Change one cause

- Start at the dominant cost. Check avoidable work, repeated scans, batching and data representation before local instruction tuning. Estimate the maximum plausible end-to-end effect from the measured fraction on the serial path.
- Compare a simple safe implementation against the proposed optimization. Preserve a reference for differential tests. Reject extra complexity when the measured gain falls within run-to-run variation.
- For atomics, SIMD, raw pointers or unchecked indexing, describe the invariant, fallback path and adversarial tests. Use rust-expert if available for the safety review. Never trade correctness for speed without an explicit change to the contract.
- For caches and pools, measure retention after bursts, eviction cost and stale results. For batching, measure low-load waiting and saturation. For parallelism, include coordination, memory bandwidth and oversubscription.

## Validate and report

Alternate baseline and candidate runs under the same conditions. Compare paired results, independent run counts, variability and the original acceptance criteria. Recheck the end-to-end workload even when a microbenchmark wins. Report any failure of output parity before interpreting speed.

Give a decision (adopt, reject or inconclusive), evidence, exact reproduction commands, residual risks and rollback. Separate measured results, plausible causes and unrun checks. When profiling is blocked, identify the missing observation and the least intrusive available substitute.
