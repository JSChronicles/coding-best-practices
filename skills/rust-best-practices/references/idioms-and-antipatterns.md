# Rust Idioms and Anti-Patterns

Use patterns to solve an observed problem, not to decorate a design. Each
pattern has tradeoffs; the direct solution is often better until repetition,
invariants, ownership pressure, or a public contract justify abstraction.

The [Rust Design Patterns](https://rust-unofficial.github.io/patterns/) catalog
is community-maintained and explicitly unofficial. Treat it as a source of
review questions and vocabulary, then verify language and library behavior in
official Rust documentation.

## Anti-Pattern: Clone to Satisfy the Borrow Checker

A clone is suspicious when its only explanation is "the original code did not
compile." Cloning an owned value creates independent data; cloning `Rc` or `Arc`
creates another handle to shared data. Both change ownership semantics, and both
can hide the design problem that the compiler exposed.

Before cloning:

1. Reduce the lifetime of the borrow with a smaller scope or by moving later use.
2. Borrow a view such as `&str` or `&[T]` instead of an owned container.
3. Reorder work so a borrow ends before mutation or movement.
4. Move the value when the old owner no longer needs it.
5. Use `Option::take`, `mem::take`, or `mem::replace` for an intentional state
   transition that extracts ownership without cloning.
6. Split a large struct into cohesive fields or substructures when independent
   borrowing exposes a real design boundary.
7. Reconsider whether shared ownership is genuinely required.

Keep a clone when independent or shared ownership is the intended behavior and
the cost is acceptable. Make that reason evident at the call site or in the
owning abstraction. See the catalog's
[borrow-clone anti-pattern](https://rust-unofficial.github.io/patterns/anti_patterns/borrow_clone.html)
and [`mem::take`/`replace` idiom](https://rust-unofficial.github.io/patterns/idioms/mem-replace.html).

## Anti-Pattern: Blanket `deny(warnings)`

Avoid embedding `#![deny(warnings)]` as a general library policy. New compiler
or dependency warnings can break consumers or an MSRV job even when behavior is
otherwise compatible. Prefer explicit workspace lint levels for selected lints
and narrow, reasoned `#[expect]` annotations for exceptions.

A controlled CI job may promote warnings to errors when its toolchain is pinned
or when the project intentionally accepts floating-lint breakage. Keep that gate
separate from the library's downstream compilation policy. Do not copy old lists
of supposedly stable lints; review current compiler and Clippy lint groups for
the supported toolchain. See the catalog's
[`deny(warnings)` anti-pattern](https://rust-unofficial.github.io/patterns/anti_patterns/deny-warnings.html).

## Anti-Pattern: `Deref` Polymorphism

Do not use `Deref` to emulate class inheritance or to expose an embedded field's
methods implicitly. Method resolution becomes surprising, trait implementations
do not delegate, and generic behavior differs from real subtyping.

Implement `Deref` when the type is meaningfully pointer-like or when an owning
container exposes its canonical borrowed view, such as `String` to `str` or a
collection to a slice. Otherwise choose one of:

- explicit forwarding methods when the wrapper intentionally presents a facade;
- a shared trait for common behavior;
- `AsRef` for a cheap reference conversion;
- `Borrow` when borrowed equality, ordering, and hashing must match the owned
  form;
- a named accessor when callers need the embedded component directly.

See [Deref polymorphism](https://rust-unofficial.github.io/patterns/anti_patterns/deref.html)
and the contrasting
[owning/borrowed collection idiom](https://rust-unofficial.github.io/patterns/idioms/deref.html).

## Borrowed Parameters

Accept the borrowed abstraction actually required by the operation: prefer
`&str` to `&String`, `&[T]` to `&Vec<T>`, `&Path` to `&PathBuf`, and `&T` to
`&Box<T>` when ownership or the concrete container is irrelevant. Use a generic
bound such as `AsRef<Path>` only when accepting multiple input forms materially
improves the caller experience without harming inference or diagnostics.

Do not generalize every parameter automatically. A concrete borrowed type often
produces simpler signatures, faster compilation, and clearer errors. See
[borrowed arguments](https://rust-unofficial.github.io/patterns/idioms/coercion-arguments.html).

## Deliberate Closure Capture

Closures capture fields or variables by borrow, mutable borrow, copy, or move
according to use. Make ownership deliberate when a closure escapes, is spawned,
or crosses an async or thread boundary.

Use a small capture block to rebind only the values the closure should own:

```rust
let send_request = {
    let client = client.clone();
    let request_id = request_id.clone();
    move || client.send(&request_id)
};
```

Reusing the meaningful variable name inside the narrow block keeps the closure
body clear and avoids outer-scope names such as `client_cloned`. The clone must
still represent intentional ownership; this idiom is not permission to clone
every captured value. Prefer moving an already-owned value or borrowing when the
closure lifetime permits it. See
[pass variables to closure](https://rust-unofficial.github.io/patterns/idioms/pass-var-to-closure.html).

## Constructors, Defaults, Builders, and Newtypes

- Use `Type::new` for the primary explicit constructor when construction is
  meaningful and simple.
- Implement `Default` only when one unsurprising, valid default exists. It is a
  semantic promise, not merely a way to shorten tests.
- Use a builder for many optional values, validation, or forward-compatible
  construction; validate complete invariants at `build`.
- Use a newtype when a distinct domain meaning, invariant, trait implementation,
  unit, security behavior, or coherence boundary matters. Do not wrap values
  solely to rename them without adding a contract.

Relevant catalog entries include
[constructors](https://rust-unofficial.github.io/patterns/idioms/ctor.html),
[`Default`](https://rust-unofficial.github.io/patterns/idioms/default.html),
[builders](https://rust-unofficial.github.io/patterns/patterns/creational/builder.html),
and [newtypes](https://rust-unofficial.github.io/patterns/patterns/behavioural/newtype.html).

## RAII and Guards

Tie resource release and invariant restoration to an owning value's `Drop` when
cleanup is infallible or best-effort. Use a guard when access must be scoped and
the type system should prevent use outside that scope. Locks are the standard
example, but guards can also restore temporary state or release permits.

Do not rely on `Drop` for a failure that callers must handle, and do not keep a
guard alive longer than the protected operation. Offer an explicit fallible
`finish`, `flush`, or `close` operation when cleanup errors affect correctness,
with `Drop` as a fallback. See
[RAII guards](https://rust-unofficial.github.io/patterns/patterns/behavioural/RAII.html)
and [destructor finalization](https://rust-unofficial.github.io/patterns/idioms/dtor-finally.html).

## Struct Decomposition and Small Crates

Split a large struct into cohesive substructures when it clarifies invariants or
allows independent borrowing. Do not fragment a cohesive value merely to appease
one local borrow error; first check whether a shorter borrow or different method
boundary is sufficient.

Likewise, extract a crate for a real reuse, dependency, target, compilation,
publication, or ownership boundary. Small crates can improve modularity and
parallel compilation, but each adds version, dependency, release, and supply-
chain overhead. The decision criteria in `project-structure.md` take precedence
over a blanket "prefer small crates" rule.

See [struct decomposition](https://rust-unofficial.github.io/patterns/patterns/structural/compose-structs.html)
and [small crates](https://rust-unofficial.github.io/patterns/patterns/structural/small-crates.html).

## Complex Bounds and Contained Unsafety

A named helper trait with a blanket implementation can replace a repeated,
unreadable set of bounds when the trait expresses a stable capability in the
domain. Do not introduce a trait merely to hide complexity; consumers must now
understand another abstraction, and surprising conditional methods remain a
problem even if the bound has a shorter name.

Contain unsafe operations in the smallest module that can state and uphold their
invariants, then expose a minimal safe interface. Keep site-specific `SAFETY`
reasoning and validation requirements from `unsafe-and-ffi.md`; module placement
alone does not make unsafe code sound.

See [custom traits for complex bounds](https://rust-unofficial.github.io/patterns/patterns/structural/trait-for-bounds.html)
and [contained unsafety](https://rust-unofficial.github.io/patterns/patterns/structural/unsafe-mods.html).

## Review Questions

- Was a pattern chosen for an observed problem, or copied speculatively?
- Is a clone preserving intended semantics or merely making an error disappear?
- Is implicit behavior from `Deref`, coercion, macros, or blanket impls
  unsurprising to a downstream reader?
- Could a shorter borrow, move, newtype, explicit method, or ordinary function
  express the behavior more directly?
- Does a guard enforce a real scoped invariant, and is its lifetime minimal?
- Does each abstraction reduce total complexity after accounting for call sites,
  diagnostics, compilation, documentation, and future compatibility?
