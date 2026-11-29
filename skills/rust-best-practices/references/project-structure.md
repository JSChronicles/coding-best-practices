# Rust Project Structure

Choose the smallest structure that expresses the project's real runtime,
dependency, API, target, and ownership boundaries. Cargo conventions should make
the tree recognizable without forcing every project into a workspace.

## Structural Units

- A **module** organizes names, privacy, and related behavior inside one crate.
  Prefer modules before adding compilation units.
- A **crate** is a compilation and linking unit with one crate root and module
  tree. A crate produces a library, binary, procedural macro, or another Cargo
  target type.
- A **package** is one `Cargo.toml`. It may contain at most one library target
  and any number of binary, example, test, and benchmark targets.
- A **workspace** coordinates multiple packages with a shared lockfile, target
  directory, commands, and optionally shared metadata, dependencies, and lints.

## Layout Decision

Use the first layout that satisfies the project:

1. Start with one binary or library package.
2. Add modules when a cohesive capability needs its own namespace or privacy
   boundary.
3. Add a library target beside a binary when domain behavior should be tested or
   reused without invoking the process entrypoint.
4. Add more binary targets when executables share the same library, dependencies,
   version, and release lifecycle.
5. Create a workspace only when packages need distinct dependencies, targets,
   publication/versioning, compile boundaries, owners, or independent reuse.
6. Use specialized crates where Cargo requires or strongly benefits from them,
   such as procedural macros, FFI adapters, platform bindings, or `no_std` cores.

Do not create one crate per module, one module per type, or a workspace merely
because the project may grow later.

## Small Binary

Use this for a focused CLI, daemon, job, or tool whose behavior is still
cohesive:

```text
my-app/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── main.rs
│   ├── config.rs
│   └── processing.rs
└── tests/
    └── cli.rs
```

Keep `main.rs` responsible for process policy: configuration loading, dependency
construction, telemetry setup, signal handling, exit status, and calling the
application behavior. Split modules by capability when `main.rs` stops being
easy to scan. Do not introduce generic `utils`, `helpers`, `common`, or
`manager` modules as substitutes for naming a responsibility.

## Library Package

Use this for reusable functionality with an intentional public API:

```text
my-library/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── client.rs
│   ├── error.rs
│   └── protocol/
│       ├── mod.rs
│       ├── request.rs
│       └── response.rs
├── tests/
│   └── public_api.rs
└── examples/
    └── basic.rs
```

Let `lib.rs` explain and assemble the public surface rather than hold most of the
implementation. Keep internal modules private and re-export only deliberate API
items. Put unit tests near private behavior, integration tests under `tests/`
for consumer-visible behavior, and runnable usage under `examples/` when it
provides value beyond doctests.

For a module with children, follow the repository's established `foo.rs` plus
`foo/child.rs` or `foo/mod.rs` convention. Rust supports both; consistency and a
clear module tree matter more than converting between them without cause.

## Application with a Testable Core

Use one package with both `src/lib.rs` and `src/main.rs` when an executable has
substantial domain behavior but does not need multiple package boundaries:

```text
my-service/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── lib.rs
│   ├── main.rs
│   ├── orders/
│   │   ├── mod.rs
│   │   ├── model.rs
│   │   └── service.rs
│   ├── storage.rs
│   └── transport.rs
└── tests/
    └── service_behavior.rs
```

The binary is the composition root; the library owns testable behavior. Keep
process termination, argument parsing, global telemetry initialization, and
signals out of reusable library modules. Organize primarily by domain or
capability. Use horizontal layers only when the architecture truly has stable
layer boundaries; avoid scattering one feature across many generic folders by
default.

## Multiple Binaries in One Package

Use `src/bin/` when executables share the package library and release together:

```text
my-tools/
├── Cargo.toml
└── src/
    ├── lib.rs
    └── bin/
        ├── import-data.rs
        └── export-data.rs
```

A multi-file binary may use `src/bin/tool-name/main.rs` with sibling modules.
Move shared behavior into the package library rather than importing source files
between binaries. Split into packages when executables need materially different
dependencies, targets, versions, permissions, owners, or release cadence.

## Multi-Crate Workspace

Use a workspace for components with real independent boundaries:

```text
my-platform/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   ├── domain/
│   │   ├── Cargo.toml
│   │   └── src/lib.rs
│   ├── storage/
│   │   ├── Cargo.toml
│   │   └── src/lib.rs
│   └── api/
│       ├── Cargo.toml
│       └── src/lib.rs
└── apps/
    └── server/
        ├── Cargo.toml
        └── src/main.rs
```

Names such as `crates/` and `apps/` are conventions, not requirements. Follow
the repository's established layout. Define dependency direction deliberately:
domain code should not depend on delivery or infrastructure adapters merely for
convenience. Centralize workspace metadata, dependency versions, and lints where
that prevents drift, while allowing packages to preserve distinct MSRV,
features, or publication contracts when required.

Do not split solely to imitate architectural layers. A crate boundary increases
manifest, dependency, build, release, and API maintenance. Use it when those
boundaries are desirable or when incremental compilation materially benefits.

## Specialized Workspaces

### Procedural Macro

Procedural macros require a `proc-macro` crate. Keep the user-facing crate as the
stable API and re-export macros when appropriate:

```text
crates/
├── widget/
│   ├── Cargo.toml
│   └── src/lib.rs
└── widget-macros/
    ├── Cargo.toml
    └── src/lib.rs
```

For substantial expansion logic, an additional ordinary library can hold parser
or code-generation behavior that is directly unit tested. Do not create the
third crate when the macro is small enough to test clearly in place.

### FFI or Platform Boundary

Keep business logic safe and platform-neutral, with foreign translation in a
narrow adapter:

```text
crates/
├── engine/          # Safe domain behavior
├── engine-ffi/      # C ABI exports and translation
└── vendor-sys/      # Raw generated bindings, only when needed
```

Use a `-sys` package only when owning raw native bindings is a real contract.
Keep allocation, ownership, error, and panic translation at the FFI boundary.
Treat the raw binding crate or module as a dependency-graph leaf. Foreign
callbacks may make the runtime call graph bidirectional, but callback trampolines
and retained state should remain inside the FFI adapter rather than leak foreign
types or unsafe obligations into the domain crates.

### `no_std`, Embedded, or Multiple Targets

Separate portable logic from platform startup and hardware adapters when target
constraints warrant it:

```text
crates/
├── core-model/      # no_std-capable logic
├── platform-hal/    # Target integration
└── firmware/        # Binary entrypoint
```

Do not advertise `no_std` through a feature toggle alone unless every supported
combination compiles. Keep target-specific `cfg` near the adapter boundary and
provide a compile-checked fallback or clear diagnostic for unsupported targets.

## Files and Module Boundaries

- Group code by capability, domain, or invariant. A module should have a name
  that explains what it owns.
- Keep crate roots as maps of the crate: documentation, module declarations,
  selected re-exports, and little implementation.
- Prefer private modules and the narrowest useful visibility. Use
  `pub(crate)` or `pub(super)` only when the relationship is intentional.
- Keep types near the behavior and invariants they own. Avoid central `models`,
  `types`, or `constants` dumping grounds unless those are genuine shared
  contracts.
- Avoid deep nesting that makes paths and dependency direction hard to follow.
  Split or flatten based on cohesion, not an arbitrary maximum depth.
- Put generated build output under Cargo's `OUT_DIR`; if generated source is
  checked in, keep its source, regeneration command, and review boundary clear.

## Supporting Targets

Use Cargo's conventional directories when the target is real:

- `tests/` for external-crate integration tests;
- `examples/` for runnable consumer examples;
- `benches/` for benchmarks;
- `src/bin/` for additional binaries.

Do not create empty conventional directories. Large integration suites can use
one test target with submodules to avoid unnecessary per-file crate compilation.

## Structure Review

Ask:

- Can a contributor identify the composition root and public API quickly?
- Do modules own cohesive capabilities and keep implementation private?
- Does every crate boundary provide an actual benefit?
- Is dependency direction visible and free of cycles or backdoor globals?
- Are tests, examples, benchmarks, generated code, and binaries in conventional
  locations for their purpose?
- Can a small change remain local, or does the layout force edits across generic
  layers and pass-through modules?

Use the current Cargo
[package layout](https://doc.rust-lang.org/cargo/guide/project-layout.html),
[target conventions](https://doc.rust-lang.org/cargo/reference/cargo-targets.html),
and Rust Book guidance on
[packages, crates, and modules](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)
as the authoritative baseline.
