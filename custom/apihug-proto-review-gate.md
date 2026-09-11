# ApiHug Proto Review Gate

Load the three proto guides under `{project-root}/_bmad/apihug/rules/` and `{project-root}/_bmad/custom/apihug-implementation-constraints.md`.
Resolve the active module from `docs/project.yaml` and `hope-wire.json`, then scan targeted `.proto` files.

Check feature subdirectories, API/domain/infra boundaries, full package references, snake_case fields, request shape, pageable metadata, enum/error definitions, table prefixes, persistence mode, and generated migration boundaries.
Classify findings as `CRITICAL`, `WARNING`, or `INFO`. CRITICAL findings block wire/build/review approval.

Report:

```text
Proto Review Report
Domain:
Module:
Files Scanned:
CRITICAL:
WARNING:
INFO:
Findings:
[C-1] path:line - description
Rule:
Fix:
```
