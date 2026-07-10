# ApiHug Proto Review Gate (in-loop + standalone)

Report-only compliance scan against ApiHug proto rules.
Used by: `apihug-dev-playbook` §3.2 (after proto write, before/with wire) and optionally by humans via `bmad-code-review` overlay.

**Inputs:** `target` (feature dir or file; default `{proto_output_root}`), `scope` (`api`|`domain`|`infra`|`all`).

Rules (load FULL files from `{project-root}/_bmad/apihug/rules/`):

1. `apihug-proto-api-extension-guide.md`
2. `apihug-proto-database-modeling-guide.md`
3. `apihug-proto-enum-error-extension-guide.md`

Also apply `{project-root}/_bmad/custom/apihug-impl-constraints.md` proto section.

## Procedure

1. Resolve domain/module via `docs/project.yaml` + `hope-wire.json` (same as playbook §0).
2. Discover `.proto` under scan root; if zero → HALT.
3. **In-loop gate (dev-story):** do **not** wait for user confirmation — scan immediately.
4. **Standalone / code-review:** may summarize file count then proceed without blocking unless user asked to confirm.
5. Check every file against the lists below; classify CRITICAL / WARNING / INFO.
6. Emit the report format at the bottom.
7. **CRITICAL → must fix before `gradlew :module:wire` (or re-wire after fix).**

## Package organization

- [ ] File is in a feature subdirectory (NOT directly in `api/` / `domain/` / `infra/` root)
- [ ] Feature naming consistent across api/domain/infra
- [ ] No mixed features in the same directory

## API proto (`api/`)

- [ ] No `page`/`size`/`sort` on Request — use `pageable: true`
- [ ] No `PageableXxx` response wrapper
- [ ] No `string` for enums — `EnumType` + full package path
- [ ] No file-level `java_package` / `go_package`
- [ ] No `domain/` imports
- [ ] No relative type refs — full package
- [ ] No 1–2 field Request Messages — `Empty` + `parameters{}`
- [ ] No single-repeated-field messages — `input_repeated` / `output_repeated`
- [ ] No `DTO` in message names
- [ ] No inner message types
- [ ] Fields `snake_case`
- [ ] Query naming: `SearchXxx` / `ListXxx` / `GetXxx`
- [ ] Full package paths for types

## Domain proto (`domain/`)

- [ ] Table prefix `SYS_` / `BIZ_` / `CFG_` / `LOG_`
- [ ] No SQL reserved words as column names
- [ ] Wire types declared (IDENTIFIABLE, AUDITABLE, DELETABLE, …)
- [ ] Column types/lengths follow conventions
- [ ] No `ORDINAL` enum persistence — `STRING` or `CODE`
- [ ] No `_full.xml` migration edits

## Infra proto (`infra/`)

- [ ] No duplicate enum `code` values
- [ ] No numeric enum field values — use enum names
- [ ] No redundant `ENUM` suffix
- [ ] Errors have `code`, `http_status`, `phase`, `severity`
- [ ] Enum structure: `code`, `message`, `message2` (if bilingual)

## Report format

```
Proto Review Report
===================
Domain: …
Module: …
Files Scanned: …
Features: …

CRITICAL: N
WARNING: N
INFO: N

--- CRITICAL ---
[C-1] file:line — description
      Rule: …
      Fix: …
```

HALT if rules or domain/module config cannot be loaded.
