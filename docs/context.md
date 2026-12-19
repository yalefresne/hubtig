# Hubtig Actions — Project Context

## Overview
Hubtig Actions is a lightweight desktop application designed to test and simulate GitHub Actions workflows locally on developer machines.
It draws inspiration from `nektos/act` (which must be credited in project documentation) while keeping a lean, readable, high-performance hybrid architecture.

## Target Stack & Platforms
- **Core engine**: Go (isolated from UI, strict interfaces).
- **Desktop shell**: Wails (native OS webview, low memory footprint).
- **Initial target**: macOS Apple Silicon (`arm64`), internal/small-team distribution (no full notarization at day 1; manual Gatekeeper bypass accepted).
- **Future target**: Windows portability (shared engine + UI shell, abstracted OS secret store).

## Hybrid Execution Model
Behind a `StepExecutor` interface:
1. `docker-exec`: runs `run:` steps inside Docker containers via Docker Desktop.
2. `mock-sim`: simulates/mocks selected commands or steps for safe local testing.
3. `act-compat`: adapter/isolated subprocess fallback, inspired by `nektos/act`, for improved compatibility with `uses:` actions.

Simulation produces synthesized results, not a guarantee of live behavior. The engine requires explicit confirmation before each live workflow or step, including a transition from simulation.

## MVP Scope & Preflight Checks
- Project folder selection containing `.github/workflows`.
- Docker Desktop installed, daemon/socket reachable and running.
- Network / registry reachability, cache awareness, and GitHub rate-limit awareness.
- Project config detection (`.actrc`, optional existing `.env` read-only) and port/volume conflict checks. Use `.env` overrides only if verified gitignored; warn about plaintext exposure and gitignore status, and never write the file.
- Secret/token entry via UI, stored in an OS vault (macOS Keychain first, scoped by `hubtig.actions.<repo-hash>.<SECRET_NAME>`), never written to plaintext files or logs, and redacted in output, diagnostics, and errors.

## Language Policy
- Code, comments, tests, and documentation: **English**.
- User prompts and collaboration: **French** or **English**.
