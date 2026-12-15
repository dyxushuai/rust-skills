---
name: rust-best-practices
description: Write and review idiomatic Rust with practical guidance on borrowing, traits, errors, module boundaries, tests, documentation and Cargo features. Use for Rust implementation and maintainability questions. For complex safety analysis or measured optimization, prefer a specialist skill when available.
license: MIT
---

# Rust best practices

Start with the changed behavior and one real caller. Follow repository instructions, the supported Rust version, locked APIs and local conventions. Use the linked guidance selectively. Treat stylistic recommendations as defaults and explain exceptions that matter to a caller.

## Choose the smallest useful check

| Task | Question to answer | Read on demand |
| --- | --- | --- |
| Ownership | Can the caller lend the data, transfer it or reuse its storage? What outlives the call? | [Handbook](references/handbook.md), sections 3 and 6 |
| Public API | Can a downstream crate call this without needless allocation or exposure of implementation types? | [API guidelines](references/rust-api-guidelines.md) |
| Errors | Can the caller distinguish recovery, retry and invalid input? Which source error survives? | [Effective Rust](references/effective-rust.md) |
| Modeling | Which invalid states can a constructor or enum exclude? | [Patterns](references/rust-design-patterns.md) and [type states](references/apollo-type-state.md) |
| Modules and dependencies | Does the dependency belong in the public contract? Does the crate still work with its minimum feature set? | [Microsoft guidelines](references/microsoft-rust-guidelines.md) |
| Naming and docs | Will a user understand the cost, failure conditions and ownership from the signature and docs? | [Style guide](references/google-rust-style-guide.md) |
| Tests | Which observable behavior would regress if the change were reverted? | [Testing](references/apollo-testing.md) |
| Performance | What evidence identifies the bottleneck? | [Profiling](references/apollo-performance.md) |

For concurrency, unsafe code and FFI, inspect sections 7 and 8 of the handbook. Use rust-expert when a proof needs an interleaving, a lifetime argument or a failure schedule. Use rust-performance-expert for benchmarks and optimization claims. Each skill works independently.

## Apply the advice

- Prefer a narrow patch. Identify the actual cost or defect before changing a working abstraction. Check whether a public signature change breaks consumers.
- Example: a parser that reads a buffer only during the call can accept a slice. If its result enters a queue after the caller reuses the buffer, identify who owns the bytes first. A copy can be the simplest correct solution.
- Check that errors retain actionable context without leaking secrets. Avoid deriving Debug on sensitive types unless its output is safe.
- Use project-approved build tools and supported feature combinations. Check formatting without rewriting unrelated files. Run focused tests and relevant lint, documentation and compatibility checks within the authorized scope. Respect read-only reviews.
- Report the behavior preserved, evidence for each finding and checks skipped. Do not convert handbook preferences into defects without a concrete reason.

## Sources

The [handbook](references/handbook.md) and five digests adapt the locally curated [BeautifulRust snapshot](https://github.com/morganlinton/BeautifulRust/tree/4f1c0d1) under its [MIT notice](LICENSE). The three Apollo chapters retain their [MIT notice](LICENSE-apollo). Review upstream changes manually before updating these references.
