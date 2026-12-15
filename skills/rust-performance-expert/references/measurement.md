# Measurement and diagnosis

## Match the probe to the symptom

| Symptom | First measurement | Discriminating test |
| --- | --- | --- |
| One busy core | Sample optimized stacks with symbols using perf or a platform profiler | Vary input size to separate repeated work from a large constant cost |
| Scaling stalls | Compare per-core CPU, runnable tasks, lock waits and context switches | Sweep workers at fixed offered load, then repeat with independent shards |
| High RSS after bursts | Compare allocation sites, live bytes, retained capacity and resident memory over time | Replay one large input followed by small inputs. Check whether a tiny slice retains a large backing allocation |
| CPU rises with larger working sets | Measure cycles per item and relevant hardware events across sizes | Hold work constant, change access order or split hot fields from cold fields |
| Async p99 spikes | Timestamp queue entry, dequeue, first poll, external wait and completion | Replace downstream work with a controlled stub in a separate diagnostic run |
| Faster benchmark, flat service | Compare critical-path share, serialization and work per request | Restore real payloads, queueing, result consumption and cleanup |

A CPU flame graph shows sampled on-CPU work. Investigate blocked time separately. For Linux, start with a short diagnostic run such as the following against a locally built, representative binary.

```sh
perf stat -e task-clock,cycles,instructions,branches,branch-misses -- ./workload
perf record -g -- ./workload
perf report --stdio
```

Substitute the actual executable and workload arguments. Check counter availability, multiplexing, stack quality, CPU migration, quotas and background load. A cache-miss count alone cannot prove false sharing. Compare independent counters on separate cache lines and inspect coherence traffic where available. If hardware counters are unavailable, use stage timings and controlled input sweeps. Keep instrumentation overhead out of the final timing run.

## Avoid misleading latency results

- Use a monotonic clock within a process. Across machines, measure round trips at one endpoint or quantify clock error. Preserve intended arrival times in fixed-rate tests. A driver that waits for each response reduces demand during stalls and can hide tail latency.
- Example: two concurrent calls take 6 ms and 8 ms after a 2 ms queue wait, followed by 1 ms of serialization. With simultaneous starts and no other waits, the client sees 11 ms. Saving 3 ms on the shorter branch alone leaves that path at 11 ms.
- Report offered and achieved rates. If the candidate completes 95,000 of 100,000 scheduled requests while the baseline completes all, a lower p99 among successes alone cannot establish a win. Account for the missing requests and apply the failure budget.
- Retain raw samples or compatible histograms. Do not average worker percentiles. Report sample counts, timeouts and run-level variation. With 1,000 observations, roughly one observation occupies the upper 0.1%. Collect more evidence before relying on p99.9.
- For paired runs, alternate order or randomize within blocks. Report the distribution of paired differences and absolute units. Resample independent runs or blocks when estimating uncertainty. Adjacent requests often share the same stall.

## Rust-specific experiments

- **Allocation:** Compare allocation count and bytes per completed item. Separate construction from steady-state reuse. When removing a clone, check whether retaining a borrow extends a lock or keeps a large buffer alive.
- **Microbenchmarks:** Use the existing Criterion, Divan or project harness. Pass realistic inputs and consume outputs. Use std::hint::black_box where supported to discourage elimination. Inspect optimized assembly if a result is implausible. State whether setup, destruction, reset and buffer growth are included.
- **SIMD:** Check generated code for auto-vectorization first. Compare scalar and vector implementations on empty, short, unaligned and non-multiple lengths. Guard optional CPU features and retain a valid portable path. Check overflow, NaNs, signed zero and rounding when applicable.
- **Build flags:** Test LTO, codegen units, target features and PGO separately. Keep training and evaluation data distinct. Report build time, binary size, target compatibility and runtime. Never assume the build host matches deployment CPUs.
- **Async:** Track tasks waiting for permits, queue occupancy, time between polls and blocking sections. Bound CPU concurrency separately from I/O concurrency. Validate cancellation, slow consumers and graceful shutdown under pressure.

## Result record

Record the workload ID, revisions, build commands, environment, metric definitions and decision thresholds. Include a row per scenario.

| Scenario | Baseline | Candidate | Paired change | Runs and spread | Output parity | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| Representative load | | | | | | |
| Burst and recovery | | | | | | |

References: [Rust Performance Book](https://nnethercote.github.io/perf-book/benchmarking.html), [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html), [black_box limitations](https://doc.rust-lang.org/std/hint/fn.black_box.html), [Criterion](https://bheisler.github.io/criterion.rs/book/).
