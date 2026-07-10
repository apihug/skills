# BMAD Method Integration with ApiHug

The BMAD Method (BMM) is a core module of the BMAD Ecosystem, designed to implement best practices in context engineering and planning. By providing clear, structured context, it enables AI agents to perform optimally throughout the development process.

ApiHug is a premier contract-first enterprise Java platform framework. During development, it leverages the BMAD methodology and seamlessly integrates its optimized workflows into the ApiHug development lifecycle.

## Entire Workflow

This optimized workflow guides you through a swift, professional development experience, combining the strengths of BMAD and ApiHug to accelerate your projects.
Since BMAD [6.0](https://docs.bmad-method.org/roadmap/) all move to skill Architecture

| Phase          | Workflow                              | Purpose                                                          | Produces                             |
|----------------|---------------------------------------|------------------------------------------------------------------|--------------------------------------|
| Analysis       | `apihug-docs-readme`                  | Generate docs governance portal (layers, baselines, rules)       | `docs/README.md`                     |
| Analysis       | `bmad-product-brief`                  | Capture strategic vision                                         | `product-brief.md`                   |
| Plan           | `bmad-create-prd`                     | Define requirements (FRs/NFRs)                                   | `PRD.md`                             |
| Plan           | `apihug-domain-strategic-design`        | Define macro domains, bounded contexts, and context map          | `context-map.md`                     |
| Solutioning    | `bmad-create-architecture`            | Make technical decisions explicit                                | `architecture.md` with ADRs          |
| Solutioning    | `apihug-domain-tactical-design`         | Refine one macro domain into tactical design documents           | `domains/<domain>/tactical-design.md` + `01~06` |
| Solutioning    | `bmad-create-ux-design`               | (Optional)Guidance through realizing the plan for your UX        | `ux-spec.md`                         |
| Solutioning    | `bmad-create-epics-and-stories`       | Break requirements into implementable work                       | Epic files with stories              |
| Solutioning    | `bmad-check-implementation-readiness` | Gate check before implementation                                 | PASS/CONCERNS/FAIL decision          |
| Implementation | `bmad-sprint-planning`                | Initialize tracking (once per project to sequence the dev cycle) | `sprint-status.yaml`                 |
| Implementation | `bmad-create-story`                   | Prepare next story (ApiHug via `_bmad/custom` overlay)           | `story-[slug].md`                    |
| Implementation | `bmad-dev-story`                      | Implement the story (ApiHug via `_bmad/custom` overlay)          | Working code + tests                 |
| Implementation | `bmad-code-review`                    | Peer review + ApiHug proto/impl compliance overlay               | Approved or changes requested        |
| Implementation | `bmad-correct-course`                 | Handle significant mid-sprint changes                            | Updated plan or re-routing           |
| Implementation | `bmad-retrospective`                  | Review after epic completion                                     | Lessons learned                      |

BMAD [Workflow Map](https://docs.bmad-method.org/reference/workflow-map/)

## ApiHug customize overlay (create / dev / code-review)

Story create, implement, and peer review use stock BMAD skills — **not** separate `apihug-*-story` / `apihug-*-review` skills:

| Invoke | ApiHug behavior from |
|--------|----------------------|
| `bmad-create-story` | `_bmad/custom/bmad-create-story.toml` + template/checklist |
| `bmad-dev-story` | `_bmad/custom/bmad-dev-story.toml` + `apihug-dev-playbook.md` + proto/impl **gates** |
| `bmad-code-review` | `_bmad/custom/bmad-code-review.toml` + same gates as final compliance pass |

Mid-dev gates (not separate skills): `apihug-proto-review-gate.md`, `apihug-impl-review-gate.md`.  
Do **not** map these onto `bmad-review-adversarial-general` / `bmad-review-edge-case-hunter` — those remain generic hunter layers inside code-review.  
Shared L1 constraints: `_bmad/custom/apihug-impl-constraints.md`.  
Deep guides install to `_bmad/apihug/rules/`. See [How to Customize BMad](https://docs.bmad-method.org/how-to/customize-bmad/).

## Project Context

The `project-context.md` file, located at `{project-root}/docs/project-context.md`, serves as your project's implementation guide for AI agents. Similar to a “constitution” in other development systems, it documents the rules, patterns, and preferences that ensure consistent code generation across all workflows (see [Project Context](https://docs.bmad-method.org/explanation/project-context/)). 

For existing projects, you can generate this file by running the `bmad-generate-project-context` workflow.


## Reference

1.  About BMAD: https://docs.bmad-method.org/             
2.  GitHub: https://github.com/bmad-code-org/BMAD-METHOD/  
3.  Invoke the `bmad-help` skill in your IDE Agent to get started    
