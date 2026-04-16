# gh-actions-shared

Shared GitHub Actions building blocks for Python projects. This repository
publishes two reusable CI primitives:

- **`setup-project` composite action** — installs uv, installs Python, and
  syncs dependencies via a locked `uv.lock`. Runs inside the caller's job so
  the installed environment is available to subsequent steps.

- **`release-build` reusable workflow** — checks out, builds an sdist and
  wheel with `uv build`, validates distributions with `twine check`, and
  uploads the result as a workflow artifact. Runs as an isolated job in its
  own runner.

## Consuming the composite action

Pin to a specific commit SHA. The tag comment is what dependency-update tools
use to propose upgrades.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<checkout-sha>  # v6.0.2

      - uses: bioticpenguins/gh-actions-shared/.github/actions/setup-project@<sha>  # v1.0.0
        with:
          python-version: "3.13"
          # project-path: "."        # optional; defaults to repo root
          # enable-cache: "true"     # optional; enabled by default

      - run: uv run pytest
```

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `python-version` | yes | — | Python version to install (e.g. `"3.13"`) |
| `project-path` | no | `"."` | Directory containing `pyproject.toml` and `uv.lock` |
| `enable-cache` | no | `"true"` | Enable uv's built-in dependency cache |

## Consuming the reusable workflow

```yaml
jobs:
  release:
    uses: bioticpenguins/gh-actions-shared/.github/workflows/release-build.yml@<sha>  # v1.0.0
    with:
      python-version: "3.13"
      # project-path: "."      # optional; defaults to repo root
      # artifact-name: "dist"  # optional; name of the uploaded artifact
    secrets:
      pypi-token: ${{ secrets.PYPI_TOKEN }}
```

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `python-version` | yes | — | Python version to build with |
| `project-path` | no | `"."` | Directory containing `pyproject.toml` |
| `artifact-name` | no | `"dist"` | Name for the uploaded artifact |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `pypi-token` | no | PyPI token for publish steps in the caller |

### Outputs

| Output | Description |
|---|---|
| `artifact-name` | Echoes back the artifact name for use in downstream jobs |

## Versioning

Releases are tagged as exact versions (`v1.0.0`, `v1.1.0`, …). There are no
floating major-version tags (`v1`). Consumers should SHA-pin and use a
dependency-update tool (Dependabot or Renovate) to adopt new releases.

To find the commit SHA for a tag:

```bash
gh api repos/bioticpenguins/gh-actions-shared/commits/v1.0.0 --jq '.sha'
```

## Dogfood test

Every pull request runs `.github/workflows/test.yml`, which exercises both
artifacts against the `fixture/` Python project in this repository:

- `test-composite` — matrix across Python 3.13 and 3.14, installs via the
  composite action and runs `pytest`
- `test-reusable` — calls `release-build` end-to-end; the `dogfood-dist`
  artifact appears in the run's Artifacts panel on success

Both jobs must be green before any release is tagged.
