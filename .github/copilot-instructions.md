# Copilot Instructions — Hubtig Actions

## Scope & Boundaries
- Repository root is `hubtig/`; application code lives under `hubtig/actions/` with strict separation between `engine/`, `ui/`, and `packaging/`.
- Keep the Go engine decoupled from Wails UI types and framework bindings; packaging owns OS-specific builds and bundles, not runtime logic.
- Target macOS `arm64` first while keeping the Go engine and Wails UI portable to Windows; isolate OS-specific functionality behind interfaces.
- Favor simplicity, readability, low memory usage, and predictable performance over over-engineering.

## Coding & Documentation Standards
- Write all code, identifiers, tests, error messages, and docs in **English**.
- Keep functions small, cohesive, and explicit with errors; avoid hidden global state.
- Credit `nektos/act` in project documentation where its inspiration or `act-compat` is referenced.

## Security & Secrets Rules
- Never write secrets to plaintext files, fixtures, or logs. An existing, optional `.env` is a read-only user-provided override only when verified gitignored; warn about plaintext exposure and gitignore status, and never write it.
- Redact secret values in runner output, structured logs, diagnostics, and errors before they leave the engine.
- Scope vault keys per project (`hubtig.actions.<repo-hash>.<SECRET_NAME>`).
- Require explicit user confirmation before each live workflow or step execution, including a transition from `mock-sim` to `docker-exec` or `act-compat`. Enforce this in the engine, not only in the UI.

## Testing & Verification
- Unit-test parsers, preflight validators, log redactors, and `StepExecutor` routing independently of Docker when possible.
- Keep MVP preflight checks focused on Docker Desktop, `.github/workflows`, network/registry/rate-limit, `.actrc`/`.env`, and port/volume conflicts.
- See [architecture](../docs/architecture.md) and [MVP checks](../docs/mvp-checks.md) for proposed contracts and diagnostics.
