# Testing, Tooling, Performance, and Security

## Test Strategy

Put unit tests near private implementation when they need that access and
integration tests under `tests/` for public consumer behavior. Use doctests for
public examples and compile-fail behavior where documentation is the contract.
Keep tests deterministic and isolate filesystem, environment, ports, clocks,
global state, and process-wide configuration.

Cover success, expected failures, boundaries, empty and large inputs, resource
cleanup, and compatibility behavior. Add specialized techniques when they match
the risk:

- property tests for algebraic invariants and broad input spaces;
- fuzzing for parsers, decoders, protocol boundaries, unsafe wrappers, and past
  crash cases;
- Miri for supported unsafe-memory executions;
- model checking or controlled schedulers for synchronization state machines;
- compile-pass/fail tests for macros, trait bounds, and type-level APIs;
- benchmarks only for behavior with a performance requirement or regression
  risk, with realistic inputs and noise-aware comparison.

Tests should establish independent behavior or properties. Avoid assertions
that simply repeat a constant, branch, formula, or generated value from the
implementation under test. For reusable library test helpers, keep production
safety bypasses, secret inspection, fakes, and mock-only APIs behind a clearly
named non-default feature or a separate test-support crate.

## Feature, Target, and Compatibility Coverage

Test the combinations the project promises rather than one convenient local
build. Typical coverage may include default features, no default features,
important optional features, all features when valid, all targets, doctests,
supported operating systems or architectures, `no_std`, and the declared MSRV.
Use `cargo check` for target combinations that cannot execute in CI and keep at
least one representative execution path where possible.

## Formatting, Lints, Docs, and Builds

Use rustfmt rather than hand-formatting. Run Clippy across the affected workspace,
targets, and supported feature sets. Treat lints as design feedback, but do not
apply suggestions mechanically or add broad `allow` attributes without a local
reason. Promoting every warning to an error can make a floating toolchain or
MSRV job fail on newly introduced lints; follow the project's pinned-toolchain
and lint policy deliberately.

Avoid a blanket `#![deny(warnings)]` in reusable library source. It can turn new
compiler warnings into downstream build failures unrelated to the library's
behavior. A project may enforce `-D warnings` in controlled CI when its toolchain
and update policy make that intentional, or deny selected stable lints through
workspace configuration.

For a local suppression of an enabled lint, prefer `#[expect(..., reason =
"...")]` when the supported toolchain and context allow it: the compiler can
then report a stale expectation. Use `#[allow]` where an expectation is not
appropriate, such as generated code or macro expansion, and still keep the
scope narrow and rationale clear.

Build documentation with the features needed by its public APIs and fail on
broken links or warnings when project policy supports that. For releaseable
artifacts, test optimized builds and packaged contents rather than assuming a
debug workspace test represents the shipped product.

## Dependencies and Supply Chain

Review `Cargo.toml` and `Cargo.lock` together. Use `cargo tree` to understand
duplicate versions and feature activation. Run the project's advisory, license,
source, and banned-dependency policy tools; common choices include RustSec-based
advisory checks and `cargo-deny`. More stringent projects may require dependency
auditing or vetting rather than relying only on known-vulnerability databases.
Use feature-matrix and unused-dependency tools when feature complexity or
manifest drift makes them valuable; do not require extra tooling for its own
sake.

Do not install an unpinned tool during a release or privileged CI job and assume
it is trusted. Pin or lock tools according to project policy, separate untrusted
pull-request execution from publishing credentials, and treat proc macros and
build scripts as code execution.

## Security Review

Validate all external input before unsafe, allocation-heavy, recursive, or
resource-consuming operations. Bound lengths, nesting, decompression, retries,
queues, and concurrency. Avoid leaking secrets through errors, debug output,
logs, panic messages, artifacts, or serialized state. Use constant-time and
well-reviewed cryptographic primitives from maintained libraries rather than
inventing algorithms or protocols.

An advisory scan is not a complete security review. Also inspect unsafe blocks,
FFI, authentication and authorization decisions, path handling, command
execution, temporary files, deserialization, integer conversions, denial of
service, and update behavior as applicable.

## Performance Work

Measure before optimizing. Profile a representative workload and identify
whether time, allocation, contention, I/O, or code size is the limiting factor.
Prefer algorithmic and ownership improvements over unsafe code or obscure
micro-optimizations. Preserve benchmark baselines and check correctness under
optimized builds, since debug and release overflow, assertions, and timing can
differ. Document any deliberate memory, latency, throughput, or compile-time
tradeoff.

For measured hot paths, consider batching, allocation reuse, known initial
capacities, reduced indirection, and explicit yield points for long-running
cooperative tasks. These are conditional optimizations, not blanket rules:
retaining excess capacity can waste memory, alternative hashers can weaken
denial-of-service resistance, and extra yield points or batching can hurt
latency. Benchmark the actual workload and retain the relevant safety property.

## Useful Commands

Select commands supported by the repository and installed toolchain; do not add
third-party tools merely to make a checklist complete.

```console
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features
cargo test --workspace --all-targets --all-features
cargo test --doc --workspace
cargo doc --workspace --all-features --no-deps
cargo tree --duplicates
```

Adapt feature flags when all features are invalid together. Use locked or frozen
dependency resolution in CI according to repository policy, and report checks
that could not run.
