<!-- apihug:context -->
- apihug_version: '#APIHUG_VERSION#'
- date: '#TIMESTAMP#'

## Repository Agent Context

This repository uses ApiHug contract-first development with BMad workflows. Keep this block small: it contains only rules that change implementation behavior before a task-specific workflow or deep guide is loaded. Product intent, architecture rationale, and initiative-specific decisions belong in planning artifacts.

## Policy

- When the repository provides `docs/project.yaml` or a module `src/main/resources/hope-wire.json`, use those files to discover domain, module, package, authority, and generation metadata; otherwise inspect the repository's current build and module configuration. Never hardcode a module name from an example.
- Design or update proto contracts before implementation, then run the repository's declared wire/generation task before editing generated extension points.
- Treat generated source, generated SDK output, generated routes/menus, generated migrations, comments, and signatures as read-only; run the owning generator instead.
- Keep the layers ordered as Adapter (`ServiceImpl`) -> Domain (`DomainService`) -> Infrastructure (Repository trait). Put query logic in repository traits, not in `ServiceImpl`.
- Do not add handwritten RBAC or manual permission checks; keep authorization in contract metadata.
- Use proto-defined business errors and the repository's approved ApiHug exception/result-builder pattern. Do not use raw runtime exceptions for business failures or call `builder.done()`.
- Do not use Lombok in handwritten ApiHug implementation code; write explicit constructors and accessors when required.
- For frontend work, use generated SDK imports and the repository's Vben component patterns. Do not call raw HTTP clients from pages or components.

## Where Things Are

- BMad workflow overlays: `_bmad/custom/`
- ApiHug deep rules: `_bmad/apihug/rules/`
- ApiHug extension sources: `_bmad/apihug/protobuf/`
- Planning and implementation artifacts: `docs/`
- Bmad best practice: `docs/BMAD.md`
- Library versions: `gradle/libs.versions.toml`
- Repository build, test, and generation entry points: the project build files and CI configuration

## Conventions That Differ From Defaults

- ApiHug proto files are feature-scoped: keep API, domain, and infra files under feature subdirectories rather than directly at their layer root.
- Proto request shape follows ApiHug conventions: zero parameters use `google.protobuf.Empty`, one or two use `Empty` plus `parameters{}`, and three or more use a request message.
- Pageable requests use ApiHug pageable metadata; do not add `page`, `size`, or `sort` fields or wrap responses as custom `PageableXxx` messages.
- Proto fields use `snake_case`, referenced types use full package paths, API proto does not import domain proto, and message names do not use `DTO` suffixes or inner messages.
- Table names use `SYS_`, `BIZ_`, `CFG_`, or `LOG_` prefixes; enum persistence uses `STRING` or `CODE`, never `ORDINAL`.
- Generated frontend router and menu files come from the repository's UI generation task; do not edit those outputs by hand.

## Known Pitfalls

- Before changing a generated-backed feature, inspect the active module metadata when present and load the matching ApiHug deep guide; similarly named modules can have different package, authority, or frontend settings.
- Load only the ApiHug rule files relevant to the changed scope. The workflow overlays in `_bmad/custom/` define when the proto and implementation review gates run.
- Keep this block free of workflow-specific instructions. Use `_bmad/custom/<skill>.toml` for activation steps, persistent facts, review layers, and completion behavior.

<!-- /apihug:context -->
