# Ownership, APIs, Errors, and Documentation

## Ownership and Data Modeling

Choose ownership from the semantic contract. Accept `&str`, slices, references,
or iterators when the function only observes input; accept owned values when it
stores, transforms, transfers, or independently returns them. Do not add `clone`
reflexively. A clone is appropriate when duplicated ownership is intentional and
its cost is acceptable.

Use structs and enums to encode meaningful states, newtypes to protect domain or
unit distinctions, and constructors to establish invariants. Keep fields private
when direct construction could violate those invariants. Avoid interior
mutability and reference counting unless shared ownership or mutation is truly
part of the model; document reentrancy, borrowing, and thread-safety behavior
when it is not obvious.

When a borrow conflict involves independent parts of a large struct, first
shorten the borrow or split the operation. If the fields represent genuinely
separate invariants or capabilities, compose the large value from smaller
substructures so Rust can borrow them independently. Do not clone fields or
fragment cohesive state solely to suppress one compiler diagnostic.

For numeric conversion, prefer infallible `From` conversions or checked
`TryFrom` conversions when range or sign can fail. Use `as` only when its exact
truncation, wrapping, saturation, precision, pointer, or ABI semantics are
deliberate and locally evident; validate boundary values rather than assuming a
cast is lossless.

## Explicit Data Flow and Naming

Forward caller-owned values and dependencies explicitly. Functions should take
the values they need, constructors should receive long-lived dependencies, and
request-scoped context should flow through the call chain rather than being
reloaded from globals or the process environment. Parse ambient configuration
once at the composition root and pass typed values inward.

Do not introduce a pass-through local, field, wrapper, or function that merely
renames or forwards a value without clarifying ownership, validation, units, or
an architectural boundary. When forwarding is necessary, preserve the same
meaningful name across layers so readers can trace the value. Prefer immutable
bindings and keep their scope close to use; shadow only when the new binding is
an obvious validated or transformed form of the same concept.

Names should be concise and domain-specific. Avoid single-character bindings
outside established mathematics, and replace placeholders such as `data`,
`value`, `item`, `obj`, `tmp`, or `manager` with the role the value actually
plays. Conventional type parameters such as `T` and mathematical notation are
exceptions; convenience alone is not.

For escaping or `move` closures, use a narrow capture block when it clarifies
which values are moved, borrowed, or intentionally cloned. Rebind them under the
same meaningful names inside that scope rather than leaking suffixes such as
`_cloned` or `_for_task` into the surrounding function.

## Traits, Generics, and Public APIs

- Add a trait for a real behavioral abstraction or substitution boundary, not
  solely to mock one implementation or avoid writing a small function.
- Prefer static dispatch when it is simple; use trait objects when runtime
  heterogeneity, compile times, or binary boundaries justify dynamic dispatch.
- Keep bounds at the narrowest useful API and avoid exposing implementation
  types from dependencies unintentionally.
- Implement standard traits consistently with their documented laws. Derive
  traits deliberately because equality, ordering, hashing, cloning, and default
  values become observable behavior.
- Keep `Eq` and `Hash` consistent, and keep `PartialOrd`/`Ord` consistent with
  equality. Implement `Ord` only for a genuine total order; a partial order may
  intentionally provide `PartialOrd` without `Ord`.
- For callback parameters, accept the least restrictive callable contract the
  implementation needs: `FnOnce` for one call, `FnMut` for repeated calls that
  may mutate captured state, and `Fn` when repeated calls must not mutate it.
  Prefer these traits to a bare `fn` pointer when captured closures should work.
- Use an associated type when each implementation should choose one canonical
  related type. Use a generic trait parameter when the same type may need
  multiple implementations for different counterpart types. Make that choice
  from the domain relationship and downstream inference, not syntax preference.
- Use `#[must_use]` where silently discarding a value is likely a bug, not as
  decoration on every return value.

Generics should state the minimum capability an operation needs, not turn the
type system into a hidden feature-selection mechanism. Prefer bounds on the
specific function or method that requires them instead of the entire public
type or a broad `impl` block when Rust permits it. Do not repeat derivable bounds
such as `Clone`, `Debug`, or `PartialEq` on a generic data structure merely
because a derived implementation needs them; the derive can generate its own
conditional implementation.

Use multiple bounded inherent `impl` blocks only when the resulting capability
groups are coherent and discoverable. Avoid APIs where a concrete value appears
to have a method but using it produces a long, surprising "trait bounds were not
satisfied" diagnostic. When a capability is genuinely conditional, consider a
named extension trait, a capability-specific wrapper, a constructor that proves
the requirement, or a simpler method-level bound. Each option has a cost:
extension traits require imports, wrappers add types, and broad generics increase
signature and diagnostic complexity.

For generic public APIs, test calls from an external-crate perspective. Add
compile-pass and focused compile-fail cases when method discovery, inference, or
diagnostics are an important part of usability. Do not optimize only for how
elegant the implementation looks.

Review public changes through a downstream consumer's eyes. Removing or renaming
items, adding required trait methods, changing generic bounds, adding enum
variants, changing auto traits, altering feature defaults, and changing macro or
serialized behavior may be breaking. Use `#[non_exhaustive]`, sealed traits, or
private fields when future evolution is part of the design, understanding the
ergonomic cost. Use a semver checker when the crate's public compatibility
promise and change size justify it.

Keep one intentional public path for each owned item unless compatibility or a
facade design requires aliases. Avoid glob re-exports and convenience preludes
that make ownership, documentation, and name collisions harder to understand.
When wrapping native handles, provide deliberate borrow/ownership conversions
and, where advanced interop requires it, a narrowly documented unsafe escape
hatch instead of making users depend on private representation.

Use a builder when optional parameters, validation, or API evolution make a
constructor unwieldy. Pass truly required values at builder creation where
practical and validate cross-field invariants in the final `build` operation.
Do not add a builder to a simple type that a constructor or struct literal
expresses more clearly.

## Encapsulating Ownership and Synchronization

A domain type may privately contain `Arc`, `Rc`, `Cell`, `RefCell`, `Mutex`,
`RwLock`, atomics, or channels when callers should interact with behavior rather
than memory-management machinery. This can protect invariants, keep lock scope
local, preserve freedom to change the representation, and give reviewers one
place to audit ownership and synchronization.

- Expose domain operations rather than the inner pointer, lock, or cell.
- Keep guards short-lived and private unless guard-based borrowing is an
  intentional public contract. Returning a guard couples callers to lock type,
  lifetime, poisoning, and contention behavior.
- Derive or implement `Clone` on a handle only when cloning intentionally means
  acquiring another reference to the same logical resource. Document whether
  clones share state and what happens during shutdown.
- Do not hide blocking or reentrancy. A method backed by a mutex can deadlock or
  block even if the lock type is private; async-facing APIs must use an
  appropriate design and avoid holding guards across `.await`.
- Preserve auto-trait behavior deliberately. `Rc` and `RefCell` are not
  thread-safe substitutes for `Arc` and synchronized mutation, and a wrapper
  must not use unsafe `Send` or `Sync` to erase that distinction.

Encapsulation supports later optimization, but it does not justify indiscriminate
cloning. Choose shared ownership deliberately, measure clone/allocation cost when
relevant, and refactor behind the wrapper without changing its observable
ownership contract.

## Errors and Panics

Libraries should generally expose domain-relevant errors that support matching
without requiring display-text parsing. Keep implementation details private
unless callers need them as part of the contract. Preserve error sources and add
context at meaningful boundaries. Applications may use report-style errors when
they still retain causes and produce useful operator messages.

Do not use panics for invalid user input, ordinary I/O failure, or recoverable
dependency failure. `unwrap` or `expect` is reasonable in tests and in production
only where the invariant is evident and a panic represents a programmer defect.
Avoid panicking in `Drop`; cleanup during unwinding can otherwise abort the
process. If cleanup failure matters, provide an explicit fallible close/finish
operation in addition to best-effort `Drop`.

Use `?` and `Option`/`Result` combinators when they make the success and failure
flow clearer. Prefer an explicit `match` when branches have distinct policy,
side effects, logging, ownership transitions, or recovery behavior; chained
combinators are not inherently more idiomatic than readable control flow.

## Documentation and Examples

Document public contracts, not a restatement of syntax. Include invariants,
units, ownership effects, feature or target restrictions, and examples where
they resolve real ambiguity. Use conventional sections when applicable:

- `# Errors` for failure conditions;
- `# Panics` for reachable panic conditions;
- `# Safety` for every public unsafe function or trait;
- examples that compile as doctests when practical.

Keep crate-level docs useful for orientation and link items with rustdoc
intra-doc links. Give public modules useful `//!` documentation describing their
role and interactions. Document `# Abort` when an API can terminate the process,
not only `# Panics`. Test documentation with the same features needed to render
it.

## Macros and Serialization

Prefer functions and ordinary types unless a macro materially improves the
interface. Declarative and procedural macros should use hygienic paths, preserve
useful spans, emit actionable compile errors, and avoid surprising evaluation or
name capture. Test public macros from an external-crate perspective; use
compile-pass and compile-fail coverage when diagnostics or expansion contracts
matter.

Evaluate an expression argument once unless the macro's documented contract
clearly requires otherwise. Bind reused expressions to a hygienic local inside
the expansion so a call with mutation, allocation, or I/O does not execute more
times than its source appearance suggests. Keep hidden `return`, `break`, `?`,
and mutation out of expression-like macros unless that control flow is the
purpose of the macro and is obvious at the call site.

Prefer declarative macros when they solve the problem clearly. A macro should
not silently change the apparent kind or signature of an item, synthesize
surprising public items, or make source-level control flow misleading. For a
substantial procedural macro, separate parsing and expansion logic into ordinary
testable Rust when that improves direct unit testing and compile-time behavior.

Treat persisted, networked, and serialized representations as compatibility and
security boundaries. Validate untrusted input, bound resource use, avoid leaking
private implementation fields into a stable format, and plan migrations before
changing names, variants, defaults, or numeric representations.

## Authoritative Sources

Use the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/),
[standard library documentation](https://doc.rust-lang.org/std/), and
[rustdoc book](https://doc.rust-lang.org/rustdoc/) for current conventions and
tool behavior. In particular, review the API guideline on
[future-proof generic bounds](https://rust-lang.github.io/api-guidelines/future-proofing.html).
Use the
[Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/guidelines/index.html)
as a complementary source for library UX, documentation, and macro design,
while evaluating its more prescriptive rules against the project's needs.
