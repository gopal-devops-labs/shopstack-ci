# Changelog

All notable changes to shopstack-ci. Callers pin a major tag (`v1`); breaking changes to an input or output get a new major tag.

## [1.3.0] - 2026-12-21

### Added
- `container-image.yml`: Trivy findings that have a fix (every severity) are uploaded to GitHub code scanning, category `trivy-image-<image-name>`. Findings without a fix stay in the full report artifact. The gate is unchanged.

### Changed
- `container-image.yml` now needs `security-events: write` from the calling job. A caller that doesn't grant it fails to start, so this would normally be a major version; it stays in `v1` because both callers (shopstack-api, shopstack-web) granted it before the tag moved.

## [1.2.0] - 2026-12-17

### Added
- `helm-chart.yml`: every values file matching `ci-values` (now a glob, default `ci/*values.yaml`) is linted and rendered, so a chart's optional modes are checked too. Charts with only `ci/ci-values.yaml` behave as before.
- `helm-chart.yml`: kubeconform validates custom resources (for example Argo Rollouts) against the datreeio CRDs catalog, pinned by commit.

## [1.1.4] - 2026-12-17

### Changed
- Workflow comments state each step's purpose directly. No change to inputs, outputs or behavior.

## [1.1.3] - 2026-12-16

### Fixed
- `helm-chart.yml`: when `helm push` fails, the job prints Helm's error instead of failing silently.

## [1.1.2] - 2026-12-16

### Fixed
- `helm-chart.yml`: the chart version check now checks out the full history and fails closed if the base branch is missing. Before, a shallow checkout let a changed chart without a version bump pass.

## [1.1.1] - 2026-12-16

### Changed
- `container-image.yml`: the runtime stage is always rebuilt without the build cache (new input `fresh-stage`, default `runtime`), so OS security updates are never served from a stale cached layer.

## [1.1.0] - 2026-12-16

### Added
- `helm-chart.yml`: lint, render with the CI values, schema validation (kubeconform), Trivy misconfiguration gate, a check that a changed chart raises its version, and on `main` publishing to GHCR as an OCI artifact signed with cosign (keyless). A published version is never overwritten.

## [1.0.1] - 2026-12-15

### Fixed
- `container-image.yml`: the job name lists "smoke" only when a smoke script is given.

## [1.0.0] - 2026-12-15

### Added
- `python-checks.yml`, `openapi-breaking.yml`, `repo-hygiene.yml`, `container-image.yml`, `release-check.yml` and `github-release.yml`.
- `self-check.yml`: actionlint and gitleaks on this repository. Dependabot for the pinned actions.
