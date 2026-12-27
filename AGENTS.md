# Agents Rules for dotactions/go

Opinionated composite actions and a reusable CI workflow for Go modules, consumed by other repositories. Every change here ships to every consumer, so correctness and pinning discipline outrank convenience.

## CRITICAL INSTRUCTIONS

1. **The Ponytail Workflow (Default Execution Mode)**:
    - Climb the senior dev ladder: YAGNI -> Reuse -> Stdlib -> Platform -> Deps -> Simplicity -> Minimal Diff.
    - Deletion over addition. Boring over clever.
    - Mark intentional simplifications with `ponytail:` comments (`# ponytail:` in YAML/shell/PowerShell, `// ponytail:` in TypeScript) naming the known ceiling and upgrade path.
    - Non-trivial logic must leave behind at least one runnable check (see [Testing](#testing)).

2. **Commit Policy**:
    - AI assistants are strictly prohibited from generating, suggesting, or running git commits, pushes, tags, or releases under any circumstance. Commits and releases are human-only.

3. **Plan Execution Policy**:
    - **Never** proceed to code changes or implementation commands directly from a plan unless the human developer explicitly replies with direct authorization (e.g., "go ahead", "approved", "execute").
    - A plan is strictly for review. Keep your hands off the files until permission is explicitly given.

4. **Comments & Standards**:
    - Strictly NO inline comments explaining syntax or obvious actions. Comments explain _why_ (constraints, GitHub quirks, security reasons), never _what_.
    - Ceiling of 300 lines per file (excluding `README.md`, lockfiles, fixtures and `dist/`). Always ask before performing major file splits or autonomous refactoring.

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| `setup/action.yml` | Go install from `go.mod`, module and build cache |
| `lint/action.yml` | golangci-lint (formatting via the config's `formatters`) |
| `test/action.yml` | gotestsum, JUnit, repo-relative coverage profile without generated files |
| `.github/workflows/ci.yml` | Public reusable workflow (`workflow_call`) wiring the actions |
| `.github/workflows/govulncheck.yml` | Public reusable workflow: govulncheck → SARIF → `dotactions/sarif-reporter`. Third-party pins only; no `@main` self-references |
| `.github/workflows/release.yml` | Public reusable workflow: GoReleaser on a tag. Self-references `setup@main`, rewritten on release |
| `.github/workflows/internal-test.yml` | Tests the actions via `uses: ./<action>` against `tests/fixtures/` and `tests/unformatted/` |
| `.github/workflows/internal-*.yml` | Thin callers of `dotactions/tooling` (see [Shared CI](#shared-ci-dotactionstooling)) |
| `tests/fixtures/` | Minimal Go module with exactly 50% coverage. `generated.go` is untested and must not count; `calc.go` holds the generated marker in a string and must count |
| `tests/release/` | Minimal module for a GoReleaser snapshot build; main package lives in `cmd/fixture` so a missed config lookup fails the build |
| `tests/unformatted/` | Deliberately non-gofmt file; do not format it |
| `renovate.json` | Renovate, only for tool versions marked `# renovate:`; Dependabot keeps the `uses:` SHAs |

## Pinning & References

- Every third-party `uses:` is pinned to a full commit SHA with a version comment: `uses: owner/repo@<40-char-sha> # vX.Y.Z`. Resolve SHAs with `git ls-remote --tags`; never guess or invent one. If you cannot resolve it, stop and ask.
- Another `dotactions` repo is pinned the same way, to the commit of its **release tag** (`git ls-remote https://github.com/dotactions/<repo> 'refs/tags/vX.Y.Z^{}'`), never to a `main` SHA: only release commits have their own `@main` self-references rewritten. `internal-check-refs.yml` fails on anything else.
- A tool version hardcoded as a string (e.g. an input default or `go run <module>@vX.Y.Z`) gets a `# renovate: datasource=<go|github-releases> depName=<module or owner/repo>` comment on the line above, so Renovate bumps it.
- References to this repo's own actions **must** be `dotactions/go/<path>@main` with the comment `# @main is rewritten to the exact release tag by internal-release.yml`. Never write a tag or SHA for a self-reference.
- Composite actions cannot reference sibling actions by relative path. Inside a reusable workflow, `./` points at the **caller's** repo. Never "fix" this with a checkout of `dotactions/go` at a branch.

## Shared CI (`dotactions/tooling`)

- `internal-release.yml`, `internal-check-refs.yml`, `internal-actionlint.yml` are thin callers of `dotactions/tooling/.github/workflows/*.yml`. They only hold `on:`/`paths:`, `permissions:` and `with:`. Logic changes go to `tooling`, not here.
- Callers never declare `concurrency:`; the called workflow does, and an identical group in caller and callee deadlocks.

## Inputs, Scripts & Security

- Never interpolate `${{ }}` directly into `run:`. Pass values through `env:` and reference `"$VAR"`.
- Logic longer than a few lines goes into `<action>/scripts/*.sh` (bash, `set -euo pipefail`) or `*.ps1`, not inline YAML. Scripts must pass ShellCheck / PSScriptAnalyzer.
- Validate inputs early and fail with `::error::` messages naming the allowed values.
- Workflows declare `permissions: contents: read` at the top level and widen per job only where required.
- Input defaults must not duplicate data that lives elsewhere (Go version from the consumer's `go.mod`).

## Public API & Versioning

- Inputs, outputs, input defaults and reusable-workflow `with:`/`secrets:` are public API. Renaming, removing or changing the default of any of them is a **breaking change**: flag it explicitly in your response so the human can bump the minor version (during `0.x`).
- Every public input/output change must be reflected in `README.md` (tables + usage examples).
- Releases are cut only by the human via the `Release` workflow (`internal-release.yml`). Never create or move tags.

## Testing

- Composite actions are tested via `uses: ./<action>` in `internal-test.yml`, with assertions on outputs and produced files. Add or extend a test for every behavioural change.
- No scripts exist yet. The first `<action>/scripts/*` file also brings in the `.tooling` submodule (`tests/lib.sh` harness for `tests/<name>.test.sh`) and the `internal-lint.yml` / `internal-test-scripts.yml` callers, copied from `dotactions/flutter`.
- Each `internal-*` workflow has a `paths:` filter. When adding files that a workflow should cover, update its filter.
- Local checks before finishing (run whichever apply):
    - `shellcheck <changed .sh files>`
    - `bash tests/*.test.sh`
    - `docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12` for workflow changes
- Report honestly which checks ran and which could not (e.g. multi-OS builds only run in CI).
