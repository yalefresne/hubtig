---
name: secret-vault-abstraction
description: Implement OS-abstracted secret storage with macOS Keychain scoping and log redaction.
---
1. Use an OS-abstracted vault, with macOS Keychain first and Windows Credential Manager planned. Scope logical keys as `hubtig.actions.<repo-hash>.<SECRET_NAME>`.
2. Never write secrets to plaintext files. Use an existing optional `.env` override only if verified gitignored; read it only, warn about plaintext exposure and gitignore status, and do not log its contents.
3. Redact secret values in all output, diagnostics, and errors before they leave the engine, including simulated and live execution.
4. Test project isolation, storage errors, and redaction without requiring the OS vault where possible.
