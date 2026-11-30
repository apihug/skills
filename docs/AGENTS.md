<!-- apihug:context -->
- date: '#TIMESTAMP#'

## Repository Agent Context

This repository uses ApiHug contract-first development extended on top of BMad Method (`docs/BMAD.md`). Keep this block lean: it holds only hard constraints, metadata pointers, and non-default conventions needed before task-specific workflows or deep guides load. Product intent and design rationale belong in planning artifacts; workflow hooks belong in `_bmad/custom/*.toml`.

## Policy

- **Discover Module Metadata First:** When present, read `docs/project.yaml` or the target module's `src/main/resources/hope-wire.json` to resolve domain, module, package, authority, and generation settings; otherwise inspect current build files. Never hardcode module names from examples.
- **Contract-First & Read-Only Outputs:** Update `.proto` contracts first and run the repository's declared `wire`/generation task before editing extension points. Treat generated sources, SDK outputs, routes/menus, migrations, generated comments, and generated signatures as strictly read-only.
- **Strict Layering:** Keep dependencies ordered as Adapter (`ServiceImpl`) -> Domain (`DomainService`) -> Infrastructure (Repository trait). Put query logic in repository traits, never in `ServiceImpl`.
- **Declarative Security & Errors:** Declare authorization in `.proto` metadata (no handwritten RBAC/permission checks). Use proto-defined business errors and approved ApiHug exception/result-builder patterns—never throw raw runtime exceptions for business failures or call `builder.done()`.
- **No Lombok:** Do not use Lombok in handwritten ApiHug code; write explicit constructors and accessors when required.
- **Frontend SDK & UI Generation:** Import generated SDK clients/types and follow Vben component patterns. Do not call raw HTTP clients from pages/components or hand-edit generated router/menu files.

## Where Things Are

- BMad + ApiHug master guide: `docs/BMAD.md`
- BMad workflow overlays: `_bmad/custom/`
- ApiHug rule index & deep guides: `_bmad/apihug/rules/rules.csv` and `_bmad/apihug/rules/`
- ApiHug proto extensions: `_bmad/apihug/protobuf/`
- Planning & implementation artifacts: `docs/`
- Dependency versions & build entry points: `gradle/libs.versions.toml`, project build files, and CI config

## Conventions That Differ From Defaults

- **Feature-Scoped Protos:** Place API, domain, and infra `.proto` files under feature subdirectories rather than directly at the layer root.
- **Request Shapes & Pagination:** Zero parameters use `google.protobuf.Empty`; 1–2 parameters use `Empty` plus `parameters{}`; 3+ use a request message. Pageable endpoints use ApiHug pageable metadata—never add `page`, `size`, or `sort` fields or wrap responses in custom `PageableXxx` messages.
- **Proto Naming & Imports:** Use `snake_case` for fields and full package paths for referenced types. API protos must not import domain protos. Do not use `DTO` suffixes or inner messages.
- **Persistence Naming:** Database tables use `SYS_`, `BIZ_`, `CFG_`, or `LOG_` prefixes. Enum persistence uses `STRING` or `CODE`, never `ORDINAL`.

## Maintenance & Pitfall Guardrails

- **Selective Rule Loading:** Use `_bmad/apihug/rules/rules.csv` to load only the deep guide matching the touched scope (proto, backend, or Vben frontend). Review gates are triggered by `_bmad/custom/*.toml`.
- **Keep Block Pure:** Do not put workflow steps, repo tours, or narrative rationale in this block. Keep `<!-- apihug:context -->` separate from BMad's `<!-- bmad:context -->` block so `bmad-project-context` updates do not overwrite ApiHug rules.
<!-- /apihug:context -->
