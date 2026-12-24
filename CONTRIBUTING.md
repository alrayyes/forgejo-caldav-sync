# Contributing

## Toolchain

- Go 1.27+
- Docker, for building the image and for every lint and Go hook: `scripts/hook-tool.sh`
  runs golangci-lint, `go` and hadolint from the images `.github/golangci-lint`,
  `.github/golang` and `.github/hadolint` pin, so no host Go toolchain is needed
- [goreleaser](https://goreleaser.com/) 2.x, for building the binary and
  the Docker image the same way the release pipeline does
- [Bun](https://bun.sh) 1.3.14, for the documentation tooling (Biome,
  markdownlint, commitlint) — nothing here is a JavaScript project

```sh
go mod download
bun install
bun run prepare # installs the git hooks (lefthook)
```

## Building

```sh
go build ./cmd/forgejo-caldav-sync   # for local testing — not what ships
goreleaser build --single-target --snapshot --clean
```

The Docker image isn't built with a plain `docker build .` anymore —
goreleaser cross-compiles the binary first and the Dockerfile only
`COPY`s it in, so building the image the same way the release does needs
goreleaser too:

```sh
goreleaser release --snapshot --clean --skip=publish
```

That builds every release target (Linux and macOS, amd64 and arm64) and
both Docker image platforms, without pushing anything.

## Testing

```sh
go test ./...                                            # no external services needed
go test -race -coverprofile=coverage.out ./... && go tool cover -html=coverage.out
```

Every adapter (`internal/forgejo`, `internal/caldav`) is tested against an
`httptest` server standing in for the real thing, not a live Forgejo or
Baïkal instance — the mapping/orchestration logic in `internal/sync` is
tested without HTTP at all, against fakes implementing its two interfaces.

## Linting

```sh
./scripts/hook-tool.sh golangci-lint golangci-lint run ./...
./scripts/hook-tool.sh golangci-lint golangci-lint fmt ./...   # gofumpt + goimports
./scripts/hook-tool.sh go go mod tidy -diff
./scripts/hook-tool.sh hadolint hadolint - < Dockerfile
goreleaser check
bun run format:check      # biome, markdown and yaml
bun run lint:md           # markdownlint
bun run lint:api          # redocly, against api/openapi.yaml
```

CI runs exactly these commands — see `.github/workflows/ci.yml`. The git
hooks in `lefthook.yml` run the fast subset on commit and the rest on push,
so a red pipeline should never be a surprise.

The audits are not in the hooks: a hook can't compare a branch with its base,
so it would fail on advisories already on `main` and push people to bypass it.
CI owns them. Its `govulncheck` and `bun-audit` jobs fail a pull request only
for advisories it adds over its base. To run them by hand, which lists
everything:

```sh
go run golang.org/x/vuln/cmd/govulncheck@v1.8.0 ./...
bun run audit   # bun audit, against the pinned dev-tooling deps
```

What is already on `main` is tracked by `advisory-scan.yml`, which keeps one
open `Dependency advisories` issue and closes it when the audits are clean.
Nothing is ignored.

## Dead code

[`deadcode`](https://pkg.go.dev/golang.org/x/tools/cmd/deadcode) reports
functions no `main` can reach, exported or not. Tests don't count as callers.
It's pinned as a tool in `go.mod` and is report-only: CI runs
`scripts/deadcode-report`, which prints what's new and passes either way. It
runs once for each of linux and darwin, and reports a function only if it's dead
in all of them.

```sh
./scripts/hook-tool.sh go sh scripts/deadcode-report        # what's new, report-only
./scripts/hook-tool.sh go sh scripts/test-deadcode-report   # the report's own cases
```

`.deadcode-allow` lists the findings to keep quiet about, one `<package>
<function>` per line. Rewrite it with `./scripts/hook-tool.sh go sh
scripts/deadcode-report --list`, redirected into the file.

## How it fits together

`internal/sync` is the domain: `Issue`/`Todo` types, the mapping between
them, assignee filtering, and orchestration (`Reconcile`, `HandleIssueEvent`)
against two narrow interfaces — `IssueSource` and `CalendarSink`. It knows
nothing about HTTP or wire formats, and its tests use fakes, not real
servers.

`internal/forgejo` and `internal/caldav` adapt those interfaces to the real
Forgejo API and a real CalDAV server, respectively. `internal/api` is the
inbound HTTP adapter — it decodes a webhook delivery and calls into
`internal/sync`, same as `cmd/forgejo-caldav-sync/serve.go`'s reconciliation
loop does on the outbound side. Nothing in `internal/sync` imports any of
the other three; that's what makes it testable without a Forgejo or CalDAV
instance up.

`internal/config` is just the `Config` struct and its `Validate()` — no
cobra or viper import, so it stays framework-free and trivially testable.
Resolving that struct from flags, environment and a config file is
`cmd/forgejo-caldav-sync`'s job, since that layering is inherently tied to
the command-line surface: `root.go` builds the flag set and viper wiring
(`resolveConfig`), `serve.go` is the composition root for the default
command, `init.go` writes a starter config file, and `healthcheck.go` is
the hidden subcommand the Dockerfile's `HEALTHCHECK` calls.

## The contract

`api/openapi.yaml` describes the two HTTP endpoints and is handwritten, not
generated from the handlers. `redocly lint` checks the document is valid
OpenAPI; nothing yet checks the handler still matches it.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/):
`type(scope): description`, types `feat`/`fix`/`docs`/`style`/`refactor`/
`perf`/`test`/`build`/`ci`/`chore`/`revert`. Subject under 50 characters,
lowercase, no trailing full stop. commitlint enforces the shape at
commit-msg and again in CI; the length and case rules are tighter than what
it checks, so hold to them anyway.

## Branching, review, and release

Every change goes through a pull request — nothing is pushed straight to
`main`.

The pull request **title** has to be a valid Conventional Commit too —
commitlint checks it against the base commit range in CI. A squash merge
defaults its commit message to the pull request title, so this is the only
check standing between a badly titled pull request and a bad message on
`main`.

Once a pull request's checks are green, squash-merge it and delete the
branch. [release-please](https://github.com/googleapis/release-please)
reads the Conventional Commits on `main` and keeps a release pull request
open with the next version and `CHANGELOG.md` entry; merging that pull
request (auto-merged the moment its own checks pass) tags the release and
creates the GitHub release. That tag then drives
[goreleaser](https://goreleaser.com/), which cross-compiles the binary for
Linux and macOS (amd64 and arm64), and builds and pushes a multi-arch
Docker image to `ghcr.io/alrayyes/forgejo-caldav-sync`, tagged with both
the version and `latest`. Nobody picks a version by hand.
