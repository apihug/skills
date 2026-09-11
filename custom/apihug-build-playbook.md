# ApiHug Build Playbook

This playbook adapts `bmad-build` to ApiHug contract-first work.

## Wiring

Before code changes, load `docs/project.yaml`, the selected module's `hope-wire.json`, and relevant files under `{project-root}/_bmad/apihug/rules/`.
Resolve `domain`, `module_path`, `module_gradle_module`, frontend applicability, package paths, proto paths, Java paths, trait paths, and UI paths.
Halt when backend work is required but project or module wiring is unavailable.

## Phase Order

1. Resolve wiring and detect the current phase from story/spec tasks and phase markers.
2. Complete proto tasks and run wire.
3. Run the proto review gate; fix all CRITICAL findings.
4. Implement backend tasks in ServiceImpl, Repository traits, and DomainService ownership boundaries.
5. Run tests, build, and the implementation review gate; fix all CRITICAL findings.
6. Implement frontend tasks when enabled, run UI generation and configured checks.
7. Validate the Definition of Done and prepare for `bmad-code-review`.

Only update allowed story tracking sections: task checkboxes, status, Dev Agent Record, File List, Change Log, and approved frontmatter.
