---
name: rust-best-practices
description: Creates, reviews, refactors, documents, and tests idiomatic Rust crates, applications, workspaces, and Rust CI workflows. Use for .rs files, Cargo.toml, Cargo.lock, ownership and lifetimes, public APIs, errors, unsafe code or FFI, concurrency or async, modular crates, Cargo features, HTTP SDKs, schema generation, dependencies, tests, benchmarks, or Rust toolchain policy.
metadata:
  author: JSChronicles
  version: "0.10.0"
---

# Rust Best Practices

Produce sound, idiomatic, maintainable Rust whose ownership, invariants, public
contracts, failure behavior, and supported toolchains are clear. Follow stronger
repository-local conventions and preserve the project's runtime, MSRV, edition,
targets, and feature policy unless the request explicitly changes them.

## Start Here

1. Read repository instructions and inspect the workspace and package manifests,
   `rust-toolchain*`, Cargo configuration, source and test layout, feature flags,
   lockfile policy, generated-code boundaries, and established commands.
2. Identify the artifact contract: application or library, public or internal,
   sync or async, safe Rust or an unsafe/FFI boundary, supported targets, `std`
   or `no_std`, and any stated MSRV or stability promise.
3. For a new project or explicit upgrade,
   verify current stable Rust, editions, and tools from official sources rather
   than guessing.
4. Make the smallest coherent change, then format, analyze, test, document, and
   exercise the feature and target combinations affected by it.

Use books and community guides for durable design rationale, but verify syntax,
language semantics, lints, Cargo behavior, and tool commands against current
official documentation and the project's supported toolchain. Do not copy an
older guide's "upcoming" features, version thresholds, FFI attributes, or
blanket tool policy without checking what changed.

## Core Rules

- In a `0.x` project or package, preserve backward compatibility only when
  explicitly required. When replacing an interface, update affected callers,
  tests and examples. Avoid retaining old names, wrappers or fallback paths
  solely for compatibility. From `1.0`, preserve public contracts by default
  and plan intentional breaks for a major release.
- Avoid manual edits to generated files. Change the source or generator,
  regenerate with the project's tooling, and review the diff.
- Express ownership in the API instead of cloning, leaking, or adding shared
  state merely to satisfy the borrow checker. Borrow when the callee does not
  need ownership; return owned values when their lifetime must be independent.
- Treat a clone added only to silence a borrow-checker error as a design signal.
  First shorten the borrow, reorder work, move or take the value, or reshape
  ownership; retain the clone only when duplicated or shared ownership is the
  intended contract and its cost is acceptable.
- Forward values and dependencies explicitly through parameters, constructors,
  and owned context types. Do not make lower layers rediscover caller-owned data
  from globals, ambient environment state, or unrelated service locators.
- Use concise, descriptive names that communicate domain meaning. Do not use
  single-character variable names except for established mathematical notation;
  avoid vague names such as `data`, `item`, `value`, or `manager` when a precise
  name is available. Conventional generic type parameters such as `T` and short
  lifetimes such as `'a` are type-system notation, not ordinary variable names.
- Model invariants with types and constructors when doing so makes invalid states
  meaningfully harder to create. Do not hide simple behavior behind elaborate
  traits, macros, lifetime machinery, or typestate without a demonstrated need.
- Keep public APIs small and semver-aware. Public types, trait implementations,
  feature flags, error variants, serialized formats, macros, and MSRV can all be
  compatibility contracts.
- Make public library APIs compose with Rust conventions. Names should reveal
  ownership and cost, standard traits should carry standard semantics, argument
  types should communicate meaning, and callers should retain control over
  avoidable allocation, cloning, and blocking.
- Keep generic bounds minimal, local, and visible to consumers. Avoid public
  types or families of inherent `impl` blocks whose methods unexpectedly appear
  or disappear behind unrelated bounds; compile errors are part of API usability.
- Do not implement `Deref` to imitate inheritance or silently delegate an
  unrelated type's methods. Use it for pointer-like behavior or a genuine
  owning-to-borrowed view; otherwise prefer explicit methods, traits, `AsRef`,
  or `Borrow` as appropriate.
- Use `Result` for expected failure and `Option` for absence. Reserve `panic!`,
  `unwrap`, and `expect` in non-test code for proven invariants or unrecoverable
  programmer errors, and make the invariant locally evident.
- Give libraries errors callers can inspect and applications errors with useful
  operational context. Do not both log and return the same failure at every
  layer, discard sources, or make callers parse display text.
- Prefer safe Rust. Every `unsafe` operation needs a documented safety contract,
  a small reviewable boundary, and evidence that all required invariants hold.
  An `unsafe fn` does not make unsafe operations inside it self-justifying.
- Treat `Send` and `Sync`, aliasing, pinning, layout, unwinding, and FFI ownership
  as soundness contracts. Never add an unsafe implementation just to silence a
  compiler error.
- Make concurrent and async work owned, bounded, cancellable where appropriate,
  and observable on failure. Avoid blocking an async executor, holding a lock
  across `.await`, or detaching tasks without a result and shutdown path.
- Hide `Arc`, `Rc`, cells, locks, and guards behind a domain type when they are
  implementation details, but preserve their real ownership, blocking,
  reentrancy, and `Send`/`Sync` semantics. Do not clone shared handles merely to
  avoid designing ownership.
- Keep Cargo features additive when practical and test meaningful combinations.
  Do not use features to select mutually exclusive environments without explicit
  validation and diagnostics.
- Add dependencies only when their maintenance, licenses, supply-chain surface,
  transitive graph, target support, MSRV, and feature behavior are acceptable.
  Treat build scripts and procedural macros as executable dependencies.
- Document public items and non-obvious invariants. Public unsafe APIs require a
  `# Safety` section; fallible or panicking public APIs should document those
  behaviors when they are not obvious. Document process-abort behavior too.
- Make public types debuggable without exposing secrets. Custom `Debug`,
  `Display`, errors, telemetry, and panic messages must redact sensitive data,
  with regression tests when redaction is security-relevant.
- Test observable behavior, boundary conditions, failure paths, and relevant
  feature combinations. Use doctests, property tests, fuzzing, Miri, loom-like
  model checking, or benchmarks when their risk or purpose justifies them.
- Prefer structured telemetry at application or service boundaries. Keep field
  names stable and avoid eager string construction when the logging API can
  record typed fields lazily; libraries should not force a global subscriber.

- Choose structure proportionally: start with one package and modules, add a
  library target when executable logic needs a testable boundary, and introduce
  workspace crates only for real compilation, dependency, target, publication,
  or ownership boundaries.

## Reference Loading

- Read [project-structure.md](references/project-structure.md) when creating a
  Rust project, choosing modules versus crates, adding binaries, designing a
  workspace, or reorganizing an existing source tree.
- Read [naming-and-casing.md](references/naming-and-casing.md) when naming or
  reviewing packages, crates, targets, modules, files, types, traits, variants,
  functions, variables, constants, generics, lifetimes, features, or tests.
- Read [language-and-data-modeling.md](references/language-and-data-modeling.md)
  when working with bindings, numeric behavior, strings and UTF-8, collections,
  enums and patterns, iterators, closures, traits, lifetimes, smart pointers, or
  interior mutability.
- Read [cargo-projects-and-dependencies.md](references/cargo-projects-and-dependencies.md)
  for crates, workspaces, editions, MSRV, features, targets, manifests,
  lockfiles, dependencies, build scripts, and generated code.
- Read [sdk-design.md](references/sdk-design.md) for HTTP clients, SDK
  resources, retries, pagination, transfers, or schema-generated bindings.
- Read [ownership-api-errors-and-docs.md](references/ownership-api-errors-and-docs.md)
  for ownership, data modeling, traits, public APIs, semver, errors, panics,
  resource cleanup, documentation, and macros.
- Read [public-api-design.md](references/public-api-design.md) when creating or
  reviewing a reusable library API, conversion, collection, smart-pointer
  wrapper, builder, operator overload, public trait, or compatibility boundary.
- Read [idioms-and-antipatterns.md](references/idioms-and-antipatterns.md) when
  resolving borrow-checker pressure, reviewing clones or `Deref`, designing
  closure captures, choosing RAII or newtypes, simplifying complex bounds, or
  performing an idiom and anti-pattern review.
- Read [unsafe-and-ffi.md](references/unsafe-and-ffi.md) before adding or
  reviewing unsafe code, raw pointers, unsafe traits, pinning internals, layout
  assumptions, allocators, intrinsics, or foreign interfaces.
- Read [concurrency-and-async.md](references/concurrency-and-async.md) before
  changing threads, atomics, locks, channels, `Send`/`Sync`, async runtimes,
  tasks, cancellation, streams, or shutdown behavior.
- Read [testing-tooling-and-security.md](references/testing-tooling-and-security.md)
  for tests, doctests, feature matrices, formatting, Clippy, docs, fuzzing,
  Miri, benchmarks, dependency review, and security checks.
- Read [github-actions-ci.md](references/github-actions-ci.md) when creating or
  reviewing Rust GitHub Actions, and also apply
  `github-actions-best-practices`.
- Use [review-checklist.md](references/review-checklist.md) for code reviews and
  final quality passes.

## Validation

Run the repository's established commands. When no stronger project command
exists, use the applicable subset of:

```console
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features
cargo test --workspace --all-targets --all-features
cargo test --doc --workspace
cargo doc --workspace --all-features --no-deps
```

Do not blindly use `--all-features` when features are intentionally exclusive;
test the supported combinations instead. Test the declared MSRV when it is a
real compatibility promise. Add target builds, `no_std` checks, Miri, fuzzing,
security tools, or benchmarks only when applicable. Report commands that could
not run and any target, feature, integration, unsafe, or external behavior that
remains unverified.

## Review Output

Lead with concrete findings ordered by severity. Prioritize soundness, undefined
behavior, data races, incorrect ownership or lifetimes, broken cancellation or
resource cleanup, panic paths, public API and MSRV breaks, feature-dependent
failures, dependency risk, and missing behavioral tests. Avoid style-only
findings already handled by rustfmt or Clippy unless they expose a design issue.
