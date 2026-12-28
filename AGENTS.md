# AGENTS.md

Guidelines for contributors and coding agents working in `BlackbirdWorks/gocover-cobertura`.

## Documentation

- `README.md` is a concise user guide for human readers covering installation, CLI flags, and examples.
- `ARCHITECTURE.md` holds deeper technical documentation covering the streaming glob pipeline, error handling, and package layout. Put internal notes there rather than expanding `README.md`.

## Conventions

- Keep CLI flags and defaults in `README.md` aligned with `cli.go`.
- Ensure all CI checks (`Lint`, `Vulncheck`, `Test`, `CodeQL`) pass before merging.
