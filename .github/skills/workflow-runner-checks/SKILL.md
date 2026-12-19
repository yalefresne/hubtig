---
name: workflow-runner-checks
description: Implement and maintain MVP preflight checks for .github/workflows, Docker Desktop, registry/rate-limits, .actrc/.env, and port/volume conflicts.
---
1. Check workflow discovery, Docker Desktop availability, registry/network and rate-limit awareness, `.actrc`/`.env`, and port/volume conflicts. See [MVP checks](../../../docs/mvp-checks.md).
2. Return actionable diagnostics with status, remediation, and blocking versus warning classification. Keep inspection available, but enforce blocking failures in the engine before live execution.
3. Use an existing optional `.env` override only if verified gitignored, and treat it as read-only; warn about plaintext exposure and gitignore status without exposing values.
4. Test validators independently of Docker where possible, including unavailable dependencies and diagnostic severity.
