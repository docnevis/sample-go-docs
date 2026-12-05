# Development guide

Project layout, Make targets and testing workflow for contributors.

## Project layout

The command-line program is in `cmd/notes`. `make build` compiles that package into the `bin/notes` binary. `make run` builds the binary and then starts it with `-data notes.json`, which points it at a `notes.json` file in the current directory.

The supporting code is split into three packages under `internal/`: `internal/api`, `internal/notes` and `internal/store`. Because they sit under `internal/`, Go only lets code inside this module import them. They are not part of a public API.

`make clean` removes the `bin` directory and everything built into it.

## Make targets

<!-- docnevis:begin id=development-make-target -->
| Target | Command | Depends on |
| --- | --- | --- |
| `all` | none | vet test build |
| `build` | go build -o $(BINARY) $(PACKAGE) | none |
| `clean` | rm -rf bin | none |
| `cover` | mkdir -p bin<br>go test -coverprofile=bin/coverage.out ./...<br>go tool cover -func=bin/coverage.out | none |
| `fmt` | gofmt -w . | none |
| `race` | go test -race ./... | none |
| `run` | ./$(BINARY) -data notes.json | build |
| `test` | go test ./... | none |
| `vet` | go vet ./... | none |
<!-- docnevis:end -->

## Testing and checks

Run these checks before you submit a change:

- `make fmt` runs `gofmt -w .`, which reformats every Go file in the repository in place.
- `make vet` runs `go vet ./...` to catch suspicious code.
- `make test` runs `go test ./...`, which covers the unit tests in every package: `cmd/notes`, `internal/api`, `internal/notes` and `internal/store`.
- `make race` runs the same tests with the race detector turned on (`go test -race ./...`). Use it whenever a change involves concurrent code.

The default target, `make all`, runs `vet`, then `test`, then `build`. One command checks the code, tests it and builds the binary. It does not run `fmt` or `race`, so run those yourself.
