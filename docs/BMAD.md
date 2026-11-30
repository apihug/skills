# BMad Method with ApiHug

This project uses **BMad Method** for intent-driven planning, building, review, and customization around **ApiHug** contract-first development. ApiHug extends BMad via `_bmad/custom/` overlays and rule documents; installed skill files and installer-managed config are never edited.

Official BMad references:
- How BMad Works: https://bmad-method.org
- Existing Codebases: https://docs.bmad-method.org/existing-codebases/start-in-an-existing-codebase/
- Project Context: https://docs.bmad-method.org/existing-codebases/set-and-maintain-project-context/
- Build a Change: https://docs.bmad-method.org/build/build-a-change/
- Customize BMad: https://docs.bmad-method.org/customize/customize-bmad/

---

## 1. The Three Context Homes

Keep project knowledge separated by purpose so agent context stays lean and free of contradictions:

| Context Type | Home | Put It Here When |
| :--- | :--- | :--- |
| **Implementation Context** | Root `AGENTS.md` (`<!-- bmad:context -->` block) | A hard rule is expensive to rediscover, prevents a recurring mistake, or constrains every coding session. |
| **Workflow Behavior** | `_bmad/custom/*.toml` & support docs | A rule alters BMad skill activation, persistent facts, review gates, or completion behavior. |
| **Planning Context** | Ticket tree, specs, PRDs, UX, and architecture docs | Information captures product intent, design rationale, rejected options, or initiative-specific decisions. |

* **Maintain `AGENTS.md` via `bmad-project-context`** (using *setup*, *adopt*, *refresh*, *record*, or *audit*). Do not put repo tours, directory trees, or tech-stack summaries in `AGENTS.md`—agents read source code directly.
* **Normal delivery always uses `bmad-build`**, starting in a **fresh chat** per session. Larger work adds planning before `bmad-build`, not a different implementation workflow.

---

## 2. Pick the Right BMad Route

Route work to the smallest workflow that matches intent and risk:

| Situation | Workflow / Skills | Output |
| :--- | :--- | :--- |
| Obvious, low-risk edit (typo, formatting) | Direct agent edit (skip BMad) | Immediate edit |
| One clear, bounded change (`<= 100` lines one-shot or full plan) | `bmad-build` | Plan, working code, verification, local commit (`built`) |
| Unclear or fuzzy idea needing discovery | `bmad-brainstorming`, `bmad-forge-idea`, `bmad-deep-recon`, `bmad-product-brief`, or `bmad-prfaq` | Clarified intent ready for planning |
| Multi-story feature or project-level planning | `bmad-prd`, `bmad-ux`, `bmad-architecture` → Sofia (`bmad-agent-po`) / `bmad-create-epics-and-stories` | Ticket tree (Initiative → Epic → Story files) |
| Tracking readiness across stories | `bmad-sprint-planning` | Readiness verdict & `sprint-status.yaml` |
| Independent diff / PR audit | `bmad-code-review` | Triaged findings (Blind Hunter, Edge Cases, Verification Gap, Intent Alignment) |
| Scope shift mid-execution | Sofia (`bmad-agent-po`) / `bmad-correct-course` | Updated ticket requirements and story order |
| Epic completion | `bmad-retrospective` → Sofia closes epic | Retro report, ADRs, epic verdict |

---

## 3. ApiHug Overlay Architecture

ApiHug acts as a **workflow overlay** on top of BMad, injecting contract-first rules and review gates at the exact lifecycle points where code is planned, built, and reviewed.

### Active BMad Customization Files (`_bmad/custom/`)
* `_bmad/custom/bmad-create-epics-and-stories.toml`
* `_bmad/custom/bmad-build.toml`
* `_bmad/custom/bmad-code-review.toml`
* `_bmad/custom/bmad-agent-dev.toml`

### Support Documents Loaded by Overrides (`_bmad/custom/`)
* `apihug-implementation-constraints.md`
* `apihug-build-playbook.md`
* `apihug-build-dod-checklist.md`
* `apihug-proto-review-gate.md`
* `apihug-implementation-review-gate.md`
* `apihug-story-template.md`
* `apihug-story-readiness-checklist.md`

### Deep Domain Rules (`_bmad/apihug/rules/`)
* `apihug-proto-api-extension-guide.md`
* `apihug-proto-database-modeling-guide.md`
* `apihug-proto-enum-error-extension-guide.md`
* `apihug-impl-golden-rule.md`
* `apihug-impl-front-vben-guide.md`
* *(Note: `rules.csv` is a lookup index only, not a workflow rule document.)*

---

## 4. Schema-Driven Customization Rules

BMad customizations are strictly schema-driven. Always inspect the target skill's `customize.toml` and override only exposed fields:

1. **File & Scope Separation**
    * Team overrides (committed): `_bmad/custom/<skill>.toml`
    * Personal overrides (gitignored): `_bmad/custom/<skill>.user.toml`
    * Never edit `_bmad/config.toml`, `_bmad/config.user.toml`, or installed skill files.
2. **Table & Field Discipline**
    * Use `[workflow]` for workflow skills and `[agent]` for agent personas.
    * Keep overrides sparse: rely on `persistent_facts`, `activation_steps_prepend`, `activation_steps_append`, and `on_complete` unless the target's `customize.toml` explicitly exposes another field.
    * Never invent fields (e.g., `story_template`). When no scalar field exists, inject a support document via `persistent_facts` or activation steps.
3. **Verify Merged Configuration**
   Run BMad's resolver script after editing any override:
   ```powershell
   # Verify workflow override
   uv run _bmad/scripts/resolve_customization.py --skill .agents/skills/<skill-name> --project-root . --key workflow

   # Verify agent override
   uv run _bmad/scripts/resolve_customization.py --skill .agents/skills/<skill-name> --project-root . --key agent
   ```

---

## 5. ApiHug Delivery Constraints

Every planning, build, and review session must enforce these boundaries:

1. **Resolve Module Wiring First:** Inspect project/module structure before modifying code.
2. **Contract-First Proto Changes:** Design or update `.proto` contracts (API, database modeling, enums, errors) before touching implementation code.
3. **Run `wire` After Proto Edits:** Regenerate artifacts via `wire` immediately after `.proto` changes.
4. **Generated Artifacts Are Read-Only:** Never manually edit generated sources or generated migration outputs.
5. **Layer Discipline:**
    * **Persistence:** Keep query logic inside repository traits, never in `ServiceImpl`.
    * **Business Logic:** Keep business rules in `DomainService` or feature helpers.
    * **Errors:** Use proto-defined business errors and approved ApiHug exception patterns.
    * **Security:** Declare authorization in `.proto` metadata; do not write ad-hoc RBAC checks in handlers/services.
    * **Frontend:** Use generated SDK imports and approved Vben patterns rather than manual HTTP wrappers or duplicated types.
6. **Gate Reviews by Scope:** Run `apihug-proto-review-gate.md` whenever `.proto` files change, and `apihug-implementation-review-gate.md` whenever implementation files change.

---

## 6. Execution Sequences & Hygiene

### Standard Delivery Loops
* **Direct Change:** Start a fresh chat → run `bmad-build` with intent → review result → run `bmad-code-review` if independent scrutiny is needed.
* **Multi-Story Epic:** Plan/slice with Sofia (`bmad-agent-po`) or `bmad-create-epics-and-stories` → run `bmad-build` in a fresh chat per story → verify and close with `bmad-retrospective`.

### Upgrade & Repository Hygiene
* **Upgrade Safety:** Because customizations live under `_bmad/custom/` and `AGENTS.md`, upgrading BMad or ApiHug skills will not overwrite your overrides. After an upgrade, re-run `resolve_customization.py` on active overrides and run `bmad-project-context` (*refresh* or *audit*) to prune stale rules.
* **Artifact Cleanup:** Run a clean build + `wire` after renaming or deleting `.proto` messages/RPCs so stale generated sources are purged, and remove orphaned methods in `ServiceImpl` that no longer match generated interfaces.
