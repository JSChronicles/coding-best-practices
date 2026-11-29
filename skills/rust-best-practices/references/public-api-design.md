# Public Rust API Design

Use these conventions for reusable library surfaces and other APIs with
downstream consumers. They are design considerations, not mechanical mandates:
preserve established project contracts and deviate when the domain has a clear,
documented reason.

## Names Communicate Ownership and Cost

Apply the complete casing and semantic-name policy in
[naming-and-casing.md](naming-and-casing.md). For public APIs, also follow these
operation-specific conventions:

- Use `as_` for a cheap borrowed-to-borrowed view, `to_` for a conversion that
  may allocate, copy, or perform nontrivial work, and `into_` for a conversion
  that consumes its receiver.
- Name ordinary accessors after the field or concept, such as `name()` and
  `name_mut()`, rather than `get_name()`. Reserve `get` for operations where
  lookup or conditional access is the concept, such as map or slice access.
- For collection-like APIs, prefer `iter`, `iter_mut`, and `into_iter`, and use
  predictable names for the corresponding iterator types.
- Keep Cargo feature names descriptive and additive. Avoid names such as
  `use-foo`, `with-foo`, or `no-foo` that expose implementation or invert the
  meaning of an enabled feature.

Do not apply naming prefixes cosmetically. The signature and implementation
must honor the ownership and cost the name promises.

## Interoperate Through Standard Traits

Implement applicable common traits with their conventional semantics. Depending
on the type, these can include `Clone`, `Copy`, `Eq`, `Ord`, `Hash`, `Debug`,
`Display`, and `Default`. Do not derive a trait merely to satisfy a checklist:
for example, `Copy` changes ownership expectations and `Default` should produce
a meaningful usable value.

- Implement `From` or `TryFrom` on the destination type rather than implementing
  `Into` or `TryInto` directly; the standard blanket implementations provide the
  inverse direction. Use `From` only for infallible, lossless, unsurprising
  conversions.
- Use `AsRef` and `AsMut` for cheap reference-to-reference conversions, not for
  general validation, allocation, or semantic conversion.
- Collection-like types should consider `IntoIterator`, `FromIterator`, and
  `Extend` so they work with ordinary loops and iterator pipelines.
- Implement `Send` and `Sync` only when the representation and semantics support
  them. Never add unsafe implementations as an interoperability shortcut.
- Add serialization support only when serialization is an intentional contract.
  Prefer optional integration when it avoids forcing a dependency, and treat the
  serialized representation as a compatibility surface once consumers rely on
  it.

## Keep Behavior Predictable

- A function whose primary subject is a receiver should normally be a method.
  Constructors and conversions should live on the most specific relevant type.
- Return results instead of using output parameters unless an established FFI,
  buffer-reuse, or performance contract justifies them.
- Operator overloads must preserve the operator's familiar meaning, laws, and
  side-effect expectations. Prefer a named method when behavior would surprise
  a reader.
- Do not add inherent methods to smart-pointer-like wrappers where they can
  collide with methods on the dereference target. Prefer associated functions
  such as `Wrapper::operation(pointer)` for pointer operations.
- Restrict `Deref` to pointer-like behavior or a genuine owning-to-borrowed view;
  see [idioms-and-antipatterns.md](idioms-and-antipatterns.md).

## Preserve Caller Control

If a function needs ownership, accept an owned value. If it does not, borrow.
Do not accept a borrow and unconditionally clone it internally, because that
hides cost and prevents a caller from moving an existing value.

- Avoid allocating a new collection when an iterator, borrowed view, caller-
  supplied buffer, or owned return value provides a clearer and equally safe
  contract. Add complexity only when actual use cases warrant it.
- Expose a useful intermediate result when doing so lets callers avoid repeating
  expensive or fallible work. On failure, consider returning ownership of input
  when callers can meaningfully recover or retry.
- Use generics to remove assumptions consumers reasonably need to control, not
  to make every implementation detail configurable. Keep bounds minimal and
  local, as described in
  [ownership-api-errors-and-docs.md](ownership-api-errors-and-docs.md).
- Make a trait object-safe when dynamic dispatch is an intended use case; do not
  contort a trait for hypothetical trait-object use.

## Give Arguments Domain Meaning

Avoid boolean blindness and ambiguous positional parameters. A call such as
`open(path, true, false)` does not explain its policy. Prefer a named enum,
newtype, options struct, or builder when values have domain meaning or when
several optional arguments can be confused.

Use a typed flag set when options can be combined independently; use an enum
when exactly one mode is valid. Validate invariants at the construction or API
boundary. Provide unchecked variants only for a demonstrated need, and make any
safety or validity contract explicit in the name, documentation, and type
system.

## Design Cleanup Explicitly

`Drop` cannot return an error. If cleanup can fail in a way the caller must
handle, provide an explicit method such as `finish`, `flush`, `shutdown`, or
`close`, and make `Drop` a documented best-effort fallback.

Destructors that can block on I/O, thread joins, executor progress, or unbounded
work are difficult to reason about. Provide an explicit bounded, nonblocking, or
async shutdown path and document what fallback behavior occurs on drop.

## Plan for Compatibility

- Keep struct fields private unless direct field construction and evolution are
  intentionally part of the public contract. Use constructors and accessors to
  preserve room for validation and representation changes.
- Seal a public trait only when downstream implementations are not part of the
  contract. Document that choice; an accidentally implementable trait and an
  unnecessarily sealed trait are both compatibility mistakes.
- Treat public dependency types, trait implementations, conversions, feature
  names, macro syntax, and serialized representations as compatibility surfaces.
  A stable crate should not expose a dependency whose stability policy it cannot
  support.
- Make public types meaningfully debuggable. `Debug` output need not be stable,
  but it should identify the value sufficiently for diagnosis and must not leak
  secrets.
- Document fallibility, panics, safety requirements, ownership effects, and
  non-obvious cost. Examples should demonstrate realistic downstream use and
  use `?` for ordinary error propagation rather than teaching casual `unwrap`.

## Focused Review

For each public item, ask:

1. Does the name accurately communicate borrowing, consumption, and cost?
2. Could a standard trait make the type compose naturally without weakening its
   semantics?
3. Can callers understand arguments and valid states directly from their types?
4. Does the API hide allocation, cloning, blocking, or failure the caller should
   control?
5. Which fields, implementations, dependencies, features, and representations
   become compatibility promises?

## Authoritative Source

The [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) and their
[checklist](https://rust-lang.github.io/api-guidelines/checklist.html) are the
primary basis for this reference. Apply the rationale in context rather than
turning every checklist item into an unconditional lint.
