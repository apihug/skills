# ApiHug Implementation Constraints

Apply these constraints when authoring stories, implementing code, or reviewing changes.
Load the deeper guides under `{project-root}/_bmad/apihug/rules/` when the matching scope is involved.

## Generated Boundaries

- Design proto contracts before implementation and run `./gradlew :{module}:wire` after proto changes.
- Never edit `src/generated/`, `src/main/generated/`, generated controllers, entities, repositories, DSL classes, comments, signatures, or `_full.xml` migrations.
- Never create ServiceImpl or repository trait files manually. Let wire generate them.
- Preserve generated comments and signatures; edit only approved implementation bodies.
- Keep DomainService and helpers under `{java_path}/domain/{feature}/`.
- Do not use Lombok in handwritten implementation code.

## Proto

- Put files under feature subdirectories:
  - `{proto_api_path}/{feature}/{feature}_service.proto`
  - `{proto_api_path}/{feature}/{feature}_dto.proto`
  - `{proto_domain_path}/{feature}/{feature}_entity.proto`
  - `{proto_infra_path}/{feature}/{feature}_constant.proto`
  - `{proto_infra_path}/{feature}/{feature}_error.proto`
- Use `snake_case` fields and full package references.
- API proto must not import domain proto.
- Do not add file-level language options such as `java_package` or `go_package`.
- Do not use `DTO` suffixes, inner messages, relative type references, or redundant `ENUM` suffixes.
- Do not put `page`, `size`, or `sort` in request messages; use ApiHug `pageable: true`.
- Do not wrap responses as `PageableXxx`.
- Use `google.protobuf.Empty` for zero parameters, `Empty` plus `parameters{}` for one or two parameters, and a request message for three or more.
- Use `input_repeated` or `output_repeated` instead of a single repeated-field wrapper.
- Table names must use `SYS_`, `BIZ_`, `CFG_`, or `LOG_` prefixes.
- Persist enums as `STRING` or `CODE`, never `ORDINAL`.
- Errors must define `code`, `http_status`, `phase`, and `severity`; enum codes must be unique.

## Backend

- Keep query logic in repository traits, never in ServiceImpl.
- Do not access `EntityManager`, `JdbcTemplate`, `DataSource`, or raw SQL from ServiceImpl.
- Never call `builder.done()`.
- Use proto-defined errors and `HopeErrorDetailException` for business failures.
- Do not add handwritten RBAC annotations or manual permission checks.
- Use `HopeContextHolder.customer()` for current-user context.
- Do not paginate in memory; use database-level pagination.

## Frontend

- Use generated SDK imports; do not use raw `fetch`, `axios`, or ad hoc HTTP.
- Prefer `useVbenVxeGrid`, `useVbenForm`, and `useVbenModal`.
- Do not handwrite generated router or menu files; run `./gradlew :{ui_module}:ui`.
- For frontend stories include `frontend_sub_modes[]`, Vben behavior hints, and verification commands.
