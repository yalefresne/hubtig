# Architecture Notes

## Boundaries
- `actions/engine`: Go workflow discovery/validation, preflight checks, `StepExecutor` orchestration, secret vault interface, and output redaction. It must not depend on Wails or UI types.
- `actions/ui`: Wails desktop UI (project picker, preflight status, runner list, per-step simulation/live toggle, live logs, secret input modal). It consumes engine DTOs through a UI-side binding.
- `actions/packaging`: OS-specific build and bundle definitions (`macos/` arm64 first, `windows/` planned), not runtime engine or UI logic.
- Keep shared engine and UI code portable to Windows; isolate OS-specific behavior behind interfaces.

## Proposed Contracts for Review

These are design proposals, not implemented APIs. The named request, result, diagnostic, and event types remain to be defined in the engine; they must not contain Wails types.

```go
type PreflightChecker interface {
    Check(ctx context.Context, request PreflightRequest) (PreflightReport, error)
}

type StepExecutor interface {
    Execute(ctx context.Context, request StepExecutionRequest, emit func(LogEvent) error) (StepResult, error)
}

type SecretVault interface {
    Set(ctx context.Context, repoHash, name string, value []byte) error
    Get(ctx context.Context, repoHash, name string) ([]byte, error)
    Delete(ctx context.Context, repoHash, name string) error
}
```

- `PreflightRequest` identifies the selected project and intended run; `PreflightReport` contains diagnostics with a status, actionable remediation, and whether each blocks live execution. A checker error must not be interpreted as a successful check.
- `StepExecutionRequest` identifies the step and selected mode; `StepResult` distinguishes simulated and live outcomes. `LogEvent` represents streamed output. Cancellation and an error returned by `emit` must stop execution and be propagated.
- `docker-exec` and `act-compat` are live execution modes. `act-compat` is an adapter or isolated subprocess inspired by [nektos/act](https://github.com/nektos/act); it is not a promise of full GitHub Actions compatibility. `mock-sim` produces synthesized results without executing the simulated step's live side effects.
- Engine orchestration must reject live execution when preflight has blocking failures or has not completed successfully, or when explicit confirmation for that workflow or step is absent. No public execution path may bypass these checks. Confirmation for a simulated run does not authorize a live run. The confirmation representation and lifetime remain design decisions; a UI-only toggle is not authorization.
- `SecretVault` scopes each operation to `hubtig.actions.<repo-hash>.<SECRET_NAME>`; macOS Keychain is first and Windows Credential Manager is planned. The stable repository identity and validation rules remain to be specified. An existing optional `.env` is a read-only override, not vault storage, and may be used only if verified gitignored; warn about plaintext exposure and gitignore status.
- Redact secrets in output, diagnostics, and errors before they leave the engine, including events from every executor. Vault failures and redaction failures must be surfaced without disclosing values.
