# ApiHug Story Readiness Checklist

- [ ] Status is `ready-for-dev`.
- [ ] User value and testable acceptance criteria are clear.
- [ ] Tasks are ordered by dependency and reference acceptance criteria.
- [ ] Domain, module, feature, source paths, and frontend applicability are identified.
- [ ] Proto, backend, frontend, testing, and review-gate work is explicit where applicable.
- [ ] Story references the implementation constraints and relevant deep guides.
- [ ] No request `page`, `size`, or `sort` fields are suggested.
- [ ] No API-to-domain proto import is suggested.
- [ ] No generated-source edits, manual ServiceImpl/repository creation, ServiceImpl query logic, Java RBAC, `builder.done()`, raw business exceptions, in-memory pagination, or raw frontend HTTP is suggested.
- [ ] Frontend work includes `frontend_sub_modes[]`, Vben behavior, generated SDK, and UI generation.
