# 07. Roadmap

| | |
|---|---|
| Product | MJETHRO-AI |
| Category | Reusable AI agent and orchestration platform |
| Document version | 1.0 (replaces the earlier `ROADMAP.md`) |
| Revision date | 2026-12-25 |
| Document status | Current; direction, not a delivery commitment |
| Implementation status | See [06](06-READINESS-AND-VALIDATION.md) |
| Evidence | Source `main` `dbbb206`; candidate branch `33cf5b9`; proposed foundation plan at `3c1fffe` |
| Related | [05 Plan](05-IMPLEMENTATION-PLAN.md), [03 Decisions](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-architecture-decisions) |

**Contents:** [1 Position](#1-current-position) · [2 Levels of certainty](#2-levels-of-certainty) · [3 Short term](#3-short-term) · [4 Medium term](#4-medium-term) · [5 Long term](#5-long-term) · [6 Releases](#6-product-releases) · [7 Technology evolution](#7-technology-evolution) · [8 Measurement](#8-measurement-and-review) · [9 Open questions](#9-open-questions)

No dates are given because none has been committed. Horizons describe order: short term is needed for the next release, medium term depends on it, long term depends on evidence from use.

## 1. Current position

MJETHRO-AI is a tested development preview. Its core runtime and controls exist, with synthetic business data. The first application connection is built on a candidate branch against a simulated CASMIQ. Two matters decide what comes next: validating that connection with the real CASMIQ, and making approvals, traces and identity durable enough for real use.

## 2. Levels of certainty

| Level | Meaning |
|---|---|
| **Committed** | Accepted direction with an adopted decision. It does not imply a date |
| **Proposed** | Designed or planned; needs an owner decision |
| **Research** | Needs an experiment before it can be planned |
| **Speculative** | A possible future; no plan |

```mermaid
flowchart LR
    NOW["Now<br/>Tested preview,<br/>synthetic data"] --> A["Trusted connection<br/>real CASMIQ, read-only"]
    A --> B["Controlled changes<br/>durable approval"]
    B --> C["JANE pilot"]
    A --> D["Shared foundation<br/>second application"]
    C --> E["Workflows and<br/>specialist agents"]
    D --> E
    E --> F["Wider ecosystem"]
```

*Proposed order.*

## 3. Short term

| Objective | Innovation | Level | Exit evidence |
|---|---|---|---|
| Review and merge the candidate, or split it | CAP-16, CAP-03 | Committed direction | Reviewed change, passing suites on `main` |
| Verify CASMIQ delegation and reads on a real staging system | A, E in [01](01-PURPOSE-AND-VISION.md#31-primary-innovations) | Committed direction | Denied, expired, cross-organization and unavailable cases pass |
| Make approvals, traces and audit durable | C | Proposed next step | Survive restart; end-to-end record |
| Provide an approval screen | C | Proposed next step | User can inspect, approve and reject the exact change |
| Run live answer evaluation in English, Filipino and Taglish | D | Proposed next step | Recorded results with human review |
| Decide JANE's profile, knowledge and playbooks | G | Committed direction | Named reviewer and recorded decision |
| Separate personal memory by application | D | Proposed; required before a second application | Isolation tests |

## 4. Medium term

| Objective | Innovation | Level | Depends on |
|---|---|---|---|
| First controlled changes in CASMIQ | C | Committed direction | Durable approval, duplicate protection |
| JANE pilot with a small group | A to G | Proposed | Security, privacy and quality gates |
| Shared relational storage and several instances | Foundation | Proposed | Owner decision |
| Application-owned knowledge publication | D, E | Proposed | Package standard and owners |
| Hybrid retrieval | D | Research, then proposed | A measured improvement over the baseline |
| Durable workflow execution | F | Proposed | Decision on the executor |
| Document generation in a business process | F | Proposed | Enabled capability and document storage |
| Connect a second application | E | Proposed | Shared foundation |

## 5. Long term

| Direction | Level |
|---|---|
| Specialist agents that delegate with smaller permissions | Research |
| Model routing by task, quality and cost | Research |
| Agent and skill authoring for approved organizations | Proposed later |
| Voice conversation | Speculative |
| Predictive scoring with explainable, consented data | Speculative |
| Third-party developer program | Speculative |
| Other industries | Speculative |

## 6. Product releases

### 6.1 Release stages

Each stage passes the gate before the next. Earlier public documentation used the stages Discovery, Design, Prototype, Integration, Pilot and Release; the table keeps them.

| Release | Stage | Objective | Milestones | Dependencies | Readiness criteria |
|---|---|---|---|---|---|
| **Development preview** (current) | Prototype | Prove runtime and controls | Repeatable scenarios with stated limits | None | Automated tests pass; synthetic data only |
| **Integration preview** | Integration | Read real staging data as the user | Delegated identity, contract, denied cases | CASMIQ endpoints | [Integration readiness](03-ARCHITECTURE-AND-TECHNOLOGY.md#46-integration-readiness) items 1 to 4 and 7 |
| **Controlled actions preview** | Integration | First approved changes | Approval screen, durable audit, duplicate protection | Integration preview | Items 5 and 6; refusal and recovery tests |
| **Pilot** | Pilot | Learn from a small real group | Baseline, support, privacy decision | JANE approval | All items; agreed quality threshold |
| **General release** | Release | Supported product | Documentation, support, security, version | Pilot results | Owner accepts evidence |

### 6.2 Versioning

- Product releases use tags of the form `mjethro-ai-vMAJOR.MINOR.PATCH`.
- Agents, skills, knowledge, contracts and evaluation sets keep separate versions. A release lists the combination.
- An incompatible contract change needs a new major contract version and a period in which both work.
- Internal names from MIA stay supported during a staged change, then are removed.

No product release tag exists in this repository. See [releases](releases/README.md).

## 7. Technology evolution

| Area | Now | Next evidence | Possible later |
|---|---|---|---|
| **AI models** | Selected by configuration or user | Live comparison on the same cases | Routing by task |
| **Agent design** | One general agent; draft JANE profile | Reviewed JANE release | Specialist agents |
| **Retrieval** | Words | Misses found in 53-case suite and mixed-language tests | Hybrid search and reranking |
| **Memory** | User-approved personal items | Separation by application, usefulness test | Shared team memory with consent |
| **Integration** | Synthetic; CASMIQ candidate | Real staging test | Several applications |
| **Workflow** | Draft and simulate | Durable executor decision | Scheduled and event-based tasks |
| **Reporting** | None | Contract with a reporting product | Explained and assisted reports |
| **Learning** | Corrections create new versions | Measure reuse | Suggested improvements, always reviewed |
| **Human and AI cooperation** | Approval of one change | Approval screen test | Batch and delegated approval by policy |

## 8. Measurement and review

Track task success, accuracy, reliability, latency, user effort and cost. Define the baseline, sample, target and observed result separately. The metrics are in [06](06-READINESS-AND-VALIDATION.md#7-success-metrics). Review the roadmap after each release stage, and when evidence contradicts an assumption.

Dependencies that need confirmation before any date is assigned: product owner, application contracts, data availability, engineering capacity, reviewers and pilot participants.

## 9. Open questions

1. Is the next priority the CASMIQ pilot or the shared foundation, if capacity allows only one?
2. The source holds several milestone schemes. Which one will be authoritative?
3. Who can approve each release stage?
4. What result would justify stopping or changing a direction?
