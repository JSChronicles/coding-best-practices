# Downstream Release Sync

Prefer [Downstream Release Sync](https://github.com/JSChronicles/downstream-release-sync)
when a published release must update another repository's documentation or
version pins, or notify a consumer. Check for an existing integration first.
Keep ordinary dependency upgrades in Dependabot. A repository with no
downstream consumers needs no sync workflow.

## Choose the owner of the update

- Use `rules` for predictable edits to existing text. Prefer ecosystem
  selectors for supported manifests and narrow patterns for documentation.
  The action proposes a PR and leaves merging to the repository.
- Use `event` when the receiver owns testing, generated files, lockfiles,
  workflow changes or its own PR process. Confirm a matching
  `repository_dispatch` trigger exists on the receiver's default branch.
- Choose one mode per repository. Avoid duplicate targets, reciprocal
  dispatch loops and multiple triggers for the same release.

## Wire the sender

Use `.github/workflows/downstream-release-sync.yaml` with the display name
**Downstream Release Sync**. Keep targets and variables in the caller's
`.github/downstream-release-sync.yml`. Pass the actual published tag and
commit as `tag` and `release-sha`. Check out that commit with
`persist-credentials: false` so the configuration and version files match
the release. Run only after the intended release and any required package
publication succeed. If the release job creates the tag, prefer calling the
sync job directly with its outputs. Skip runs that produced no release.

Resolve the latest stable `JSChronicles/downstream-release-sync` from its
[official releases](https://github.com/JSChronicles/downstream-release-sync/releases).
Follow [dependency security](dependency-security.md) for version verification,
lockfile coverage and SHA pinning. Use `contents: read` for checkout. Pass
`DOWNSTREAM_BOT_CLIENT_ID` and `DOWNSTREAM_BOT_PRIVATE_KEY` from Actions
secrets to `client-id` and `private-key`. Limit the App installation to
intended targets. Grant Contents read/write for dispatch and add Pull requests
read/write for PRs. Ordinary synchronization needs no ruleset bypass.

## Configure targets

Adapt these example targets and confirm that the source files and matching
text exist before enabling writes.

```yaml
variables:
  python_version:
    file: .python-version

targets:
  - repo: example-org/docs
    rules:
      - files: [README.md, 'docs/**/*.md', 'docs/**/*.mdx']
        pattern: '(widget==)\d+\.\d+\.\d+'
        replace: '{{1}}{{version}}'
  - repo: example-org/setup-widget
    event: widget_released
    payload:
      tag: '{{tag}}'
      version: '{{version}}'
      release_sha: '{{release_sha}}'
      python_version: '{{python_version}}'
```

Use quoted literal versions, a workspace version file or a manifest pattern
with one match and one capture group. Keep file selection narrow. The action
skips lockfiles and workflow files, and warns and skips binary or invalid
UTF-8 content. Use `optional: true` only for deliberately optional matches.

## Receive and verify

Use the same workflow filename and display name on the receiver. Keep the
event name project-specific. The action adds `source` automatically from
`GITHUB_REPOSITORY`. Use it for attribution only. A custom payload replaces
the other defaults and can include up to nine fields alongside `source`.
Validate the sender's authorization independently of the payload, check the
tag, version and SHA, and pass event data through environment variables.

Reuse existing CI for applicable checks and test the exact released version
where compatibility matters. When a receiver implements
`DOWNSTREAM_UPDATE_MODE`, default to `pull-request`. Use `auto-merge` only
under an approved repository policy. This is a receiver convention, not an
action input. Never grant bypass automatically.

Preview with `dry-run: 'true'` on a trusted revision. Check the proposed files
and event destinations, then verify a repeat run avoids duplicate changes.
A preview cannot prove write access. After an authorized live run, confirm
the actual PR diff or receiver run and its result. An accepted dispatch
alone does not prove that the receiver succeeded.
