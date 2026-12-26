# Cargo Projects and Dependencies

## Compatibility Contract

Inspect `edition`, `rust-version`, `rust-toolchain*`, workspace inheritance,
resolver selection, supported targets, feature policy, and CI before changing
syntax or dependencies. The newest locally installed compiler is not proof that
a change respects the project contract.

- Keep the existing edition and MSRV unless upgrading them is in scope.
- If an MSRV is promised, declare `package.rust-version`, test it, and ensure
  dependencies and lockfile format remain usable by it.
- For a new project, choose a current stable edition and toolchain only after
  checking official Rust and Cargo documentation.
- Do not introduce nightly features unless nightly is an explicit project
  requirement. Isolate nightly-only validation from the supported build.

## Crates and Workspaces

Use the smallest crate graph that reflects real compilation, publication, API,
target, or ownership boundaries. A module is usually cheaper than another crate.
Split a crate when independent reuse, compile boundaries, target constraints,
procedural macros, or a deliberately separate public contract justify it.

Keep binary entrypoints thin enough that reusable behavior can be tested through
library APIs. In workspaces, centralize shared package metadata, dependencies,
and lints when that reduces drift without forcing unrelated members into the
same compatibility policy. Avoid cyclic conceptual dependencies even though
Cargo prevents literal crate cycles.

Crate boundaries should balance independent reuse, incremental compilation, and
API clarity against graph and release overhead. Do not split every module by
default or force all repositories into one directory layout; split where a
component has a genuinely independent contract or costly compilation boundary.

## Features and Conditional Compilation

- Features should normally add capability. Document defaults and public feature
  names because downstream users can depend on them.
- Keep optional dependencies behind intentional features and use `dep:` syntax
  when exposing the dependency name is not part of the public feature contract.
- Use `cfg` at narrow boundaries and compile supported branches in CI. Unknown or
  misspelled configuration should be caught with Cargo/rustc checking when the
  project supports it.
- If features are mutually exclusive, fail with a clear compile-time diagnostic
  and test each supported combination; do not pretend `--all-features` is valid.
- Verify `default`, `--no-default-features`, important feature sets, target-only
  code, and `no_std`/allocation modes that the project promises.

### Modular crates and SDKs

Group related capabilities around how consumers use them. For example, a
consumer that only verifies webhooks should be able to omit the HTTP client.
Keep shared prerequisites explicit. Offer convenient groups when useful.

```toml
[features]
default = ["full"]
full = ["users", "incidents", "webhook-receiver"]
users = ["rest-core"]
incidents = ["rest-core"]
rest-core = ["dep:reqwest"]
webhook-receiver = ["dep:ring"]
```

This example assumes optional dependencies on `reqwest` and `ring`. Choose
defaults deliberately. Explain what `full` includes and which capabilities
remain opt-in. Gate modules, re-exports, methods and imports consistently.
Use `required-features` on feature-specific binaries, examples and test
targets. Verify those targets actually run in an enabled configuration.

Document both the default installation and a minimal dependency such as
`example-sdk = { version = "0.4", default-features = false, features = ["users"] }`.
List prerequisites and dependency costs. Check the resolved graph because
another dependency can enable features through Cargo feature unification.

Moving an existing API behind a flag can break callers already using
`default-features = false` even if the default build is unchanged. Mark
the break and show the required flags. For a breaking change on the
`0.3.x` line, use `0.4.0` instead of a patch. For a stable crate, plan a
major release. Compare relevant configurations against the previous tag
with `cargo-semver-checks` where available and compile representative
downstream calls to catch changes the tool misses.

## Manifests, Lockfiles, and Publishing

Treat `Cargo.toml` as product behavior, not bookkeeping. Review package include
or exclude rules, targets, feature wiring, profile changes, metadata, licenses,
and publish settings. Use `cargo package --list` or package verification for
publishable crates so local untracked files do not mask missing artifacts.

Before release, synchronize README versions with the proposed package.
For GitHub Actions, see [Downstream Release Sync workspace mode](../../github-actions-best-practices/references/downstream-release-sync.md#update-the-release-workspace).
Run it after version calculation and before packaging. Include the updated
README in the validated release commit alongside Cargo's version changes.
Check the packaged examples and run `cargo publish --dry-run` for publishable
crates. Configure docs.rs for the public feature surface. Use all features
only when they can coexist and show which items require specific flags.

Follow repository policy for `Cargo.lock`. Applications and other end products
normally commit it for reproducibility. For libraries, understand that
downstream resolution is controlled by the consumer and that the packaged crate
does not use the library repository's lockfile. Never mix an incidental full
dependency update into an unrelated change; review manifest and lockfile diffs
together.

## Dependency Decisions

Before adding a crate, consider whether `std` or existing dependencies suffice,
then assess maintenance, ownership, release cadence, licenses, advisories,
transitive size, compile time, unsafe code, build scripts, proc macros, target
support, MSRV, and enabled features. Disable default features only with a clear
understanding of the resulting contract.

Use normal compatible version requirements unless project policy requires
otherwise. Avoid wildcard and unnecessarily broad requirements. Inspect the
resolved graph with `cargo tree`, including duplicate versions and feature
activation, when dependency behavior or build size is surprising.

For a stable public crate, distinguish implementation dependencies from public
dependencies whose types, traits, conversions, or macros appear in the API.
Leaking a dependency into the public surface couples downstream users to its
versions and compatibility policy. Prefer an owned public type or a narrow
adapter when that coupling is not intentional; when it is intentional, select
and review the dependency as part of the crate's public stability promise. Give
callers an intentional path to the compatible dependency types—often a focused
re-export or public adapter—rather than making them guess which incompatible
version satisfies a trait bound. Do not re-export an entire dependency merely
because it is used internally.

Avoid glob-importing a dependency or unstable namespace because a compatible
release can add a name that collides with local code. Globs are reasonable for a
deliberately curated prelude, test imports such as `use super::*`, or a private
module the project controls when the resulting namespace remains clear.

## Build Scripts and Generated Code

Build scripts run during compilation and affect reproducibility. Keep them
deterministic, emit precise rerun conditions, avoid undeclared network access,
and pass data to the crate through documented Cargo mechanisms. Keep generated
artifacts in the expected output location unless the repository deliberately
checks them in. When code generation or bindings change, validate the generator,
the generated API, supported targets, and clean builds.

Libraries should build on their documented platforms with their declared Cargo
dependencies and prerequisites. Avoid making users install an undocumented code
generator or set ambient environment state for an ordinary default build. When
generation is a release concern, consider publishing reviewed generated output
while retaining the authoritative source and reproducible regeneration path.

## Authoritative Sources

Use the current [Cargo reference](https://doc.rust-lang.org/cargo/reference/),
[Rust edition guide](https://doc.rust-lang.org/edition-guide/), and
[rustup book](https://rust-lang.github.io/rustup/) for volatile toolchain and
manifest behavior. The
[Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/guidelines/index.html)
provide additional project and library design heuristics; apply their rationale
in context rather than treating organization-specific defaults as universal.
