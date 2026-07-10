# ApiHug Implementation Review Gate (in-loop + standalone)

Report-only compliance scan against ApiHug golden rules.
Used by: `apihug-dev-playbook` §3.5 (after backend phase) and `bmad-code-review` overlay.

**Inputs:** `target` (class/package/file; default `{impl_path}` + `{trait_path}`), `focus` (`architecture`|`security`|`error-handling`|`pagination`|`repository`|`all`).

Rules (load FULL files from `{project-root}/_bmad/apihug/rules/`):

1. `apihug-impl-golden-rule.md` — **always**
2. `apihug-impl-front-vben-guide.md` — if frontend files are in scope
3. Proto guides — if reviewing generated contracts / cross-layer issues

Also apply `{project-root}/_bmad/custom/apihug-impl-constraints.md`.

## Procedure

1. Resolve domain/module via playbook §0 wiring.
2. Discover: `*ServiceImpl.java`, `*Repository.java` (trait), `*DomainService.java`; Controllers under generated paths are read-only reference.
3. If zero impl files → HALT.
4. **In-loop gate:** scan immediately (no confirmation wait).
5. Run checks below (filter by `focus` if not `all`); classify CRITICAL / WARNING / INFO.
6. Emit report. **CRITICAL → fix and rebuild before frontend or peer `bmad-code-review`.**

## Architecture — ServiceImpl

- [ ] Wire-generated skeleton — not hand-created
- [ ] Generated class/method comments preserved
- [ ] Only method bodies changed
- [ ] No query logic — delegated to Repository trait
- [ ] No direct DB access (EntityManager / JdbcTemplate / DataSource)
- [ ] No `builder.done()`
- [ ] `builder.success()` / `builder.error()` or `HopeErrorDetailException`
- [ ] No Lombok

## Architecture — Repository trait

- [ ] Generated comments preserved
- [ ] All query logic here
- [ ] EasyCriteria / Spring Data Query Methods used correctly
- [ ] No N+1
- [ ] DB-level pagination — no in-memory `subList`/skip/limit
- [ ] Return types: `Page` / `List` / `Optional`

## Architecture — DomainService

- [ ] Business logic encapsulated
- [ ] No HTTP/controller types
- [ ] `HopeErrorDetailException` for business errors
- [ ] Zero RBAC annotations/checks

## Security

- [ ] No `@PreAuthorize` / `@Secured` / `@RolesAllowed` in handwritten code
- [ ] No manual role/permission checks
- [ ] User via `HopeContextHolder.customer()` only
- [ ] No direct `SecurityContextHolder` / manual JWT

## Error handling

- [ ] Proto-defined error codes
- [ ] `HopeErrorDetailException` with proto error ref
- [ ] No raw RuntimeException / IllegalArgumentException for business errors
- [ ] No empty catch / `printStackTrace`

## Pagination

- [ ] No in-memory pagination
- [ ] `PageRequest` passed to Repository
- [ ] 0-based index handled correctly
- [ ] Repository returns `Page<Entity>` for paginated queries

## Generated boundary

- [ ] No edits under `src/generated/` or `src/main/generated/`
- [ ] Controller / Entity / DSL/DAO treated read-only

## Report format

```
Implementation Review Report
=============================
Domain: …
Module: …
Files Scanned: … (ServiceImpl / Repository / DomainService)
Focus: …

CRITICAL: N
WARNING: N
INFO: N

--- CRITICAL ---
[C-1] file:line — description
      Rule: …
      Category: architecture|security|error-handling|pagination|generated-boundary
      Fix: …
```

HALT if golden rule file or domain/module config cannot be loaded.
