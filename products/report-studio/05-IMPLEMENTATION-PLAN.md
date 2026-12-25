# 05 — Implementation plan
Status: proposed work packages; no delivery commitments.

## Discovery and extraction
Inspect authorized CASMIQ source and map report routes/screens, query services, domain models, filters, permissions, exports, tests and existing separation preparations. Record revision and evidence privately where necessary. Classify components as reuse, adapt, generalize or replace. Establish baseline reports and regression fixtures before refactoring.

## Work packages
| Package | Deliverable | Acceptance gate |
|---|---|---|
| WP1 / RS-01,08 | Catalog and host adapter contract | One existing report mapped without leaking domain assumptions |
| WP2 / RS-03,04 | Typed definitions, validator, deterministic executor | Fixture totals match independent expected results; unauthorized requests fail |
| WP3 / RS-02,05 | Visual designer and accessible rendering | User builds and saves a supported report without code |
| WP4 / RS-06 | MJETHRO-AI adapter and clarification | Valid structured intent; ambiguous requests clarified; no invented totals |
| WP5 / RS-07 | Scheduled execution and delivery, if prioritized | Recipient access rechecked; failure and duplicate handling tested |
| WP6 / RS-08 | Portability and extraction assessment | Second domain adapter demonstrates reusable contract; deployment decision reviewed |

## Engineering approach
Incremental migration behind stable interfaces; preserve existing report behavior; use synthetic fixtures and contract tests. Introduce feature flags or parallel execution only where appropriate. Define rollback and compatibility before switching production paths. Separate product repository creation from service deployment decision.

## Dependencies and open questions
Confirm existing code boundaries, data access policy, metric ownership, frontend reuse, AI integration readiness, reporting workload and engineering capacity. Decide whether report definitions are portable across tenants, how custom metrics are governed, and whether exports or scheduling are MVP scope. Maintain traceability to RS IDs and validation gates. No application changes are made by this documentation initiative.