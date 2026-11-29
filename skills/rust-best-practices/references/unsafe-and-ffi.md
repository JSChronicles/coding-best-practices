# Unsafe Rust and FFI

## Safety Contract First

Before writing unsafe code, state the operation that safe Rust cannot express,
the invariants required by the unsafe operation, who establishes them, and how
the surrounding API prevents safe callers from violating them. If the contract
cannot be stated precisely, the code is not ready to be unsafe.

- Minimize unsafe surface area and expose a safe wrapper when all valid inputs
  can be checked or encoded.
- Put a `// SAFETY:` explanation next to each unsafe block or implementation.
  Explain why this site satisfies the relevant contract; do not merely repeat
  what the operation does.
- Keep unsafe operations in explicit unsafe blocks, including inside
  `unsafe fn`, so the proof boundary remains visible.
- Document caller obligations in a public `# Safety` section and ensure they are
  sufficient for every operation performed.
- Do not implement unsafe traits such as `Send` or `Sync` unless their complete
  semantic contract is proven for all reachable states and operations.

Review pointer provenance, alignment, initialization, validity, aliasing,
lifetimes, allocation/deallocation pairing, integer conversion, overflow, and
drop behavior. Consider panics and early returns at every point where ownership
has been partially transferred or initialized.

Unsafe abstractions must remain sound in the presence of adversarial but safe
code. Do not assume a safe `Clone`, `Deref`, iterator, callback, or `Drop`
implementation behaves conveniently. If user code can panic during a partial
mutation, preserve a valid state, poison the abstraction, or otherwise prevent
later safe calls from reaching undefined behavior.

## Abstraction and Validation

Keep raw pointers and representation tricks behind a narrow abstraction whose
safe methods preserve the invariant. Test the safe surface normally, then use
Miri for supported executions involving raw memory, aliasing, initialization,
or unsafe standard-library operations. Add fuzzing or property tests for parsers
and state transitions. Use sanitizers or platform tooling when foreign code,
threads, or behavior outside Miri's model is relevant.

Miri and sanitizers increase confidence but do not prove soundness. Manually
review the safety argument, including zero-length values, panic paths, unusual
alignment, concurrency, and destructor order.

## Layout, Pinning, and Self-Reference

Do not assume Rust layout without a documented representation guarantee.
`repr(C)` supplies C-compatible layout rules but does not make field contents,
pointers, enums, or ownership automatically FFI-safe. Treat transmute-like
operations as a last resort and verify size, alignment, validity, and lifetime
requirements explicitly.

Pinning is a library contract, not a general immovability switch. Use it only
when an address-sensitive invariant requires it, keep projection sound, and do
not create self-referential structures with ordinary references whose validity
depends on an untracked move.

## FFI Boundaries

- Keep raw bindings and foreign calls at a dependency-graph leaf behind a small
  safe adapter wherever practical. Domain modules should depend on safe Rust
  interfaces rather than import raw foreign types or scatter unsafe calls.
- Use the exact ABI, fixed-width or C-compatible types, representation, calling
  convention, symbol ownership, and platform assumptions required by the
  foreign interface.
- Treat exported symbol names and linker sections as unsafe global contracts.
  On Rust 2024 use unsafe attribute syntax such as `#[unsafe(no_mangle)]` or
  `#[unsafe(export_name = "...")]`, include a `SAFETY` justification, and use a
  collision-resistant project prefix. Preserve older syntax only when the
  supported edition or MSRV requires it and verify the applicable lint policy.
- Define who allocates, frees, retains, mutates, and synchronizes every handle or
  buffer. Encode nullable pointers and lengths carefully and validate them before
  forming Rust references or slices.
- Do not let unwinding cross an ABI boundary unless the selected ABI and both
  sides explicitly support it. Catch and translate Rust panics when a foreign
  caller requires that boundary.
- Convert strings and paths with explicit encoding and termination rules. Never
  assume foreign bytes are valid UTF-8 or that Rust strings are NUL-terminated.
- Ensure callbacks cannot outlive captured Rust state. Account for callbacks
  from foreign threads, deregistration races, and shutdown order.
- Generate bindings from the authoritative headers or interface definition when
  practical; review generated changes and wrap them rather than hand-editing.

"Leaf" describes architectural containment, not a promise that the runtime call
stack only points outward. Foreign libraries may call Rust callbacks, spawn
threads, or retain handles. Keep those reversals inside explicit registration,
trampoline, and ownership adapters so the rest of the system still sees a safe
Rust contract. Avoid repeatedly crossing `safe Rust -> foreign code -> raw Rust`
through domain layers when one owned boundary can translate the operation.

Miri cannot execute most foreign functions or platform APIs. Structure the
boundary so pure-Rust unsafe logic and safe-wrapper invariants can run under Miri
with a fake or test backend where faithful. Validate the real ABI, allocator,
callbacks, threading, and native lifetime behavior with compiled integration
tests plus applicable sanitizers, platform debuggers, or foreign-language tools.
Neither test path replaces the manual safety argument.

## Authoritative Sources

Consult the current [Rustonomicon](https://doc.rust-lang.org/nomicon/),
[Unsafe Code Guidelines reference](https://rust-lang.github.io/unsafe-code-guidelines/),
the [Rust 2024 unsafe-attribute guidance](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html),
and [Miri documentation](https://github.com/rust-lang/miri) when unsafe or FFI
behavior is involved. The
[Pragmatic Rust correctness guidelines](https://microsoft.github.io/rust-guidelines/guidelines/correctness/index.html)
add useful adversarial-review cases. Where the unsafe-code model is intentionally
unsettled, avoid relying on behavior not guaranteed by language or library
contracts.
