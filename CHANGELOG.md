# Changelog

All notable changes to shopstack-ci. Callers pin a major tag (`v1`); breaking changes to an input or output get a new major tag.

## [1.0.1] - 2026-12-15

### Fixed
- `container-image.yml`: the job name lists "smoke" only when a smoke script is given.

## [1.0.0] - 2026-12-15

### Added
- `python-checks.yml`, `openapi-breaking.yml`, `repo-hygiene.yml`, `container-image.yml`, `release-check.yml` and `github-release.yml` (milestone 3 of the ShopStack lab).
- `self-check.yml`: actionlint and gitleaks on this repository. Dependabot for the pinned actions.
