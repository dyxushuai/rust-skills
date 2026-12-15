---
name: rust-expert
description: Design Rust crates and public APIs, resolve ownership tradeoffs, or review difficult correctness boundaries in async, concurrent, unsafe and FFI code. Use for Rust architecture, deep reviews and refactors with behavioral risk. Skip routine builds, formatting and isolated performance measurements.
---

# Rust design and correctness review

Start with one caller and one observable outcome. Follow a value from construction through ownership transfers to its last use or drop. Identify where a caller can observe partial progress. For a small change, investigate only the affected boundary.

## Establish the contract

- Read project instructions, manifests, feature definitions, target configuration, CI and representative callers. Identify the supported compiler range, edition, panic strategy and relevant dependency versions. Check the locked implementation when behavior depends on a particular release.
- Write down what must survive errors, cancellation, retries and process restart. Separate documented guarantees from behavior inferred from tests. Ask only when an unresolved requirement changes what callers can observe.
- In a greenfield project, sketch a single vertical slice with an input, success result, failure result and resource owner. Start with modules. Split crates when dependency direction, target support, build isolation or a public compatibility boundary warrants it.

## Choose a representation

1. Name each invariant and the smallest component that can enforce it. Prefer private fields and checked constructors for value constraints, enums for exclusive states and consuming transitions for one-way changes. Keep runtime checks for external state that can change behind a handle.
2. Trace which values escape the call. Borrow for synchronous inspection, transfer ownership for independent lifetimes, and share only when multiple owners must outlive the call. A short copy may release a large buffer or a lock sooner. Explain what each clone retains.
3. At a public boundary, test a downstream call site. Check error matching, inference, trait object compatibility, auto traits, feature unification and the ability to evolve exposed types. Choose static or dynamic dispatch based on the caller's need for heterogeneity, compilation cost and measured hot paths.
4. For substantial changes, map each requirement to its enforcing type or operation and a test. If changing one requirement forces unrelated callers to change, identify the shared decision. Compare the smallest viable alternative with the proposed design.

## Challenge the failure path

Read [Failure analysis](references/failure-analysis.md) for concurrency, persistence, unsafe code or FFI. Pick a concrete interleaving or boundary input that could falsify the design. Trace it line by line before recommending a fix.

- Locate the commit point for each side effect. Define what a returned error means if the effect already happened. Describe recovery for an unknown outcome.
- Inspect every suspension point that holds a resource or an incomplete operation. Include lock ordering, queue capacity, shutdown and abandoned consumers.
- Treat every safe entry into unsafe code as a proof obligation. Identify the operation that would first violate a Rust or foreign contract.

## Verify and report

For implementation work, reproduce the failure first when feasible. Change the component that owns the invariant. Exercise the original counterexample and one nearby valid case. Use the project's build wrapper and supported feature combinations. Include downstream compilation or doctests for API changes. Respect read-only requests.

For reviews, lead with findings ordered by consequence. Give the location, reachable input or schedule, observed or inferred effect, minimal correction and regression check. Distinguish a reproduced bug from an untested concern. If no defect is established, state what remains uncovered.

For designs, show the data flow and ownership, one rejected alternative, migration order and compatibility checks. If a decision rests on speed, use rust-performance-expert if available or specify the experiment needed to decide.
