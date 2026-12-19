---
name: mock-step-simulation
description: Implement per-step simulation (dry-run/mock) and confirmation gates alongside docker-exec and act-compat.
---
1. Route selected steps to `mock-sim` without performing their live side effects; label synthesized outputs and known limitations rather than promising live fidelity.
2. Require explicit confirmation for each live workflow or step, including changes from simulation to `docker-exec` or `act-compat`. Enforce the gate in the engine, not just the UI.
3. Distinguish simulated and live outcomes in the UI and logs, and redact secrets on every path.
4. Test routing, confirmation, cancellation, and redaction without Docker where possible. Credit `nektos/act` in documentation referencing `act-compat`.
