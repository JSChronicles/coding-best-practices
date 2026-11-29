# Rust GitHub Actions CI

Apply `github-actions-best-practices` for workflow permissions, triggers,
dependency locking, caching, concurrency, artifacts, and publishing security.
This reference owns the Rust-specific commands and matrix semantics.

## Baseline Jobs

Use repository commands when present. A typical pull-request workflow enforces
formatting, Clippy, tests, and documentation or build validation as separate
failure-visible concerns. Do not let a later command hide an earlier failure.

```console
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features
cargo test --workspace --all-targets --all-features
cargo test --doc --workspace
cargo doc --workspace --all-features --no-deps
```

Adapt features if `--all-features` is unsupported. Use the workspace's lint
policy for Clippy rather than automatically adding `-D warnings` to a floating
toolchain. Use `--locked` when the committed lockfile is the intended resolution
contract, and do not let CI rewrite it silently.

## Toolchains and Matrices

Test stable or the pinned supported toolchain. Add an MSRV job when the project
promises one, and ensure that job exercises dependencies resolvable at the MSRV.
Use nightly only for an explicitly nightly project or isolated tools such as
some sanitizer or formatting checks; a nightly tooling job must not redefine the
stable support contract.

Choose operating-system, architecture, target, feature, and `no_std` matrices
from supported behavior and platform-sensitive code. Do not create a Cartesian
product with little risk coverage. Cross-compilation proves compilation, not
runtime behavior; run tests on representative native targets where required.

## Specialized Checks

Add Miri, fuzzing, model checking, semver checks, dependency policy, coverage,
benchmarks, or package/publish dry runs when the code and release contract
justify their cost. Pin tool versions or install them through a controlled
mechanism and define what is required versus informational.

## Caching and Artifacts

Treat caches as performance hints. Keys must account for toolchain, target,
profile, features, and dependency inputs sufficiently to avoid misleading reuse.
Never cache credentials. Upload test reports, coverage, binaries, or package
artifacts only when another job or a human needs them, with bounded retention and
no embedded secrets.

## Publishing

Pull-request jobs must not receive registry or release credentials. Gate
publishing on protected events and successful validation, verify the package
contents, and publish the already validated artifact where the release design
supports it. Avoid recompiling materially different source or dependency state
after approval.

## Workflow Review

- Rust versions match the declared support and MSRV policy.
- Formatting, linting, tests, docs, feature combinations, and targets reflect
  the actual crate contract.
- Lockfile handling and dependency caching are intentional.
- Current actions are managed through the repository's Actions lockfile or
  full-SHA policy.
- Specialized tools are pinned, scoped, and justified.
- Pull-request workflows have minimal permissions and no publish secrets.
