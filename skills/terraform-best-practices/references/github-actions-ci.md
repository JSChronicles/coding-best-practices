# Terraform GitHub Actions CI

Use this reference when creating or reviewing GitHub Actions for Terraform
formatting, initialization, validation, planning, deployment, linting, or
documentation. Also apply `github-actions-best-practices` for action currency,
immutable refs, permissions, OIDC, concurrency, artifacts, and trust boundaries.

## Workflow Set

Use focused workflow files with stable responsibilities:

- [terraform-validation.yaml](../assets/terraform-validation.yaml) validates a
  pull request, creates the saved plan, uploads it, and reports the plan on the
  pull request.
- [terraform-deploy.yaml](../assets/terraform-deploy.yaml) runs only from the
  trusted integration branch, finds the successful validation run, downloads
  its saved plan, and applies that exact plan.
- [terraform-docs.yaml](../assets/terraform-docs.yaml) renders and pushes
  generated Terraform documentation.
- [tflint.yaml](../assets/tflint.yaml) initializes the checked-in TFLint
  configuration and runs linting as its own required check.

The separation gives validation, deployment, documentation, and linting
independent permissions, statuses, failure output, concurrency, and reruns.
Never fold deployment into pull-request validation or recreate a plan during
deployment.

The assets encode the standard repository layout: Terraform under `terraform/`
and automation configuration under `automation/`. Adapt those paths only when
the repository intentionally uses a different layout.

## Terraform Validation

The validation workflow runs for pull requests to `main` and manual dispatch.
Its concurrency group cancels stale validation for the same workflow and ref,
which prevents obsolete plans from consuming runner time.

Preserve this order:

1. Check out the pull-request revision.
2. Install the repository's approved Terraform version.
3. Configure the planning identity when provider or backend access requires it.
4. Run `terraform fmt -check -diff`.
5. Initialize with `terraform init -reconfigure -no-color`.
6. Run `terraform validate`.
7. Create `tfplan` with `-lock=false -input=false`.
8. Upload the successful plan for seven days.
9. Create or update the stable pull-request plan comment.
10. Fail the workflow when plan creation failed.

The template allows formatting and planning to continue so later steps can
report useful context. The final plan-status step makes plan failure fatal.
Formatting is therefore advisory in this exact template; make it fatal only
when repository policy requires formatting to block merging.

The optional AWS credential step is commented out because validation does not
always need cloud access. Enable it only when planning requires a narrowly
scoped OIDC role. Remove unused `id-token`, `security-events`, or other elevated
permissions when their corresponding integration is not enabled.

The pull-request comment uses a stable marker. It updates the most recent bot
comment only when no human has replied after it; otherwise it creates a new
comment so human discussion is not overwritten. Plan output can contain
sensitive values, so use this reporting behavior only when the repository's
plan content is safe to expose to pull-request readers.

## Terraform Deploy

The deploy workflow runs on pushes to `main` or manual dispatch and explicitly
rejects Dependabot. Its concurrency group does not cancel an in-progress apply,
which prevents a newer commit from interrupting state mutation.

Preserve this order:

1. Enforce the trusted event, branch, and actor condition.
2. Check out the deployment commit.
3. Install the same Terraform version used for validation.
4. Authenticate to AWS through OIDC using repository variables.
5. Find the pull request associated with the deployment commit.
6. Find the successful `terraform-validation.yaml` run for that pull request's
   head SHA.
7. Fail closed when no matching successful validation run exists.
8. Download that run's `tfplan` artifact into `terraform/`.
9. Reinitialize the backend.
10. Apply the downloaded plan without recomputing it.

The workflow needs `actions: read` to locate and download another run's
artifact, `pull-requests: read` to map the merge commit back to its pull request,
and `id-token: write` for AWS OIDC. It never runs `terraform plan`.

Use a protected GitHub environment when the repository requires approval,
environment-scoped variables, or a dedicated production role. Applying
infrastructure always remains an externally authorized action; adding this
template to a skill does not authorize a live apply.

## Terraform Docs

The docs workflow runs for pushes and pull requests to `main` and allows manual
dispatch. It checks out the target branch with full history, renders docs from
the Terraform configuration, and pushes updated documentation using the
repository token.

This workflow intentionally needs `contents: write`. Keep it separate from
validation so other Terraform checks remain read-only. Confirm that branch
protection, fork behavior, and repository policy permit workflow-authored
commits. Never expose additional secrets or execute pull-request-provided code
with this write token.

The template expects `automation/.terraform-docs.yml` to define output policy.
Create or select that configuration deliberately; do not invent a second docs
format in workflow YAML.

## TFLint

The TFLint workflow is an independent, read-only quality check. It:

1. Checks out the repository.
2. Installs TFLint with the pinned setup action.
3. Prints the installed version for diagnostics.
4. Initializes plugins from `automation/.tflint.hcl`.
5. Runs TFLint against `terraform/` with compact output.

Keep provider and ruleset plugin versions constrained in the checked-in TFLint
configuration. Set an explicit `tflint_version` when the repository requires a
specific CLI release; otherwise the setup action's current behavior applies.

## Versions and Immutable Dependencies

The templates contain full commit SHAs with readable release comments. Before
using them, verify the current stable compatible release and official commit for
every action. Update both the SHA and version comment together.

Keep the Terraform CLI version synchronized across validation and deployment
and compatible with the repository's `required_version`. The templates use
Terraform 1.15.2 as the standard pinned version; change it only as an intentional
toolchain update.

Do not replace immutable refs with mutable major tags. If the target repository
uses `.github/workflows/actions.lock`, onboard the resulting workflows and
verify the generated lockfile instead of editing it manually.

## Workflow Review

- Validation, deploy, docs, and TFLint remain focused workflow files.
- Validation is the only workflow that creates `tfplan`.
- Deploy downloads the successful validation artifact and never recomputes a
  plan.
- Validation uses `-lock=false`; apply keeps normal state locking enabled.
- Plan artifacts have short retention and are never exposed beyond the intended
  trust boundary.
- AWS authentication uses OIDC and repository variables, not long-lived keys.
- Documentation is the only workflow in this set with `contents: write`.
- TFLint uses the checked-in configuration and runs independently.
- Action dependencies use verified immutable SHAs with accurate version
  comments.
- Every elevated permission has a corresponding enabled step.
