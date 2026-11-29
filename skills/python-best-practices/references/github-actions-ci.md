# Python GitHub Actions CI

Use this reference when creating or reviewing GitHub Actions that lint, format,
build, or test Python. Also apply `github-actions-best-practices` so action
releases, lockfiles or SHA pins, permissions, triggers, and runner behavior
follow the repository's current policy.

## Required Workflow Split

Keep Python tests separate from Ruff checks:

- Use [pytest.yaml](../assets/pytest.yaml) for Python projects without a CLI.
- Use [pytest-cli.yaml](../assets/pytest-cli.yaml) when the project exposes a
  CLI that needs build and smoke coverage. Replace every `__...__` placeholder
  with project-specific commands before delivering the workflow.
- Use [pytest-matrix.yaml](../assets/pytest-matrix.yaml) for an advanced
  compatibility matrix when the project explicitly supports multiple operating
  systems or Python versions. Tailor the matrix and replace or remove its CLI
  placeholders before delivery.
- Use [ruff.yaml](../assets/ruff.yaml) for Ruff linting and formatting.

The split gives tests and code-quality checks independent statuses, failure
messages, and reruns. Keep Ruff linting and formatting together because the
same tool and installation provide both checks; this avoids duplicating setup
while retaining one focused Ruff quality gate.

Do not combine pytest and Ruff into one workflow. Do not add build or CLI smoke
steps to the basic pytest workflow when the project does not expose a CLI. Do
not use the advanced matrix merely because the template exists; every matrix
entry must represent a supported compatibility target.

## Pytest Workflow

The standard pytest workflow should:

1. Run for pushes and pull requests to the integration branch and allow manual
   dispatch.
2. Run directly on a supported GitHub-hosted runner; a Python test workflow
   does not need a job container merely to select an interpreter.
3. Check out the repository and install `uv`.
4. Install the project with `uv sync --all-extras --all-groups` so tests cover
   every declared feature and development dependency.
5. Add the checkout root to `PYTHONPATH` so source-tree imports resolve
   consistently during the test run.
6. Run `uv run pytest --cov` so test failures and coverage policy fail the
   dedicated Python Tests check.

Keep `permissions: contents: read` explicit because this validation workflow
only needs to read repository content.

## CLI Pytest Workflow

For an installable application with a console entrypoint, use the CLI pytest
variant and add these steps after dependency installation:

1. Run `uv build` so invalid package metadata or distribution construction
   fails before the test suite.
2. Run `uv run <command> --help` plus safe, representative subcommands that do
   not mutate external or production state.
3. Set `PYTHONPATH` and run the full pytest suite with coverage.

Choose smoke commands from the actual CLI. Cover argument parsing, command
registration, and lightweight startup paths without credentials or external
services. These commands exercise the synchronized project environment; the
build step separately proves that the distributions can be created.

## Advanced Pytest Matrix

Use the advanced matrix only when the package's metadata or support policy
promises more than one Python version or operating system. Follow the Anvil
pattern in `pytest-matrix.yaml`:

1. Define named platform entries so job names distinguish Linux, macOS, and
   Windows clearly.
2. Install each matrix interpreter with `actions/setup-python`; keep
   `UV_PYTHON` aligned so `uv sync --locked` uses that same interpreter.
3. Set `fail-fast: false` when maintainers need the complete compatibility
   result instead of stopping after the first failure.
4. Select one primary cell for coverage, package build, and safe CLI smoke
   commands. Run the ordinary test suite without coverage in the remaining
   cells to avoid repeating expensive or identical work.
5. Add a small aggregate `pytest` job that depends on the matrix and fails
   unless the full matrix succeeds. This preserves one stable required-check
   name even when matrix dimensions change.

Remove the build and CLI smoke steps for a non-installable project or library
that has no console entrypoint. Keep them on the primary cell for installable
CLI applications, and replace every placeholder with commands from the actual
project.

## Ruff Workflow

The Ruff workflow should:

1. Use the same triggers as the pytest workflow and run directly on a supported
   GitHub-hosted runner; a Python job container is unnecessary.
2. Install `uv` and the project-supported Python version with
   `astral-sh/setup-uv`.
3. Synchronize the locked development environment so CI uses the Ruff version
   declared by the project rather than an independently selected release.
4. Run `uv run ruff check --output-format=github` so lint findings become
   GitHub annotations. Preserve repository-specific exclusions such as
   generated, documentation, or editor directories.
5. Run `uv run ruff format --check` so CI verifies formatting without rewriting
   the branch.

## Dependency and Template Maintenance

The bundled assets are starting points, not permanently current dependency
records. Before using them:

- resolve the latest stable compatible releases for `actions/checkout`,
  `actions/setup-python`, and `astral-sh/setup-uv` from their official
  repositories;
- use readable full release tags with `.github/workflows/actions.lock`, or full
  commit SHAs when a lockfile is unavailable;
- choose runner and Python matrix entries from the project's declared support
  contract, and change `main`, exclusions, or commands when repository metadata
  and local conventions require different values; and
- remove every placeholder and parse the resulting YAML before delivery.

## Workflow Review

- Pytest and Ruff are separate workflows and independent required checks.
- Ruff linting and formatting remain together in `ruff.yaml`.
- The CLI pytest variant is used only when a real console entrypoint exists.
- The advanced matrix is used only for declared operating-system or Python
  compatibility, and its aggregate `pytest` job reflects every matrix cell.
- CLI smoke commands are safe, representative, and project-specific.
- Tests run with all declared extras and dependency groups and collect coverage.
- Standard Python tests use uv directly on a hosted runner; the advanced matrix
  installs each explicit interpreter with `actions/setup-python`. Ruff uses the
  locked uv environment without an unnecessary job container.
- Action releases are current and protected by an Actions lockfile or full SHA
  pins.
- Pull-request jobs have read-only permissions and receive no secrets.
