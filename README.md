# templates-ci

Using [Renovate](https://docs.renovatebot.com/) in my projects brought a lot of repetitive pull requests, since the CI workflows were all set up the same way.

`templates-ci` keeps those workflows in one place as reusable templates, so there is less to maintain and one place to look when something breaks.

## Why `main`

Calling the templates by a version tag would just move the problem: Renovate would open pull requests to bump the `templates-ci` reference instead. So projects call the templates with `@main`.

The trade-off is that a broken template breaks every project at once. To catch that early, every change here is checked with [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://github.com/zizmorcore/zizmor) before it reaches `main`.

## Templates

- `go-feat_ci_push.yml`: tidy check, lint, format check, unit tests
- `go-sast.yml`: CodeQL and govulncheck
- `go-dev_binary_publish.yml` / `go-binary_publish.yml`: dev / release binaries
- `docker-docker_dev.yml` / `docker-docker_publish.yml`: dev / release images for `linux/amd64` and `linux/arm64`, with SBOM and provenance on release
- `helm-feat_cd_push.yml`: Helm lint and template

## Usage

```yaml
jobs:
  ci:
    uses: ghdrope/templates-ci/.github/workflows/go-feat_ci_push.yml@main
```

The templates call `make` targets, so the project needs them in its Makefile: `lint`, `format-check`, `test-unit`, `check-vulnerability`, `build` (or `build-all` for multi-component projects), and `helm-lint` / `helm-template` for Helm charts.

## Shared Makefile

[`make/go.mk`](make/go.mk) has all those targets, so the Go projects share one Makefile instead of keeping copies that drift apart.

Each project keeps a committed copy at `.make/go.mk`, and a short Makefile with its own settings:

```makefile
PROJECT_NAME := court
MIN_COVERAGE := 45.0
COMPONENTS := officer court   # builds cmd/officer and cmd/court; leave out for a single binary
HELM_CHART := charts          # adds helm-lint and helm-template

include .make/go.mk
```

The copy is committed rather than downloaded on every run, so `make` works offline, builds are reproducible, and an update to `go.mk` reaches a project only through a reviewed commit. Like the workflows, it follows `main`, so there are no tags to bump. To update a project:

```bash
make update-go-mk                         # copy go.mk from main
make update-go-mk GO_MK_VERSION=<ref>     # or from a branch, tag or commit
```

It also updates the project's `.golangci.yml` from [`make/golangci.yml`](make/golangci.yml), the lint configuration shared by all projects. The first line of each copy records the commit it came from. Review the diff and commit both files. `make help` lists the targets.

## Shared lint config

golangci-lint only reads a local file, so each project keeps a copy of [`make/golangci.yml`](make/golangci.yml) at `.golangci.yml`, updated by `make update-go-mk`. On top of the standard linters (`errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`), it enables:

| Linter | What it catches |
| --- | --- |
| `gosec` | Security issues: credentials in code, weak file permissions, HTTP servers without timeouts, unchecked paths and URLs |
| `errorlint` | Errors compared with `==` or type assertions, which break on wrapped errors |
| `gocritic` | Bugs the standard set misses, such as `os.Exit` skipping deferred calls |
| `bodyclose` | HTTP response bodies that are never closed |
| `noctx` | HTTP requests and commands without a context, which can't be cancelled |
| `unparam` | Parameters and results that are always the same value |
| `revive` | Go naming and style conventions |
| `misspell` | Misspelled English words in comments and strings |
| `unconvert` | Unnecessary type conversions |
| `nolintlint` | `//nolint` directives that don't name the linter or give a reason |

Left out on purpose: revive's `unused-parameter` (cobra, HTTP and MQTT callbacks have a fixed signature) and its stutter check (`incident.IncidentReport` is fine), and `gosec`, `noctx` and `unparam` in tests. Formatting is checked with `gofmt` and `goimports`.

For a one-off exception, use `//nolint:<linter> // <reason>` on that line: the reason is required.

## Shared Renovate preset

[`renovate/go.json`](renovate/go.json) has the Renovate settings of the Go projects: the package groups, the reviewers and labels, the Helm `appVersion` and Docker Hub image managers, and the packages Renovate must not update. Renovate reads it from this repository on every run, so a change reaches every project without a commit in each one. A project only sets its base branch:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>ghdrope/templates-ci//renovate/go"],
  "baseBranchPatterns": ["development"]
}
```

The tool versions in `make/go.mk` (e.g. `GOVULNCHECK_VERSION`) have a `# renovate:` comment, so Renovate updates them here and the projects get them with the next `make update-go-mk`.

Examples:

- Single component: [wis2-ingest](https://github.com/ghdrope/wis2-ingest/tree/1.5.8/.github/workflows)
- Multi component: [court](https://github.com/ghdrope/court/tree/0.0.16/.github/workflows)
