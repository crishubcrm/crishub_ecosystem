# Report Studio — Master context
Revision: 2026-12-25 | Status: initial proposed design; not deployed.

## Mandate
Build a reusable reporting and analytics product, initially embedded in CASMIQ. The founder confirms the CASMIQ codebase has been prepared for eventual separation; the actual seams and implementation must be verified. No separate Report Studio source repository exists yet. The private [CASMIQ source](https://github.com/crishubcrm/realstate_crm_saas) is an authorized-access reference, not material to mirror publicly.

## Product thesis
Business users should be able to turn questions into trustworthy, reusable reports without a developer for every variation. Report Studio owns report definitions, semantic interpretation, governed execution and presentation; host applications own business records, domain semantics and authoritative access policy. MJETHRO-AI may translate questions and explain results; JANE is a proposed conversational entry point in CASMIQ, not the reporting engine. Workflow Studio may supply execution events or trigger approved report delivery. These integrations are proposed.

## Design principles
Separate domain datasets from reusable engine; deterministic calculations rather than LLM-generated numbers; explicit metric definitions and time boundaries; permissions at execution and export; accessible visual and tabular output; reproducible results with definition version and data freshness; clear ambiguity resolution; progressive extraction rather than premature microservices.

## Capability map
RS-01 semantic catalog; RS-02 visual designer; RS-03 definition lifecycle; RS-04 governed query and calculation; RS-05 visualization and export; RS-06 natural-language report generation and interpretation; RS-07 scheduling and distribution; RS-08 host integration and portability. All are proposed scope pending evidence, not a claim of implementation.

## Documentation mandate
The seven numbered documents are authoritative design categories. Expand each capability recursively across purpose, specification, architecture, flows, implementation, validation and roadmap. Preserve source-backed findings separately from proposed requirements. Include executive and detailed Mermaid diagrams, IPO models, examples, decisions, alternatives, and acceptance criteria. Use public-safe evidence and synthetic examples. Do not impose page limits; derive marketing white papers and startup submissions later.

## Investigation agenda
Inspect existing report screens, report definitions, query services, filters, permissions, exports, tests, integration boundaries and extraction preparations in the authorized CASMIQ repository. Map each to RS identifiers; record revision, evidence, limitations and whether reuse, adaptation or replacement is appropriate. Do not copy private code or internal implementation details without disclosure approval. No application code changes are requested.

See [documentation index](README.md).