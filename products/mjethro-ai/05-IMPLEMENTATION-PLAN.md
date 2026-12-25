# 05. Implementation plan

| | |
|---|---|
| Product | MJETHRO-AI |
| Category | Reusable AI agent and orchestration platform |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Proposed plan for review. No dates, staff or budget are committed |
| Implementation status | See [06](06-READINESS-AND-VALIDATION.md) |
| Evidence | Source `main` `dbbb206`; candidate branch `33cf5b9`; proposed foundation plan `3c1fffe` |
| Related | [02 Specifications](02-DESIGN-AND-SPECIFICATIONS.md), [03 Decisions](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-architecture-decisions), [07 Roadmap](07-ROADMAP.md) |

**Contents:** [1 Strategy](#1-implementation-strategy) · [2 Foundation](#2-existing-foundation) · [3 Phases](#3-phases-and-dependencies) · [4 Work packages](#4-work-packages) · [5 Design decisions](#5-design-decisions-and-alternatives) · [6 Traceability](#6-traceability) · [7 Working method](#7-engineering-method) · [8 Open questions](#8-open-questions)

## 1. Implementation strategy

1. **Validate before extending.** Connect the tested platform to one real application, read-only, before adding more agent abilities.
2. **Read, prepare, then change.** Each step increases authority only after the previous one has evidence.
3. **Make records durable before real changes.** Approval and audit cannot depend on one running process.
4. **Measure answers in parallel.** Passing software tests does not show that answers are good.
5. **Generalize from two applications.** Build a shared foundation from proven needs, and test it with a second application.
6. **Add infrastructure on evidence.** Hybrid search, model routing and complex workflow engines need a measured reason.

## 2. Existing foundation

Tested on `main`: conversation runtime, skills, context, provider access and cost control, governed knowledge, tool gateway, capability registry, grounding, approval logic, files, workflow drafts, release control and evaluation tools. The candidate adds the first CASMIQ connector, signed turns, personas and presentation. The status and evidence are in [06](06-READINESS-AND-VALIDATION.md#2-readiness-matrix).

## 3. Phases and dependencies

```mermaid
flowchart LR
    subgraph P1["Phase 1: Prove"]
        WP1["WP-01<br/>Consolidate candidate"]
        WP2["WP-02<br/>CASMIQ read-only"]
        WP4["WP-04<br/>Live evaluation"]
    end
    subgraph P2["Phase 2: Control"]
        WP3["WP-03<br/>Durable approval and audit"]
        WP5["WP-05<br/>JANE release"]
        WP7["WP-07<br/>Operations and security"]
    end
    subgraph P3["Phase 3: Share"]
        WP6["WP-06<br/>Shared foundation"]
        WP8["WP-08<br/>Retrieval quality"]
    end
    subgraph P4["Phase 4: Extend"]
        WP9["WP-09<br/>Workflow execution"]
        WP10["WP-10<br/>Documents and reports"]
        WP11["WP-11<br/>Pilot and product release"]
        WP12["WP-12<br/>Specialist agents"]
    end
    WP1 --> WP2
    WP1 --> WP4
    WP2 --> WP3
    WP4 --> WP5
    WP2 --> WP5
    WP3 --> WP7
    WP3 --> WP11
    WP5 --> WP11
    WP7 --> WP11
    WP3 --> WP6
    WP4 --> WP8
    WP6 --> WP9
    WP3 --> WP9
    WP6 --> WP10
    WP9 --> WP12
```

*Phases show dependency, not dates. WP-03 design and WP-04 can begin while WP-02 waits for CASMIQ. WP-11 can follow Phase 2 without waiting for Phase 4.*

## 4. Work packages

### WP-01 Consolidate the candidate

| | |
|---|---|
| Objective | Bring reviewed candidate work to `main` without mixing unapproved behavior into releases |
| Existing foundation | Candidate with 1,496 passing tests |
| Required components | CASMIQ turns and connector, persona, routing, drafts, presentations, sign-in |
| Activities | Divide by function if review is too large; review contracts and security; update source documents; run the full suite |
| Dependencies | Owner review |
| Technical approach | Keep draft playbooks inactive; enable features by environment |
| Deliverables | Merged, documented changes |
| Testing | Full regression, page and contract tests |
| Acceptance criteria | `main` passes; every new capability has a registry state; no draft is active |
| Risks and unresolved decisions | Large change set; whether tester accounts belong in the product |

### WP-02 CASMIQ read-only integration

| | |
|---|---|
| Objective | Answer with real staging records under the user's permission |
| Existing foundation | Connector, signed-turn contract and 16 candidate read capabilities, tested with a simulated server |
| Required components | CASMIQ delegation and endpoints, key management, contract tests |
| Activities | Agree contract; connect staging; test permission, expiry, versions and outages; record evidence; enable capabilities one by one |
| Dependencies | WP-01; CASMIQ team |
| Technical approach | Short-lived delegated authority; read first; application checks every record |
| Deliverables | Verified connection, capability evidence, support procedure |
| Testing | Allowed, denied, cross-organization, expired, incompatible, slow and unavailable cases |
| Acceptance criteria | [Integration readiness](03-ARCHITECTURE-AND-TECHNOLOGY.md#46-integration-readiness) items 1 to 4 and 7 |
| Risks and unresolved decisions | Contract changes on either side; amount of personal data sent to a model provider |

### WP-03 Durable approval and audit

| | |
|---|---|
| Objective | Preserve and complete controlled changes reliably |
| Existing foundation | Exact approval, repeated checks and unknown outcome in the runtime |
| Required components | Durable store, approval screen or CASMIQ confirmation, linked audit |
| Activities | Choose store; define states and retention; build screen; test restart and concurrency; add duplicate protection with CASMIQ |
| Dependencies | WP-02 for real changes; design can start earlier |
| Technical approach | Atomic state changes; idempotency key or version check at the application |
| Deliverables | Durable approval, user interface, audit record |
| Testing | Double click, two tabs, restart, expiry, lost answer, changed record |
| Acceptance criteria | One approval gives at most one change; every state survives restart; the user can inspect all values |
| Risks and unresolved decisions | Where approval appears; how to resolve unknown outcomes |

### WP-04 Live quality evaluation

| | |
|---|---|
| Objective | Establish a truthful baseline for answer quality, safety, language, time and cost |
| Existing foundation | Evaluation tool, assistant, retrieval, continuity, JANE and conversation sets |
| Required components | Approved spending limit, reviewers, scoring guide |
| Activities | Review cases; run selected models; judge blindly where possible; record failures; set thresholds |
| Dependencies | WP-01 for candidate behavior; can start on `main` |
| Technical approach | Separate automatic checks from judgement; same cases for each model |
| Deliverables | Versioned report and regression set |
| Testing | English, Filipino, Taglish, missing data, conflicting data, hostile content |
| Acceptance criteria | Results contain sample, version, date, cost and reviewer; thresholds are agreed |
| Risks and unresolved decisions | Reviewer consistency; model changes by providers |

### WP-05 JANE release

| | |
|---|---|
| Objective | Make JANE an approved specialist agent rather than a name on the preview |
| Existing foundation | Draft profile, imported draft knowledge, 18 candidate playbooks, evaluation set |
| Required components | Reviewed expertise, tone, limits and release record |
| Activities | Review knowledge and playbooks; test the profile; compare it with the companion agent; approve or revise |
| Dependencies | WP-02, WP-04; real estate reviewer |
| Technical approach | Release the profile, knowledge and model as one checked combination |
| Deliverables | Approved JANE release for a controlled environment |
| Testing | Sales tasks, property facts, legal and financial limits, tone, escalation |
| Acceptance criteria | Named approval; no critical failure; improvement over the companion on JANE cases |
| Risks and unresolved decisions | Outdated property or legal information; overconfident tone |

### WP-06 Shared foundation

| | |
|---|---|
| Objective | Support several applications without mixing knowledge, memory or authority |
| Existing foundation | Application scopes, packs, capability registry |
| Required components | Application-separated memory, organization entitlements, publication contract, durable store |
| Activities | Decide ownership and store; migrate; define package; connect a small second application |
| Dependencies | WP-03; owner decisions |
| Technical approach | Central coordination, decentralized knowledge ownership; database rules in addition to service checks |
| Deliverables | Foundation release and onboarding guide for applications |
| Testing | Isolation across users, organizations and applications; migration and rollback |
| Acceptance criteria | Second application needs no core change and sees no CASMIQ data |
| Risks and unresolved decisions | Building too much before the second application; ownership effort |

### WP-07 Security, privacy and operations

| | |
|---|---|
| Objective | Make the service supportable for real users |
| Existing foundation | Access controls, safe files, limits, preview runbook |
| Required components | Production identity, encryption, retention, monitoring, backup and restore |
| Activities | Threat and privacy review; close findings; define service objectives; load and restore tests; incident procedure |
| Dependencies | WP-03; deployment decision |
| Technical approach | Shared state before multiple instances; no sensitive content in logs |
| Deliverables | Reviewed controls, alerts, recovery record |
| Testing | External security test, load, failover, restore |
| Acceptance criteria | No unresolved critical finding; recovery target demonstrated |
| Risks and unresolved decisions | Provider data terms; hosting region; retention periods |

### WP-08 Retrieval quality

| | |
|---|---|
| Objective | Find correct knowledge despite paraphrase and mixed language |
| Existing foundation | Governed lexical search; 21-case and 53-case suites |
| Required components | More queries; optional semantic index and reranker |
| Activities | Analyze misses; improve content and synonyms; compare hybrid options |
| Dependencies | WP-04 |
| Technical approach | Keep access filter before ranking in every option |
| Deliverables | Comparison and decision |
| Testing | Recall, precision, conflicts, time, cost, isolation |
| Acceptance criteria | Added technology improves agreed cases without weaker access control |
| Risks and unresolved decisions | Embedding provider, language quality, extra operation |

### WP-09 Workflow execution

| | |
|---|---|
| Objective | Run approved multi-step work reliably |
| Existing foundation | Workflow draft, simulator, plan contract, micro-action catalog |
| Required components | Durable executor, timers, human tasks, recovery |
| Activities | Compare a small executor, Workflow Studio and an existing engine; test one read-only process; then one approved change |
| Dependencies | WP-03, WP-06, workflow ownership decision |
| Technical approach | Durable state outside the model; one approval for each change |
| Deliverables | Decision record and first executable workflow |
| Testing | Restart, cancellation, duplicate events, partial failure |
| Acceptance criteria | A process resumes without repeating a completed change |
| Risks and unresolved decisions | Two competing workflow products |

### WP-10 Documents and reports

| | |
|---|---|
| Objective | Use generated documents and official reports in business work |
| Existing foundation | File reading and three generation templates |
| Required components | Document storage, template approval, reporting contract, OCR package |
| Activities | Enable one template; connect storage; agree metric contract; test OCR and licenses |
| Dependencies | WP-06; Report Studio contract for reports |
| Technical approach | Application calculates official values; agent explains or fills approved templates |
| Deliverables | One document workflow and one report explanation |
| Testing | Exact values, formats, permissions, scanned files |
| Acceptance criteria | Every figure matches its authoritative source |
| Risks and unresolved decisions | Template ownership; OCR license conditions |

### WP-11 Pilot and product release

| | |
|---|---|
| Objective | Learn whether the product helps real users, safely |
| Existing foundation | Synthetic preview and evaluation tools |
| Required components | Pilot organization, consent, support, baseline |
| Activities | Select tasks; train users; observe; correct; decide on release |
| Dependencies | WP-03, WP-05, WP-07 |
| Technical approach | Small group, limited capabilities, simple stop control |
| Deliverables | Pilot report and release decision |
| Testing | Usability, quality, reliability, value and cost |
| Acceptance criteria | Agreed thresholds and user outcomes; owner decision |
| Risks and unresolved decisions | Too little use for a conclusion; support capacity |

### WP-12 Specialist agent delegation

| | |
|---|---|
| Objective | Use several agents only where they improve results |
| Existing foundation | Three draft delegate profiles and strict subset rule |
| Required components | Executor, shared budget, result validation |
| Activities | Compare one agent with a coordinator and one read-only specialist |
| Dependencies | WP-04, WP-09 |
| Technical approach | Minimum context, bounded depth, structured result |
| Deliverables | Experiment report; prototype if justified |
| Testing | Permission, cost, conflicting results, quality |
| Acceptance criteria | Measured improvement that justifies additional cost and complexity |
| Risks and unresolved decisions | Complexity without user benefit |

## 5. Design decisions and alternatives

The accepted and proposed decisions, with alternatives and consequences, are in [03, section 6](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-architecture-decisions). These decisions affect the plan now:

| Decision needed | Options | Recommendation | Needed by |
|---|---|---|---|
| How to merge the candidate | One change; several reviewed changes | Several if reviewers cannot assess it as one | WP-01 |
| First place for approval | MJETHRO-AI panel; CASMIQ form | CASMIQ form first, because its rules and controls already exist | WP-03 |
| Durable store | SQLite extension; PostgreSQL | PostgreSQL if a second instance or application is confirmed | WP-03, WP-06 |
| Workflow executor | Small internal; Workflow Studio; existing engine | Decide after one bounded process test | WP-09 |
| Order of pilot and foundation | Pilot first; foundation first | Pilot path first; build only foundation items it needs | After WP-02 |

These recommendations come from this documentation review. They need owner approval.

## 6. Traceability

| Requirement | Capability | Architecture | Flow | Validation | Plan | Roadmap |
|---|---|---|---|---|---|---|
| Grounded conversation | CAP-01, 04, 05 | [03, 2.2](03-ARCHITECTURE-AND-TECHNOLOGY.md#22-layers-and-components) | [04, 3.1](04-PROCESS-AND-DESIGN-FLOWS.md#31-user-request-processing) to 3.4 | Demo 1; G-04 | WP-04 | Short term |
| Controlled agent release | CAP-02, 03 | [03, 2.5](03-ARCHITECTURE-AND-TECHNOLOGY.md#25-configuration-architecture) | [04, 4.2](04-PROCESS-AND-DESIGN-FLOWS.md#42-agent-selection-and-configuration), 7.1 | Lifecycle tests; G-05 | WP-05 | Short term |
| Model choice and cost limit | CAP-06 | AD-04, AD-05 | [04, 3.5](04-PROCESS-AND-DESIGN-FLOWS.md#35-model-selection-and-inference) | Metering tests | WP-04 | Short, long term |
| Governed knowledge | CAP-07 | AD-07 to AD-09 | [04, 5.1](04-PROCESS-AND-DESIGN-FLOWS.md#51-knowledge-lifecycle) | Retrieval suites; G-10 | WP-06, WP-08 | Medium term |
| Consented memory | CAP-08 | [03, 2.4](03-ARCHITECTURE-AND-TECHNOLOGY.md#24-data-architecture) | [04, 5.3](04-PROCESS-AND-DESIGN-FLOWS.md#53-memory) | Demo 4; G-06 | WP-06 | Short term |
| No unauthorized tool use | CAP-09, 10 | [03, 5](03-ARCHITECTURE-AND-TECHNOLOGY.md#5-security-and-reliability) | [04, 3.6](04-PROCESS-AND-DESIGN-FLOWS.md#36-tool-authorization-and-validation) | Demo 3 | WP-02 | Short term |
| Human control of changes | CAP-11 | AD-10, AD-11 | [04, 3.7](04-PROCESS-AND-DESIGN-FLOWS.md#37-approval-and-execution-of-a-change) | Demo 2; G-02, G-03 | WP-03 | Short, medium term |
| Safe file use | CAP-12 | [03, 5.2](03-ARCHITECTURE-AND-TECHNOLOGY.md#52-controls) | [04, 5.5](04-PROCESS-AND-DESIGN-FLOWS.md#55-files) | File tests; G-11 | WP-10 | Medium term |
| Verified documents and reports | CAP-13 | [03, 4.4](03-ARCHITECTURE-AND-TECHNOLOGY.md#44-workflow-studio-and-report-studio) | 04, 5.4 | Office tests; G-11 | WP-10 | Medium term |
| Reusable procedures | CAP-14 | AD-16 | [04, 7.5](04-PROCESS-AND-DESIGN-FLOWS.md#75-business-process-execution) | Simulation tests; G-08 | WP-09 | Medium term |
| Embedded application help | CAP-15, 16 | [03, 4.2](03-ARCHITECTURE-AND-TECHNOLOGY.md#42-casmiq) | [04, 6.3](04-PROCESS-AND-DESIGN-FLOWS.md#63-turn-from-casmiq) | Candidate tests; G-01 | WP-01, WP-02 | Short term |
| Explainable operation | CAP-17 | [03, 5.4](03-ARCHITECTURE-AND-TECHNOLOGY.md#54-monitoring-and-performance) | [04, 3.10](04-PROCESS-AND-DESIGN-FLOWS.md#310-audit-and-monitoring) | Trace tests; G-02, G-09 | WP-03, WP-07 | Short term |
| Evidenced recommendations | CAP-18 | 03, 3.2 | [04, 8.1](04-PROCESS-AND-DESIGN-FLOWS.md#81-jane-prepares-an-agent-for-a-viewing) | G-04 | WP-04, WP-05 | Short, long term |
| Bounded delegation | CAP-19 | 03, 2.8 | [04, 6.5](04-PROCESS-AND-DESIGN-FLOWS.md#65-agent-delegation) | None yet | WP-12 | Long term |
| Reuse by several applications | CAP-20 | AD-14, AD-15 | [04, 8.5](04-PROCESS-AND-DESIGN-FLOWS.md#85-a-service-application-uses-another-agent) | None yet; G-06, G-07 | WP-06 | Medium term |

## 7. Engineering method

- Agree the contract before two teams implement it.
- Assign work by contract boundary to avoid conflicting edits.
- Add a test for permission denial and failure, not only success.
- Do not call a specification an implementation.
- Keep activation separate from code: merged code can remain disabled.
- Update [06](06-READINESS-AND-VALIDATION.md) from evidence at the end of each package.

## 8. Open questions

1. Who owns each work package and which capacity is available?
2. Is a pilot organization identified?
3. Which spending limit applies to live evaluation?
4. Which decisions can the product owner delegate?
