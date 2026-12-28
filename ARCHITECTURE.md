# Architecture

Overview of `gocover-cobertura`'s CLI and conversion pipeline. For installation and usage examples, see [README.md](README.md).

## CLI Layer (`main.go`, `cli.go`)

- Parses flags via [Kong](https://github.com/alecthomas/kong): `-f/--file`, `-p/--pattern`, and `-o/--output`.
- When `--pattern` is provided, recursive `**` globbing walks matching files and streams them sequentially through an `io.Pipe` goroutine so multiple coverage profiles do not have to be buffered entirely in memory.
- Errors are wrapped with sentinel errors (`ErrNoMatches`, `ErrConversionFailed`, `ErrOpenFile`, etc.) for clear caller handling.

## Conversion Engine (`pkg/cobertura`)

- Parses Go `go test -coverprofile` statement blocks from an `io.Reader`.
- Resolves source packages/files and writes Cobertura-compatible XML to an `io.Writer`.

## Package Layout

- `main.go`, `cli.go` — Entry point, Kong grammar, file/glob streaming.
- `pkg/cobertura/` — Coverage profile parser and Cobertura XML emitter.
- `pkg/errs/` — Error wrapping helpers.
- `internal/` — Internal helpers used by the converter and CLI.
