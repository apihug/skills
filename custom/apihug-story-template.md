# Story {{epic_num}}.{{story_num}}: {{story_title}}

Status: ready-for-dev

## Story

As a {{role}},
I want {{action}},
so that {{benefit}}.

## Acceptance Criteria

1. {{testable_acceptance_criterion}}

## Tasks / Subtasks

- [ ] Proto contract work, if applicable. (AC: #)
- [ ] Backend implementation work. (AC: #)
- [ ] Frontend work, if applicable. (AC: #)
- [ ] Unit and integration verification. (AC: #)

## Dev Notes

### ApiHug Constraints

Load `{project-root}/_bmad/custom/apihug-implementation-constraints.md`.

### Project Wiring

- Domain:
- Module:
- Feature:
- Backend required:
- Frontend required:
- Relevant source paths:

### Frontend Execution Hints

- `frontend_sub_modes[]`:
- Vben components and behavior:
- Generated SDK imports:
- UI generation command:

### References

- [Source: docs/...]
- [Source: _bmad/apihug/rules/...]

## ApiHug Implementation Plan

### Proto

- [ ] Create or update feature-scoped API, domain, and infra proto files.
- [ ] Run `./gradlew :{module}:wire`.
- [ ] Run the ApiHug proto review gate and fix CRITICAL findings.

### Backend

- [ ] Fill generated ServiceImpl bodies only.
- [ ] Put query logic in Repository traits.
- [ ] Put non-trivial business rules in DomainService/helpers.
- [ ] Add or update tests.
- [ ] Run test, build, and implementation review gate.

### Frontend

- [ ] Implement scoped pages/components with generated SDK and Vben primitives.
- [ ] Run `./gradlew :{ui_module}:ui`.
- [ ] Run configured frontend checks.

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Completion Notes

### File List

### Change Log
