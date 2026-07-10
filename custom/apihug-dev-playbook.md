# ApiHug Dev Playbook (overlay for `bmad-dev-story`)

This playbook is loaded by `_bmad/custom/bmad-dev-story.toml`.
Execute BMAD `bmad-dev-story` steps, but **interpret and implement every coding task through this playbook**.
If this playbook conflicts with generic BMAD coding advice, **this playbook wins**.

Constraints: `{project-root}/_bmad/custom/apihug-impl-constraints.md`
DoD checklist: `{project-root}/_bmad/custom/bmad-dev-story-checklist.md`
Proto gate: `{project-root}/_bmad/custom/apihug-proto-review-gate.md`
Impl gate: `{project-root}/_bmad/custom/apihug-impl-review-gate.md`
Rules root: `{project-root}/_bmad/apihug/rules/`

---

## 0. Resolve ApiHug project wiring (before first code change)

Load config already resolved by BMAD, then also load:

| Variable | Source |
|----------|--------|
| `project_structures` | `{project-root}/docs/project.yaml` |
| `domain` | story context / prompt / or select from `project_structures.domains` |
| `domain_module` | `project_structures.details.{domain}` |
| `module_path` | `domain_module.path` |
| `module_gradle_module` | `domain_module.gradleModuleName` |
| `frontend_enabled` | `domain_module.hasFront` |
| `frontend_ui_module` | `domain_module.ui_module` |
| `frontend_app` | `domain_module.frontend_app` (else prompt from `ui_module` apps) |
| `hope_wire` | `{module_path}/src/main/resources/hope-wire.json` |
| `package_name` | `hope_wire.packageName` → `package_path` (dots → slashes) |
| `java_path` | `{module_path}/src/main/java/{package_path}` |
| `proto_output_root` | `{module_path}/src/main/proto/{package_path}` |
| `proto_api_path` / `proto_domain_path` / `proto_infra_path` | `{proto_output_root}/api\|domain\|infra` |
| `trait_path` | `{module_path}/src/main/trait/t` |
| `meta_index` | `{module_path}/src/main/resources/apihug.idx.csv` (if exists) |
| `ui_path` | `{project-root}/{frontend_ui_module}` |
| `app_path` | `{ui_path}/apps/{frontend_app}` |

HALT if `docs/project.yaml` or `hope-wire.json` is missing when backend work is required.

Output once: `Story=…, Domain=…, Module=…, Frontend=…`

---

## 1. Phase detection (Dev Agent Record markers)

Read story Dev Agent Record for:

- `## Backend Phase Completed`
- `## Backend Phase: APPROVED`
- `## Frontend Phase Completed`

Routing:

1. Frontend Completed → jump to **§5 Final**
2. Backend APPROVED + `frontend_enabled` → **§4 Frontend**
3. Backend Completed but not APPROVED → ask: `[1] Run bmad-code-review (recommended)` / `[2] Skip to frontend` (not recommended)
4. Else → **§3 Backend** (or resume first unchecked backend task)

Also detect review continuation: if `Senior Developer Review (AI)` exists, prioritize unchecked `[AI-Review]` follow-ups before regular tasks.

---

## 2. Story file edit rules (unchanged from BMAD)

Only modify: Tasks/Subtasks checkboxes, Dev Agent Record, File List, Change Log, Status (and BMAD-allowed frontmatter such as `baseline_commit` if present).
Do not stop for “milestones” or session boundaries unless HALT.

---

## 3. Backend phase (Contract-First)

Follow story Tasks/Subtasks order. For each incomplete **backend** task:

### 3.1 Classify

- Proto / API / entity / enum / error → **PROTO_PHASE**
- Implement / service / repository / domain → **IMPL_PHASE**

### 3.2 PROTO_PHASE

Conditionally load (full file, no offset/limit):

- API/service/rpc → `apihug-proto-api-extension-guide.md`
- Entity/table/column → `apihug-proto-database-modeling-guide.md`
- Enum/error → `apihug-proto-enum-error-extension-guide.md`

Extract `feature_name` (or list). Write under feature subdirs only:

- `{proto_api_path}/{feature}/{feature}_service.proto` + `{feature}_dto.proto`
- `{proto_domain_path}/{feature}/{feature}_entity.proto`
- `{proto_infra_path}/{feature}/{feature}_constant.proto` + `{feature}_error.proto`

Then: `./gradlew {module_gradle_module}:wire -x test`

**Proto review gate:** Execute `{project-root}/_bmad/custom/apihug-proto-review-gate.md` with `target` = current feature directory and matching `scope`. Fix ALL CRITICAL findings; re-run wire after fixes.

### 3.3 IMPL_PHASE

Load complete `apihug-impl-golden-rule.md`. Then:

`./gradlew {module_gradle_module}:wire`

Implement by feature:

- ServiceImpl: `{java_path}/api/{Service}ServiceImpl.java` (wire skeleton only — fill bodies)
- DomainService / helpers: `{java_path}/domain/{feature}/…`
- Queries: Repository trait only

### 3.4 Per-task gate

- Author unit + integration tests for the task
- `./gradlew {module_gradle_module}:test` — fix before continuing
- Mark `[x]` only when tests exist and pass; update File List + Completion Notes
- HALT: new deps beyond story, 3 consecutive failures, missing required config

### 3.5 Backend phase complete

When no backend tasks remain:

1. `./gradlew {module_gradle_module}:build` — must pass
2. Append Dev Agent Record:

```markdown
## Backend Phase Completed
**Date**: {date}
**Proto Files**: …
**ServiceImpl**: …
**Repository Traits**: …
```

3. Story Status → `review`; update sprint-status if present
4. **Impl review gate:** Execute `{project-root}/_bmad/custom/apihug-impl-review-gate.md` with `focus=all` on current module impl/trait paths. Fix ALL CRITICAL; rebuild.
5. If `frontend_enabled` → §4 (prefer `bmad-code-review` / APPROVED first); else §5

---

## 4. Frontend phase (optional)

Prereq: `## Backend Phase Completed` present — else HALT.

1. Load `ui.yml`, `apis.yml`; resolve `frontend_app` if needed
2. Load complete `apihug-impl-front-vben-guide.md`
3. For each incomplete frontend task:
   - Prefer story Dev Notes `frontend_sub_modes[]` / Vben hints
   - Else derive sub-modes from page pattern (LIST_GRID, FORM_SCHEMA, MODAL_FLOW, …)
   - Invoke `vben-expert` for every frontend task (required when available)
   - Priority: front guide → vben-expert → page-pattern docs — never inherit API/SDK/paging from generic demos
   - Patterns: LIST_PAGE / FORM_PAGE / DETAIL_PAGE / COMPONENT
4. After task code: `gradlew :{frontend_ui_module}:ui` — verify generated router/menus
5. Validate defineOptions, SDK imports, guide checklists; `pnpm lint` if configured
6. Mark tasks; when all done append:

```markdown
## Frontend Phase Completed
**Date**: {date}
**Vue Pages**: …
**Components**: …
```

7. Status → `review`; update sprint-status → §5

---

## 5. Final

Validate against `{project-root}/_bmad/custom/bmad-dev-story-checklist.md`.

HALT if: incomplete tasks, regressions, incomplete File List, or DoD FAIL.

Tell the user story is ready for `bmad-code-review`. Summarize key changes by skill level.
