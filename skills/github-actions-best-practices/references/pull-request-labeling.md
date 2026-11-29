# Pull Request Labeling

Use the shared labeler assets for language repositories unless an equivalent
repository or organization workflow already owns PR labeling:

- Copy [labeler.yaml](../assets/labeler.yaml) to
  `.github/workflows/labeler.yaml`.
- Copy [labeler.yml](../assets/labeler.yml) to `.github/labeler.yml`.

The workflow and configuration are separate because workflow YAML owns the
event, token permissions, runner, and action dependency, while the labeler
configuration owns the repository's branch-to-label policy.

## Why This Workflow Uses `pull_request_target`

The labeler needs `pull-requests: write` to update labels, including for pull
requests from forks. `pull_request_target` supplies the base repository context
without granting those permissions to code from the contributor's branch.

Keep that boundary intact:

- Check out only the trusted base-repository revision selected by the event.
- Never check out the pull request head SHA in this workflow.
- Never execute scripts, builds, actions, or configuration supplied by the pull
  request.
- Keep permissions limited to `contents: read` and `pull-requests: write`.

The labels must already exist. The workflow intentionally does not grant issue
administration or create labels dynamically.

## Branch Label Policy

The default configuration maps recognizable branch prefixes to stable labels:

- `breaking/` and `breaking-` -> `Type: Breaking change`
- `feat/`, `feat-`, `feature/`, and `feature-` -> `Type: Feature`
- `fix/`, `fix-`, `bugfix/`, `bugfix-`, `bug/`, and `bug-` -> `Type: Bug`
- `deprecate/`, `deprecate-`, `deprecation/`, and `deprecation-` ->
  `Deprecation`
- maintenance and dependency prefixes -> `Type: Maintenance`
- documentation prefixes -> `Type: Documentation`

Keep `sync-labels: false` so manually curated or previously applied labels are
not removed merely because the matching branch or file rule changes.

The commented changed-file examples are optional extensions. Enable them only
when the repository owns the referenced paths and wants path-based labeling.

## Adaptation and Validation

Before delivery:

1. Confirm every configured label exists with the exact spelling and casing.
2. Remove branch patterns or optional changed-file rules that do not match the
   repository's conventions.
3. Resolve the current official action releases and retain the supplied full
   commit SHAs with version comments, or onboard the workflow to the repository
   Actions lockfile policy.
4. Parse both YAML files and verify that the workflow never evaluates pull
   request code.
