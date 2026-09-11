# BMad Method With ApiHug

This project uses BMad for planning, building, review, and customization around ApiHug contract-first development. BMad work starts from intent, routes to the smallest workflow that fits the work, and lets `bmad-build` inspect the repository before implementation. ApiHug behavior is applied through `_bmad/custom/` overrides and support documents; installed skill files and installer-managed config are not edited.

Official references:

- BMad planning path: https://docs.bmad-method.org/plan/choose-a-planning-path/
- Existing codebases: https://docs.bmad-method.org/existing-codebases/start-in-an-existing-codebase/
- Project context: https://docs.bmad-method.org/existing-codebases/set-and-maintain-project-context/
- Build a change: https://docs.bmad-method.org/build/build-a-change/
- Customize BMad: https://docs.bmad-method.org/customize/customize-bmad/

## Current BMad Standard

Use `AGENTS.md` for durable repository agent instructions. `bmad-project-context` maintains a small verified block in root `AGENTS.md`; it does not create a large repository tour or a standalone always-loaded context file. Treat older context documents as legacy input: absorb only the lines that change agent behavior, or move the material behind an observable trigger such as a path, file type, or named task.

BMad context has three separate homes:

| Context type | Home | Keep it there when |
| --- | --- | --- |
| Implementation context | `AGENTS.md` managed block | The rule is expensive to rediscover, not visible before a mistake, or constrains every coding session |
| Workflow behavior | `_bmad/custom/*.toml` and support docs | The rule changes a BMad skill activation, persistent facts, review layer, or completion behavior |
| Planning context | specs, PRDs, architecture, UX, and planning artifacts | The information is rationale, rejected options, domain meaning, or initiative-specific decisions |

Do not mix these homes. A rule that every implementation agent must obey goes in `AGENTS.md`. A rule that only modifies `bmad-build` or review execution goes in `_bmad/custom`. Product intent, tradeoffs, and design rationale belong in planning artifacts and are loaded by the workflow that needs them.

Normal delivery uses `bmad-build`. Larger work adds planning before Build; it does not switch to a separate implementation workflow.

## Choose The Path

Use the smallest path that fits the intent.

| Situation | Use | Result |
| --- | --- | --- |
| Small clear implementation | `bmad-build` | Working code, verification, review prep |
| Clear but larger intent | `bmad-spec`, then `bmad-build` | `SPEC.md` and one or more build sessions |
| One epic needing multiple build sessions | `bmad-spec` with Story Breakdown | `SPEC.md`, companions, optional `stories.yaml` |
| PRD-backed project planning | `bmad-product-brief`, `bmad-prd`, `bmad-ux`, `bmad-architecture`, then `bmad-create-epics-and-stories` as needed | Shared planning artifacts and epic/story files |
| Project-style story tracking | `bmad-sprint-planning` | readiness verdict and `sprint-status.yaml` |
| Independent implementation review | `bmad-code-review` | triaged findings |
| Significant change during execution | `bmad-correct-course` | adjusted plan |
| Epic completion | `bmad-retrospective` | evidence-based closeout |

If the intent is vague, use discovery first: `bmad-brainstorming`, `bmad-forge-idea`, `bmad-deep-recon`, `bmad-product-brief`, `bmad-prfaq`, `bmad-prd`, `bmad-ux`, or `bmad-architecture`. Condense the result into `bmad-spec` or project planning input before implementation.

## ApiHug Overlay

ApiHug customizations are workflow overlays, not repository project context. They tell BMad skills what to load and when to enforce ApiHug gates.

Active BMad customization files:

- `_bmad/custom/bmad-create-epics-and-stories.toml`
- `_bmad/custom/bmad-build.toml`
- `_bmad/custom/bmad-code-review.toml`
- `_bmad/custom/bmad-agent-dev.toml`

Support documents loaded by those overrides:

- `_bmad/custom/apihug-implementation-constraints.md`
- `_bmad/custom/apihug-build-playbook.md`
- `_bmad/custom/apihug-build-dod-checklist.md`
- `_bmad/custom/apihug-proto-review-gate.md`
- `_bmad/custom/apihug-implementation-review-gate.md`
- `_bmad/custom/apihug-story-template.md`
- `_bmad/custom/apihug-story-readiness-checklist.md`

Deep ApiHug rule files live under `_bmad/apihug/rules/`:

- `apihug-proto-api-extension-guide.md`
- `apihug-proto-database-modeling-guide.md`
- `apihug-proto-enum-error-extension-guide.md`
- `apihug-impl-golden-rule.md`
- `apihug-impl-front-vben-guide.md`

`rules.csv` is an index, not a workflow rule document.

## Customization Rules

BMad customization is schema-driven. Read the target skill's `customize.toml` and only override exposed fields.

- Workflow overrides use `[workflow]` in `_bmad/custom/<skill>.toml`.
- Agent overrides use `[agent]` in `_bmad/custom/<skill>.toml`.
- Team policies go in `.toml`; personal preferences go in `.user.toml`.
- Keep overrides sparse.
- Use `persistent_facts`, `activation_steps_prepend`, `activation_steps_append`, and `on_complete` unless the target exposes a more specific field.
- Do not invent fields such as `story_template` when the workflow does not expose them.
- When no template scalar exists, load a support document through `persistent_facts` or activation steps and tell the workflow to use it as guidance.
- Do not edit `_bmad/config.toml`, `_bmad/config.user.toml`, or installed skill files.
- Do not put broad project rationale or repo tours in `_bmad/custom`; use planning artifacts or `AGENTS.md` according to the context model above.

Verify workflow overrides with:

```powershell
uv run _bmad/scripts/resolve_customization.py --skill .agents/skills/<skill-name> --project-root . --key workflow
```

Verify agent overrides with:

```powershell
uv run _bmad/scripts/resolve_customization.py --skill .agents/skills/<skill-name> --project-root . --key agent
```

## ApiHug Delivery Rules

- Resolve project/module wiring before code changes.
- Design or update proto contracts before implementation.
- Run wire after proto changes.
- Treat generated sources and generated migration outputs as read-only.
- Put query logic in repository traits, not ServiceImpl.
- Keep business rules in DomainService or feature helpers.
- Use proto-defined business errors and approved ApiHug exception patterns.
- Keep authorization in proto metadata, not handwritten RBAC checks.
- Use generated SDK imports and Vben patterns for frontend work.
- Run ApiHug proto and implementation review gates when their scopes are touched.

## Practical Sequences

For a direct change:

1. Run `bmad-build` with the change intent.
2. Let Build investigate, plan if needed, implement, verify, and prepare review.
3. Run `bmad-code-review` when the change needs an independent pass.

For one epic:

1. Run `bmad-spec` with the well-defined epic intent.
2. Ask for Story Breakdown if the epic needs multiple build sessions.
3. Run `bmad-build` once per story.
4. Close with `bmad-retrospective`.

For a larger project:

1. Use planning skills only as needed to define intent, requirements, UX, architecture, and shared decisions.
2. Run `bmad-create-epics-and-stories` when PRD-backed project planning needs epic files.
3. Run `bmad-sprint-planning` for readiness and tracking.
4. Run `bmad-build` per story.
5. Run `bmad-code-review` and `bmad-retrospective` at the right boundaries.
