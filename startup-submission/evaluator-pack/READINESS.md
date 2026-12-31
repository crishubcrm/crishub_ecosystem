# Product maturity and technical readiness

| | |
|---|---|
| **Documentation date** | 31 December 2026 |
| **Source revision** | CASMIQ `main` `ff5b3f40` |
| **Classification** | Staging MVP with sample data. Evaluation and pilot preparation. Not commercial production |

## Maturity labels used in this pack

| Label | Meaning |
|---|---|
| Development preview | Exists in a separate product or preview site. Not a CASMIQ customer feature |
| Synthetic demonstration | Visible with made-up companies and people |
| Controlled pilot | Supervised use with an agreed baseline. **Not started** |
| Commercial production | Paying customer use. **Not claimed** |

## Technical readiness

| Area | Statement | Evidence |
|---|---|---|
| Application | Modular monolith: Laravel API and React browser application | Source `main` `ff5b3f40`; [architecture](../../products/casmiq/03-ARCHITECTURE-AND-TECHNOLOGY.md) |
| Isolation | One installation and database per company; organization context required | Design decision in source; public architecture summary |
| Access control | Roles, data scope, workspaces, fail-closed authorization | Source and [02](../../products/casmiq/02-DESIGN-AND-SPECIFICATIONS.md) |
| Audit | Important changes are recorded | Source |
| Tests | 31 December 2026 SQLite run on `ff5b3f40`: 4,527 tests, 4,449 passed, 77 skipped, 1 failed (MySQL driver absent in the documentation environment). Not MySQL verification | [06](../../products/casmiq/06-READINESS-AND-VALIDATION.md) |
| CI | No GitHub Actions CI in the product repository | Product operating contract |
| Hosting | Public hosts answer. Host internals are not published here | Live check 31 December 2026 |
| Backup restore on the target host | Not proven in this edition | Earlier readiness gates |
| Legal | Pages exist. Live API reported counsel not reviewed | Live legal API, 31 December 2026 |
| AI | JANE live path is off by default. No claim that a model answers CASMIQ users in ordinary demonstration use | Source module flag; preview site |

## Gates before real customer data

These remain open unless a later owner record closes them:

1. One frozen revision with complete results on the target database engine.
2. Restore demonstrated on the target host.
3. Monitoring that reaches a named person.
4. Working mail for invitations and recovery.
5. Privacy notice, agreement and retention approved by counsel.
6. Live provider verification, or a pilot that uses forms and import only.
7. A baseline measurement and a support contact.

## Honest limits

- No measured customer result.
- No published price list on the public site.
- No tagged release.
- Staging and `app.casmiq.uk` revisions were not confirmed as identical to `ff5b3f40`.
- `app.casmiq.uk` health reported degraded on 31 December 2026.
