# gocover-cobertura

Convert Go coverage profiles (`go test -coverprofile`) into [Cobertura](http://cobertura.sourceforge.net/) XML for CI tools such as GitHub Actions, GitLab CI, and Jenkins.

[![Build Status](https://github.com/BlackbirdWorks/gocover-cobertura/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackbirdWorks/gocover-cobertura/actions/workflows/ci.yml)
[![Codecov](https://codecov.io/gh/BlackbirdWorks/gocover-cobertura/branch/main/graph/badge.svg)](https://codecov.io/gh/BlackbirdWorks/gocover-cobertura)
[![CodeFactor](https://www.codefactor.io/repository/github/blackbirdworks/gocover-cobertura/badge)](https://www.codefactor.io/repository/github/blackbirdworks/gocover-cobertura)
[![Go Reference](https://pkg.go.dev/badge/github.com/blackbirdworks/gocover-cobertura.svg)](https://pkg.go.dev/github.com/blackbirdworks/gocover-cobertura)

## Install

```bash
go install github.com/blackbirdworks/gocover-cobertura@latest
```

## Usage

```text
Usage: gocover-cobertura [flags]

Convert Go cover profile to Cobertura XML format

Flags:
  -h, --help          Show context-sensitive help.
  -f, --file="-"      Input coverage file path (default '-' for stdin)
  -p, --pattern=""    Glob pattern for matching files (e.g. '**/*.out')
  -o, --output="-"    Output Cobertura XML file path (default '-' for stdout)
```

### Examples

Read from stdin and write to stdout:

```bash
go test -coverprofile=coverage.out ./...
gocover-cobertura < coverage.out > coverage.xml
```

Specify input and output paths explicitly:

```bash
gocover-cobertura -f coverage.out -o coverage.xml
```

Merge multiple coverage files using a glob pattern:

```bash
gocover-cobertura --pattern="tests/**/*.out" -o coverage.xml
```

## Internals

See [ARCHITECTURE.md](ARCHITECTURE.md) for the CLI streaming pipeline and package layout.

## Authors & Acknowledgements

- [BlackbirdWorks](https://github.com/BlackbirdWorks) (current maintainers)
- [Yukinari Toyota (t-yuki)](https://github.com/t-yuki) (original author)
- Originated from [gocov-xml](https://github.com/AlekSi/gocov-xml) by [Alexey Palazhchenko (AlekSi)](https://github.com/AlekSi)

## License

MIT — see [LICENSE](LICENSE).
