# ApiHug Implementation Review Gate

Load `{project-root}/_bmad/custom/apihug-implementation-constraints.md`, `apihug-impl-golden-rule.md`, and the frontend guide when UI files are in scope.
Scan changed ServiceImpl, Repository trait, DomainService, proto, test, and frontend files.

Check generated boundaries, preserved comments/signatures, architecture ownership, repository query placement, error handling, security, pagination, tests, generated SDK imports, Vben usage, and router/menu generation.
Classify findings as `CRITICAL`, `WARNING`, or `INFO`. CRITICAL findings block handoff and approval.

Report:

```text
Implementation Review Report
Domain:
Module:
Files Scanned:
Focus:
CRITICAL:
WARNING:
INFO:
Findings:
[C-1] path:line - description
Rule:
Category:
Fix:
```
