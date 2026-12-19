# MVP Preflight Checks

1. **Workspace & Workflows**: Selected path exists and contains `.github/workflows` with at least one YAML workflow.
2. **Docker Desktop**: CLI/daemon reachable and socket active (Docker Desktop target for MVP).
3. **Registry & Rate Limits**: Basic registry reachability, cache state, and GitHub API rate-limit visibility for `uses:` resolution.
4. **Project Config**: Detect `.actrc` and an optional existing `.env`. Use `.env` as a read-only override only if verified gitignored; warn about plaintext exposure and gitignore status, and never require committing it or expose its contents.
5. **Conflicts**: Flag obvious host port or volume mount collisions before container start.

Each check reports a pass, warning, or failure with an actionable remediation and an explicit blocking classification. Inspection remains available after failures; engine orchestration must prevent live execution when a blocking check fails or preflight cannot complete. Preflight success does not replace explicit confirmation before a live workflow or step.
