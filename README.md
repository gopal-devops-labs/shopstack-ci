# shopstack-ci

[![self-check](https://github.com/gopal-devops-labs/shopstack-ci/actions/workflows/self-check.yml/badge.svg?branch=main)](https://github.com/gopal-devops-labs/shopstack-ci/actions/workflows/self-check.yml?query=branch%3Amain)

Shared GitHub Actions workflows for the ShopStack services: checks, image build, scan, SBOM, keyless signing and releases. The service repos call these workflows instead of copying steps, so a pipeline change is made once and reviewed once. It's the GitHub Actions equivalent of a Jenkins shared library or GitLab CI templates.

> **About this project.** Part of the ShopStack DevOps lab by Gopal Sudarsanam, built with AI pair programming (Claude Code).

## Workflows

| Workflow | What it does | Permissions it needs from the caller |
| --- | --- | --- |
| [`python-checks.yml`](.github/workflows/python-checks.yml) | `make setup`, `make lint`, pip-audit on `requirements.txt`, pytest on SQLite and (optionally) PostgreSQL 17, optional `make contract-check` | `contents: read` |
| [`openapi-breaking.yml`](.github/workflows/openapi-breaking.yml) | On pull requests: oasdiff compares `contract/openapi.json` with the base branch; a breaking change fails unless the major version in `pyproject.toml` was raised | `contents: read` |
| [`repo-hygiene.yml`](.github/workflows/repo-hygiene.yml) | gitleaks on the full history, actionlint (with ShellCheck on `run:` steps), ShellCheck on the scripts you list | `contents: read` |
| [`container-image.yml`](.github/workflows/container-image.yml) | hadolint, build once (Buildx, GitHub Actions cache; the `runtime` stage is always rebuilt so its OS security updates are current), Trivy (fixable HIGH/CRITICAL fail; fixable findings of every severity uploaded to GitHub code scanning, the full report kept as an artifact), optional smoke script; with `push: true`: push to GHCR, SBOM (Syft, SPDX), keyless cosign signature and SBOM attestation, then verify both | `contents: read`, `packages: write`, `id-token: write`, `security-events: write` |
| [`helm-chart.yml`](.github/workflows/helm-chart.yml) | `helm lint --strict` and `helm template` (hooks and tests included) once per `ci/*values.yaml` file, kubeconform (strict; custom resources from a pinned CRDs catalog), Trivy misconfiguration scan of the rendered output (MEDIUM and above fail, accepted findings in `chart/.trivyignore`); on pull requests a changed chart must raise its version; with `publish: true`: push to `oci://ghcr.io/<owner>/charts` if that version is new, keyless cosign signature, then verify | `contents: read`, `packages: write`, `id-token: write` |
| [`release-check.yml`](.github/workflows/release-check.yml) | The tag `vX.Y.Z` must match `pyproject.toml` and have a CHANGELOG section | `contents: read` |
| [`github-release.yml`](.github/workflows/github-release.yml) | GitHub Release with the CHANGELOG section as notes and the SBOM attached | `contents: write` |

Every third-party action is pinned to a full commit SHA (version in a comment, kept current by Dependabot). Downloaded tools (gitleaks, actionlint, oasdiff, Helm, kubeconform) are pinned versions with SHA-256 checksums checked before use.

## Using it

```yaml
# .github/workflows/ci.yml in a service repo
jobs:
  checks:
    uses: gopal-devops-labs/shopstack-ci/.github/workflows/python-checks.yml@v1
    with:
      postgres: true
  image:
    needs: checks
    permissions:
      contents: read
      packages: write
      id-token: write
      security-events: write
    uses: gopal-devops-labs/shopstack-ci/.github/workflows/container-image.yml@v1
    with:
      image-name: shopstack-api
      push: ${{ github.event_name == 'push' }}
  chart:
    needs: checks
    permissions:
      contents: read
      packages: write
      id-token: write
    uses: gopal-devops-labs/shopstack-ci/.github/workflows/helm-chart.yml@v1
    with:
      publish: ${{ github.event_name == 'push' }}
```

Pin `@v1`. A change that breaks an input or output gets a new major tag (`v2`); `v1` keeps working.

## Image tags

| Trigger | Tags | Notes |
| --- | --- | --- |
| Push to `main` | `sha-<7>` | `/version` shows `X.Y.Z+sha.<7>`: a build, not a release |
| Tag `vX.Y.Z` | `X.Y.Z`, `X.Y`, `sha-<7>` | One digest for all three |

There is no `latest` tag. Deployments name an exact version, so a rollback is a change back to the previous version.

## Verifying an image

The signature's identity is **this repository's `container-image.yml`**, not the service repository. Only the shared image job can produce a trusted signature.

```bash
IMAGE=ghcr.io/gopal-devops-labs/shopstack-api
DIGEST=$(docker buildx imagetools inspect $IMAGE:1.1.0 --format '{{json .Manifest.Digest}}' | tr -d '"')
IDENTITY='^https://github.com/gopal-devops-labs/shopstack-ci/\.github/workflows/container-image\.yml@'
ISSUER=https://token.actions.githubusercontent.com

cosign verify $IMAGE@$DIGEST --certificate-identity-regexp "$IDENTITY" --certificate-oidc-issuer $ISSUER
cosign verify-attestation $IMAGE@$DIGEST --type spdxjson \
  --certificate-identity-regexp "$IDENTITY" --certificate-oidc-issuer $ISSUER \
  | jq -r '.payload' | base64 -d | jq '.predicate.packages | length'   # packages in the SBOM
```

## Verifying a chart

Charts are OCI artifacts at `oci://ghcr.io/gopal-devops-labs/charts/<service>`. A version is published once, from `main`, and never overwritten. The signature's identity is this repository's `helm-chart.yml`.

```bash
CHART=ghcr.io/gopal-devops-labs/charts/shopstack-api
DIGEST=$(helm show chart oci://$CHART --version 0.1.0 2>&1 >/dev/null | sed -n 's/^Digest: //p')
cosign verify $CHART@$DIGEST \
  --certificate-identity-regexp '^https://github.com/gopal-devops-labs/shopstack-ci/\.github/workflows/helm-chart\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## License

[MIT](LICENSE)
