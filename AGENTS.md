# AGENTS.md

Guidelines for coding agents working on `gitfresh`.

## Project Overview

`gitfresh` is a Go (`1.22.1`) developer experience tool that keeps local Git repositories up to date by receiving GitHub `push` webhooks over an ngrok tunnel and running `git pull` locally.

It ships two binaries built from a shared root package:
- `cmd/cli` → `gitfresh` (CLI for config, workspace scanning, webhook creation, and agent lifecycle)
- `cmd/api` → `gitfreshd` (background daemon running the ngrok tunnel and local status HTTP server)

## Repository Layout

```text
.
├── config.go          # Shared runtime constants (~/.gitfresh paths, host, provider)
├── interfaces.go      # Core abstractions (AppLogger, HttpClienter)
├── models.go          # Domain and webhook API structs
├── services.go        # Business logic (*Svc structs & constructors)
├── storage.go         # FlatFiler interface & FlatFile JSON/text persistence
├── os.go              # OS interfaces (OSRunner, OSPather, OSDirer, OSCommander, OSDirCommand) & AppOS
├── logger.go          # Log file helper (NewLogFile -> ~/.gitfresh/*-log.json)
├── services_test.go   # Unit tests with manual mocks (table-driven)
├── cmd/
│   ├── api/           # gitfreshd daemon (main.go, api.go)
│   └── cli/           # gitfresh CLI (main.go, cmds.go, provider.go, prompts.go, renders.go, it_test.go)
├── Makefile           # build, test, vet, release targets
└── .goreleaser.yaml   # Cross-platform build & release config (CGO_ENABLED=0)
```

## Architectural Patterns

- **Business logic lives in `package gitfresh`**: implement features as `*Svc` structs with `New*Svc(...)` constructors in root files, not inside `cmd/*`.
- **Manual dependency injection**: wire services in `ServiceProvider` (`cmd/cli/provider.go` and `cmd/api/api.go`). Do not introduce a DI container.
- **Interface boundaries**: keep external interactions (HTTP, filesystem, OS/exec, logging) behind the existing interfaces (`AppLogger`, `HttpClienter`, `FlatFiler`, `OSCommander`, `OSDirCommand`).
- **Structured logging**: use `log/slog` with JSON output written via `NewLogFile`.
- **Manual mocks**: unit tests in `services_test.go` use small struct mocks with function fields (`MockFlatFile`, `MockAppOS`, `MockClient`). Do not add mocking frameworks.

## Dependencies

Direct dependencies in `go.mod`:
- `github.com/leaanthony/clir` — CLI subcommands and flags
- `golang.ngrok.com/ngrok` — internet tunnel and GitHub webhook verification
- `github.com/joho/godotenv` — `.env` loading in `cmd/cli/it_test.go`
- `github.com/google/go-cmp` — assertions in unit tests

Prefer the Go standard library before adding new dependencies.

## Runtime Contracts

- State directory: `~/.gitfresh/` (constants in `config.go`):
  - `config.json` — `AppConfig` (tokens, tunnel domain, workdir, webhook secret)
  - `repositories.json` — tracked `[]GitRepository`
  - `agent.txt` — PID of the running `gitfreshd` process
  - `agent-log.json`, `cli-log.json` — JSON logs
- Local status API: `GET http://127.0.0.1:9191` returns `{"api_version":"...","tunnel_domain":"..."}`.
- Dev mode: `cmd/cli` sets `gitfresh.DevMode` from `-ldflags "-X 'main.devMode=On'"`. When `Off`, `StartAgent()` looks up `gitfreshd` in `PATH`; when `On`, it runs `./api`.

## Commands & Verification

Safe unit checks (run these by default):
```bash
go vet ./...
go test -v ./...
go build ./cmd/cli
go build ./cmd/api
```

Release snapshot build (requires `goreleaser`):
```bash
make build
```

**Warning — Integration tests**:
`cmd/cli/it_test.go` is gated behind the `integration` build tag (`//go:build integration`). Running it (`make test-integration` or `go test -tags=integration -v ./cmd/cli`):
1. Requires real credentials in `cmd/cli/.env` (see `cmd/cli/.env.example`: `TEST_TUNNEL_TOKEN`, `TEST_GIT_SERVER_TOKEN`, `TEST_TUNNEL_DOMAIN`, `TEST_GIT_WORKDIR`).
2. Compiles local binaries `cmd/cli/cli` and `cmd/cli/api`.
3. **Deletes `~/.gitfresh`** during cleanup.

## Constraints

- Keep `CGO_ENABLED=0` and cross-platform compatibility (`linux`, `darwin`, `windows`).
- Do not rename constants/files in `config.go` without a migration plan; they are the contract between `gitfresh` and `gitfreshd`.
- Do not commit secrets (`cmd/cli/.env`, `~/.gitfresh/config.json`).

## Known Gotchas (Do Not Replicate)

- `cmd/api/api.go`: `webhook.Commit[:7]` slices without a length check.
- `os.go`: `AppOS.StartProgram(path, args...)` does not pass `args` to `exec.Command(path)`.
- Some code paths mix `println`/`fmt.Println` with `slog` and swallow errors.
