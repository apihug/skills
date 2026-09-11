# ApiHug Build Definition Of Done

- [ ] All story tasks are complete and tied to acceptance criteria.
- [ ] Project wiring came from `docs/project.yaml` and `hope-wire.json`.
- [ ] Proto changes ran `./gradlew :{module}:wire`.
- [ ] Proto review gate ran and has no unresolved CRITICAL findings.
- [ ] Generated sources and `_full.xml` migrations were not edited.
- [ ] ServiceImpl, Repository trait, and DomainService responsibilities are correctly separated.
- [ ] Business errors, security, and pagination follow ApiHug constraints.
- [ ] Required unit and integration tests pass.
- [ ] `./gradlew :{module}:test` and `./gradlew :{module}:build` pass for backend work.
- [ ] Frontend uses generated SDK/Vben patterns and UI generation when applicable.
- [ ] Implementation review gate ran and has no unresolved CRITICAL findings.
- [ ] File List, Completion Notes, and phase markers are complete.
- [ ] Story/spec status is `review` and sprint status is updated when present.
