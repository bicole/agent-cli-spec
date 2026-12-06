# AGENTS.md (`agent-cli-spec`)

- Keep `SPEC.md`, `spec/spec.json`, `schema/cli-spec.schema.json`, and `packages/{go,python,rust}` synchronized whenever module contracts or versions change.
- All CLI reference packages MUST remain zero-external-dependency (stdlib only).
- **Cross-Platform Paths Mandatory**: Use `pathlib.Path`, `filepath.Join()`, and forward slashes (`/`). Never write hardcoded Windows backslash paths in source code, scripts, configs, or tests.
- **Verification**: Run `uv run pytest`, `go test ./...`, and `cargo test --manifest-path packages/rust/Cargo.toml` before committing changes. Use Conventional Commits and never chain `git add` and `git commit`.

## OSS Prior Art & Community Standards
Before authoring a plan or designing a new subsystem/service/CLI, survey existing OSS standards, RFCs, and reference implementations (e.g., `clig.dev`, POSIX/GNU CLI conventions, JSON Schema, OpenSpec). Plans and OpenSpec proposals MUST include an `## OSS Prior Art & Community Standards` section covering what OSS is adopted or wrapped, which community patterns a custom design inherits, and why re-invention was avoided.
