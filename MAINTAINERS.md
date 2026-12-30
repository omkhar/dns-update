# Maintainer Notes

The maintainers publish this repository as `dns-update`.
This document uses ASD-STE100 Simplified Technical English.

## Recommended GitHub Repository Settings

Apply these settings in GitHub before you accept outside contributions:

- Default branch: `main`
- Enable squash merge
- Disable merge commits
- Automatically delete head branches after merge
- Require pull requests to merge changes into `main`
- Require approval and conversation resolution before merge
- Protect `main` from force-pushes and direct pushes
- Enable Dependabot alerts
- Enable Dependabot security updates
- Enable private vulnerability reporting

## Suggested Required Checks

If you protect `main`, require these checks:

- `CI / Pull Request Reviewability`
- `CI / Lint and Static Analysis`
- `CI / Test (ubuntu-24.04)`
- `CI / Test (macos-26)`
- `CI / Test (windows-2025)`
- `CodeQL / CodeQL`
- `Dependency Review / Dependency Review`
- `zizmor / Analyze workflows`

## Releases

- Use SemVer tags such as `v1.0` for public releases.
- The GitHub release workflow publishes assets from signed tags only.
- The `Build Binaries` workflow publishes `build-*` pre-releases from `main`
  for automatic host installs. These never take the Latest release slot.
- Keep `CHANGELOG.md`, `debian/changelog`, and `packaging/rpm/dns-update.spec`
  aligned before you cut a release tag.

## Dependabot Updates

The `Dependabot Auto-Merge` workflow merges a Dependabot pull request after the
required checks pass. It uses the token of the job, so it needs no stored key.
A merge with that token starts no push workflow. Thus the last job starts each
workflow that a push to `main` starts. It starts `Build Binaries` and `zizmor`
only for their own paths. A test compares the lists.

That token cannot merge a change to a workflow file. Thus most action pins are
in `.github/actions`. These pins stay in the workflow files, and a maintainer
merges their updates:

- `ossf/scorecard-action`, `actions/checkout`, `actions/upload-artifact`, and
  `github/codeql-action`. The Scorecard service accepts results only from a job
  that uses these actions directly.
- `actions/attest`, `actions/attest-build-provenance`, and
  `anchore/sbom-action`. They make the release attestations.

Dependabot puts these pins in the `workflow-files` group. Thus they do not
delay the other updates.

## Review Flow

- Ask contributors to open one pull request per logical change.
- Prefer short-lived topic branches such as `feat/...`, `fix/...`, `docs/...`,
  `chore/...`, or `security/...`.
- Use squash merge so the pull request title becomes the final commit subject.
- Cut release tags from `main` only.

## Ownership

The wildcard rule in `.github/CODEOWNERS` assigns every repository path to
`@omkhar`. This rule includes these security-sensitive paths:

- `.github/`
- `internal/config/`
- `internal/provider/`
- `internal/securefile/`
- `internal/httpclient/`

Update `.github/CODEOWNERS` when the maintainer set changes.
