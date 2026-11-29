# PowerShell GitHub Actions CI

Use this reference when creating or reviewing GitHub Actions that format,
analyze, document, or test PowerShell. Also apply
`github-actions-best-practices` for current action releases, immutable refs,
permissions, concurrency, and timeouts.

## Required Workflow Structure

Use focused workflow files:

- [psscriptanalyzer.yaml](../assets/psscriptanalyzer.yaml) runs formatting and
  PSScriptAnalyzer together.
- [pester.yaml](../assets/pester.yaml) runs PowerShell tests independently.
- [powershell-docs.yaml](../assets/powershell-docs.yaml) regenerates and checks
  external help for modules that maintain generated documentation.

This structure follows the Foundry PowerShell workflow boundaries while making
each workflow independently reviewable, rerunnable, and suitable as a required
check. Formatting and analysis stay together because both use
PSScriptAnalyzer; separating them would duplicate the same module installation.
Pester remains separate because tests have distinct dependencies, failures, and
runtime cost. Documentation is conditional because not every script or module
maintains generated external help.

Do not recreate the former combined `github-workflow.yaml`. Use the shared
labeler assets from `github-actions-best-practices` for the repository-wide PR
labeler rather than duplicating them in this skill.

## Shared Workflow Baseline

All three workflows:

- run for pushes and pull requests to `main`, plus manual dispatch;
- use `permissions: contents: read`;
- cancel stale runs for the same workflow and ref;
- set a finite job timeout;
- check out with the verified immutable action ref and
  `persist-credentials: false`;
- use `pwsh` explicitly; and
- fail when the runner provides PowerShell older than 7.6.

Before adapting an asset, verify the target repository's integration branch,
PowerShell support contract, module layout, test path, and documentation policy.

## Formatting and PSScriptAnalyzer

The analyzer workflow pins PSScriptAnalyzer and imports the exact installed
version. It then performs two checks:

1. Enumerate owned `.ps1`, `.psm1`, and `.psd1` files, excluding `.git`.
2. Compare each file with `Invoke-Formatter` and fail without modifying the
   checkout when formatting differs.
3. Run `Invoke-ScriptAnalyzer` recursively, using
   `.PSScriptAnalyzerSettings.psd1` when the repository provides it.
4. Print all findings, fail on errors, and report warnings without silently
   discarding them.

Keep formatting and linting in `psscriptanalyzer.yaml`. Add repository-specific
generated or vendored exclusions only when those paths actually exist.

The bundled version is PSScriptAnalyzer 1.25.0. Resolve the current stable
compatible PowerShell Gallery release before delivering a new workflow and
update the version deliberately.

## Pester

The Pester workflow pins and explicitly imports Pester 6.2.0, then runs:

```powershell
Invoke-Pester -Path './tests/*' -CI
```

`-CI` is required because it gives the workflow reliable process failure
semantics when tests fail. Do not replace it with `-Passthru` alone. Use a
Pester configuration object instead when the repository maintains coverage,
test-result, tag, or discovery policy.

Tests should import the manifest or module boundary that consumers use. Keep
Linux as the baseline for cross-platform modules and add Windows or macOS only
when the support contract or platform-specific behavior requires them.

Resolve the current stable compatible Pester release before delivery. When a
repository is intentionally pinned to another major version, preserve that
constraint and ensure the test syntax matches it.

## Documentation

Use the docs workflow only when the project maintains generated module help.
Replace `__MODULE_NAME__` and `__MODULE_PATH__` before delivery. A typical path
is a checked-in module manifest such as `./MyModule/MyModule.psd1`.

The workflow pins the supported `Microsoft.PowerShell.PlatyPS` module rather
than the legacy `platyPS` package. It imports the target module, regenerates
command and module Markdown under `docs/`, and fails if Git reports either:

- modifications to tracked documentation; or
- newly generated untracked documentation.

This makes generated help a read-only validation check. Pull-request CI does
not commit or push documentation with a write-capable token. Contributors must
regenerate and commit the documentation in their branch.

The bundled version is Microsoft.PowerShell.PlatyPS 1.0.3. Verify its current
stable compatible release and command interface before updating the workflow.

## Dependency Maintenance

The bundled assets use the current immutable checkout SHA with a readable
release comment and explicit PowerShell module versions. Before delivery:

1. Resolve the latest stable compatible `actions/checkout` release from the
   official repository and verify its full commit SHA.
2. Resolve each module from the PowerShell Gallery.
3. Update a module version only after confirming workflow syntax and repository
   tests remain compatible.
4. Use `.github/workflows/actions.lock` when supported, or retain full action
   SHAs with accurate version comments.
5. Remove every placeholder and parse the resulting YAML.

PowerShell Gallery packages are not covered by the Actions lockfile, which is
why their exact versions remain explicit in workflow environment variables.

## Workflow Review

- The former combined PowerShell CI asset is absent.
- Formatting and PSScriptAnalyzer run together in `psscriptanalyzer.yaml`.
- Pester runs independently with a pinned version and `-CI`.
- Documentation validation is present only for modules that maintain generated
  help and uses `Microsoft.PowerShell.PlatyPS`.
- Generated documentation checks include tracked changes and untracked files.
- Workflows enforce the PowerShell 7.6 minimum, read-only permissions,
  concurrency cancellation, timeouts, and immutable action dependencies.
- The repository-wide labeler comes from `github-actions-best-practices`.
