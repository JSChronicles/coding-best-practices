# Rust Review Checklist

## Correctness and Ownership

- Do ownership, borrowing, lifetimes, and clones match the semantic contract?
- Was any clone added primarily to silence the borrow checker, and could a
  shorter borrow, move, `take`/`replace`, or clearer ownership model remove it?
- Are values and dependencies forwarded explicitly rather than rediscovered from
  globals or ambient environment state in lower layers?
- Do identifiers use the conventional casing for their Rust item kind, including
  acronym casing, and are variable names concise and domain-specific with no
  unexplained single-character or placeholder bindings?
- Are package, crate, target, module, file, feature, and test names consistent,
  searchable, and meaningful without redundant `rust`/`rs`, `utils`, `common`,
  or `manager` labels?
- Are invariants encoded or validated at construction and preserved by every
  mutation and early-return path?
- Are exhaustive `match` expressions retained where new states should force a
  compiler error, with `if let` or `let...else` used only when ignored cases are
  intentional?
- Can integer conversion, overflow, indexing, recursion, allocation, or input
  size cause incorrect behavior or denial of service?
- Do string operations distinguish UTF-8 bytes, Unicode scalar values, and
  user-perceived graphemes, without invalid indexing or slicing assumptions?
- Do collection and iterator choices preserve the required ordering, ownership,
  allocation, lookup, and determinism semantics?
- Are resources released on success, error, cancellation, panic, and shutdown?
- Are panic, `unwrap`, and `expect` sites limited to evident programmer
  invariants or documented process policy?

## Public API and Compatibility

- Are public items necessary, documented, and usable without exposing private
  dependency or implementation details?
- Do conversion, accessor, and iterator names communicate borrowing, ownership,
  and cost (`as_`, `to_`, `into_`, `iter`, `iter_mut`, `into_iter`) in the
  conventional way?
- Are applicable standard traits and conversions implemented with their normal
  semantics, especially `From`/`TryFrom`, `AsRef`/`AsMut`, `IntoIterator`,
  `FromIterator`, `Extend`, and the common comparison, hashing, formatting, and
  construction traits?
- Do enums, newtypes, option structs, or builders replace ambiguous booleans,
  sentinel values, or several same-shaped optional arguments where call sites
  would otherwise be unclear?
- Are generic bounds attached only where needed, or do broad/bounded `impl`
  blocks make methods disappear behind confusing diagnostics?
- Do callback bounds use the required `FnOnce`, `FnMut`, or `Fn` capability
  without rejecting useful closures or promising unsupported repeated calls?
- Is `Deref` limited to pointer-like behavior or a genuine owning-to-borrowed
  view rather than implicit inheritance or delegation?
- Does each item have one intentional public path, with re-exports, preludes,
  builders, and native escape hatches justified by consumer needs?
- Are trait bounds, implementations, auto traits, enum evolution, features,
  macros, serialization, MSRV, and target behavior reviewed as contracts?
- Are public fields intentionally fixed as part of the contract, are downstream
  trait implementations intentionally supported or sealed, and are public
  dependency types stable enough for the crate's compatibility promise?
- Can callers avoid unnecessary copies and allocations, inspect useful
  intermediate results, and choose explicit shutdown when `Drop` cannot report
  failure or might block?
- Are errors inspectable where callers need policy decisions, with sources and
  context preserved?
- Do public `Debug`, `Display`, errors, and telemetry redact secrets? Do module
  docs, examples, doctests, and abort documentation represent downstream use?

## Unsafe and FFI

- Is every unsafe boundary necessary, small, and paired with a precise safety
  contract and site-specific `SAFETY` reasoning?
- Does the abstraction remain sound when safe traits, callbacks, destructors, or
  iterators behave adversarially or panic during partial mutation?
- Are provenance, alignment, initialization, validity, aliasing, layout,
  lifetimes, panic paths, and destruction accounted for?
- Are exported symbols and linker attributes using the syntax required by the
  supported edition, with globally unique names and documented safety?
- Are unsafe `Send`/`Sync` implementations, pinning, callbacks, and foreign
  ownership proven rather than asserted?
- Are raw bindings and foreign calls contained behind a safe leaf adapter, with
  callbacks and retained handles translated at that same boundary?
- Are pure-Rust unsafe invariants tested independently from native ABI and FFI
  integration that Miri cannot execute?
- Were applicable unsafe paths exercised with Miri, fuzzing, sanitizers, or
  platform tests, with remaining proof gaps stated?

## Concurrency and Async

- When pointers, cells, locks, or guards are private implementation details, are
  they encapsulated behind domain operations without hiding blocking,
  reentrancy, shared ownership, or auto-trait behavior?
- Does every thread or task have an owner, bound, result path, cancellation
  behavior, and shutdown/join path?
- Are queues, retries, fan-out, and blocking work bounded with explicit overload
  behavior?
- Can a lock cross `.await`, a task detach silently, or `select` cancellation
  lose state or messages?
- Does the design deliberately choose threads, async tasks, or both according to
  CPU-bound parallelism and I/O-bound concurrency, and are lazy futures actually
  polled concurrently where intended?
- Are atomics and lock ordering justified and tested without timing sleeps?

## Cargo, Dependencies, and Tooling

- Is the project using the smallest appropriate structure: modules within one
  crate first, a library-plus-binary package for a testable application core,
  and a workspace only for real package boundaries?
- Are crate roots thin maps of the public/module tree, modules cohesive, and
  dependency direction clear without `utils`, `common`, or pass-through layers?
- Do edition, MSRV, resolver, feature, target, `no_std`, and lockfile decisions
  preserve the project contract?
- Are manifest and lockfile changes intentional, minimal, and reviewed together?
- If dependency types are intentionally public, can callers name the compatible
  types through a deliberate adapter or re-export without importing an
  incompatible version?
- Are new dependencies, features, build scripts, and proc macros justified and
  acceptable for maintenance, license, security, compile time, targets, and
  MSRV?
- Do rustfmt, Clippy, tests, doctests, docs, and supported feature/target checks
  pass for the affected scope?
- Are lint overrides narrow, reasoned, and expressed with `#[expect]` where that
  helps detect stale suppressions?
- Does warning-as-error policy live at the appropriate controlled boundary
  instead of imposing blanket `#![deny(warnings)]` on downstream consumers?
- Were specialized checks such as property tests, fuzzing, Miri, model checking,
  semver checks, package verification, advisories, or benchmarks used when the
  risk warrants them?
- Do tests assert independent behavior or properties rather than restating the
  implementation or constants under test?

## Review Output

Report findings by severity with the file and behavior at risk, then state the
validation performed and remaining gaps. Do not report formatter-only churn as a
substantive issue.
