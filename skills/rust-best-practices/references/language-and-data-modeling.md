# Everyday Rust Language and Data Modeling

Use Rust's language features to make ownership, valid states, numeric behavior,
and control flow visible. This is decision guidance for production code, not a
syntax tutorial; consult the current Rust Book and standard library for complete
language and API details.

## Bindings, Mutation, and Expressions

Start with immutable bindings. Add `mut` when an in-place state transition is
the clearest representation of the algorithm; do not contort a simple loop or
builder solely to eliminate mutation. Keep mutable scope small so readers can
see where state may change.

Shadow a binding only when the new value is the same conceptual value after a
clear refinement, validation, or conversion. Use a new semantic name when both
values remain relevant or when ownership, units, or meaning changed. Remember
that a binding introduced by a pattern can silently shadow an outer binding.

Use expressions and early exits to keep the success path visible. Prefer
`let...else` when one refutable pattern is required and failure immediately
diverges; use `if let` or `while let` when only one pattern matters; use `match`
when each state has policy or when exhaustive checking should force updates as
an enum evolves. Avoid a wildcard arm on a closed internal enum when silently
accepting future variants would be a bug.

## Numbers, Units, and Overflow

Choose a numeric type from the domain and external representation, not merely
the current sample values. Use `usize` for collection lengths and indexing, but
do not put architecture-dependent widths into stable files, network protocols,
FFI layouts, or persistent identifiers. Use fixed-width integers where the
representation is part of the contract.

Do not rely on debug and release builds behaving the same on overflow. Choose
the intended operation explicitly when overflow is possible:

- `checked_*` for a fallible result;
- `saturating_*` for bounded quantities with saturation semantics;
- `wrapping_*` for intentional modular arithmetic;
- `overflowing_*` when both the wrapped value and overflow bit are needed.

Validate divisors, shifts, indices, narrowing conversions, signed/unsigned
boundaries, and allocation-size arithmetic. Floating point has NaN and partial
ordering semantics; do not promise `Eq`, `Ord`, hashing, or exact comparison
without a domain-specific representation or policy. Use newtypes when units,
ranges, identifiers, or security properties must not be mixed accidentally.

## Text, Bytes, and Unicode

`String` is owned, growable UTF-8 text and `&str` is a borrowed UTF-8 slice.
Accept `&str` when observing text and `String` when ownership is stored or
transferred. Keep arbitrary or not-yet-validated external data as bytes until
the encoding boundary validates it.

Do not index a string as though bytes, Unicode scalar values (`char`), and
user-perceived grapheme clusters were interchangeable. Byte slicing must land on
UTF-8 character boundaries and can still split a grapheme. Choose `bytes()`,
`chars()`, or an appropriate Unicode segmentation library according to the
actual requirement. State normalization, case-folding, locale, and path-encoding
policy when correctness depends on them.

Avoid repeated `format!` or concatenation in a hot loop when one reusable
`String`, `write!`, or known capacity is clearer, but optimize allocation only
when the workload or measurement warrants it.

## Collections and Lookup

Choose a collection for its observable semantics:

- `Vec<T>` for the default contiguous ordered sequence;
- `VecDeque<T>` for efficient work at both ends;
- `HashMap`/`HashSet` for unordered hashed lookup;
- `BTreeMap`/`BTreeSet` for sorted iteration, ranges, or deterministic order.

Do not expose or test `HashMap` iteration order. Use the entry API when insertion
or mutation depends on whether a key exists so lookup and ownership are handled
once. Prefer borrowing a compatible key for lookup rather than allocating an
owned key merely to call `get`. Preallocate only when a useful size estimate is
available and retained capacity is acceptable.

Collections own inserted owned values; collections of references inherit the
lifetime constraints of their referents. Select owned values, stable indices,
or handles when stored references would tie the data structure to an awkward
external lifetime.

## Enums and Patterns

Use an enum when a value is exactly one of several states and let each variant
carry only the data valid for that state. Prefer `Option` to sentinels and
`Result` to an error encoded as an ordinary value. This makes invalid field
combinations and forgotten states harder to express.

Use destructuring to name only the fields relevant to a branch. Be deliberate
with `_`, `..`, match guards, `@` bindings, and reference patterns: an ignored
field may also hide a state that deserved validation. Keep match arms focused;
move substantial behavior into named methods when the match becomes a second
implementation of the type's domain logic.

## Iterators and Closures

Iterators are lazy until consumed. Ensure a pipeline ends in a consumer or is
returned intentionally. Choose the ownership form explicitly:

- `iter()` yields shared references;
- `iter_mut()` yields mutable references;
- `into_iter()` consumes the source and yields owned items where applicable.

Prefer an iterator pipeline when each adapter expresses one recognizable
transformation. Prefer a loop when the body has several stateful responsibilities,
complex early exits, or clearer error policy. Do not force a long chain merely
to appear idiomatic; loops and iterators can compile to similarly efficient code.

Closures capture only what their body uses, by borrowing, mutably borrowing, or
moving as required. Use `move` for an ownership boundary, not as a reflex, and
review what is copied or moved into a spawned or long-lived closure. See
[idioms-and-antipatterns.md](idioms-and-antipatterns.md) for deliberate capture
and [ownership-api-errors-and-docs.md](ownership-api-errors-and-docs.md) for
`FnOnce`, `FnMut`, and `Fn` bounds.

## Traits, Associated Types, and Lifetimes

Traits express shared behavior and contracts. The orphan rule permits an
implementation only when the trait or the implementing type is local; use a
newtype when a foreign trait must be implemented for a foreign representation.
Do not create a trait only to imitate inheritance or to mock one concrete type.

Use an associated type when an implementation has one canonical related type,
as `Iterator::Item` does. Use a generic trait parameter when the same type may
validly implement the trait several times for different counterpart types.
Document associated types and defaulted behavior because they are part of the
implementor contract.

Lifetime annotations describe relationships between references; they do not
extend how long data lives. Rely on elision when the relationship is clear, and
name lifetimes when inputs and outputs require an explicit relationship. Avoid
adding `'static` or leaking memory to satisfy a local compiler error. If a
borrowed field spreads lifetime parameters through unrelated layers, consider
whether the object should own its data instead.

## Smart Pointers and Interior Mutability

Use `Box<T>` for ownership of a heap value when indirection, recursive sizing,
trait-object storage, or an owning allocation is actually needed—not as a
default wrapper. Address-sensitive invariants require the appropriate pinning
contract; heap allocation alone is not that contract. Use `Rc<T>` for
single-threaded sharing and `Arc<T>` for atomically reference-counted sharing
across threads when `T` permits it, understanding that neither makes mutation
safe by itself.

Reference counting does not collect cycles. Model ownership edges with strong
references and non-owning back-links or observers with `Weak`; review graphs,
callbacks, caches, and parent/child links for cycles and shutdown leaks.

`Cell` and `RefCell` move selected mutation or borrow checks to runtime;
`RefCell` can panic on a borrow-rule violation. Encapsulate them behind domain
operations and use fallible borrowing when a dynamic borrow conflict is an
expected condition.
They are not thread-safe substitutes for locks. Likewise, a mutex provides
synchronization, not a proof that the protected state machine is correct.

## Focused Review

Ask:

1. Are mutation, ownership, and early exits visible in the smallest useful
   scope?
2. Are arithmetic overflow, conversions, units, and platform widths explicit?
3. Does text processing use the required byte, scalar, or grapheme semantics?
4. Does the collection promise the ordering and lookup behavior consumers need?
5. Will a new enum variant be handled deliberately rather than swallowed?
6. Do iterator, closure, lifetime, and smart-pointer choices match the real
   ownership duration and execution model?
7. Can any strong-reference graph form a cycle that prevents cleanup?

## Authoritative Sources

The current [Rust Programming Language](https://doc.rust-lang.org/book/) is the
primary foundation for everyday language semantics. Relevant chapters include
[common programming concepts](https://doc.rust-lang.org/book/ch03-00-common-programming-concepts.html),
[ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html),
[enums and pattern matching](https://doc.rust-lang.org/book/ch06-00-enums.html),
[collections](https://doc.rust-lang.org/book/ch08-00-common-collections.html),
[traits and lifetimes](https://doc.rust-lang.org/book/ch10-00-generics.html),
[iterators and closures](https://doc.rust-lang.org/book/ch13-00-functional-features.html),
[smart pointers](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html), and
[patterns](https://doc.rust-lang.org/book/ch19-00-patterns.html). Use the
standard-library documentation and Rust Reference for exact API and language
contracts beyond the book's teaching scope.
