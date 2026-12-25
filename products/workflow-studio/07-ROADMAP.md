# 07. Roadmap

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Proposed direction; not a commitment |
| Implementation status | Direction. Only section 1 and the "Current" rows describe existing work |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Related | [01 Vision](01-PURPOSE-AND-VISION.md#7-long-term-vision), [05 Plan](05-IMPLEMENTATION-PLAN.md), [06 Readiness](06-READINESS-AND-VALIDATION.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

**Contents:** [1 Position](#1-current-position) · [2 Classification](#2-levels-of-certainty) · [3 Short term](#3-short-term) · [4 Medium term](#4-medium-term) · [5 Long term](#5-long-term) · [6 Releases](#6-release-planning) · [7 Innovation areas](#7-direction-by-innovation-area) · [8 Technology evolution](#8-technology-evolution) · [9 Research](#9-research-and-development-opportunities) · [10 Industries](#10-market-and-industry-extensibility) · [11 Risks](#11-risks-to-the-direction)

This document replaces the earlier `ROADMAP.md`. "Short", "medium" and "long" describe order, not dates. Progress is decided by evidence at gates.

## 1. Current position

Workflow Studio is a **development preview**. The foundation (definitions, publishing, durable execution, human decisions, first actions) works and is tested. The visible product is behind the foundation: run, task and approval screens still use simulated data. CASMIQ, MJETHRO-AI and Report Studio are not connected. There are no customers and no production operation.

The next useful step is therefore not a new feature. It is one complete process, used by real people, through the real screens.

## 2. Levels of certainty

```mermaid
flowchart LR
    A["Current<br/>core platform,<br/>desktop foundation"] --> B["Accepted decisions<br/>architecture,<br/>boundaries"]
    B --> C["Proposed<br/>WP-01 to WP-12"]
    C --> D["Research<br/>needs an experiment"]
    D --> E["Conceptual<br/>possible future"]
```

*Certainty decreases from left to right.*

| Class | Content | Meaning |
|---|---|---|
| **Approved commitments** | No dated product commitment has been published. Accepted are the *architecture decisions* marked as such in [03, section 10](03-ARCHITECTURE-AND-TECHNOLOGY.md#10-architecture-decisions) | A decision on "how" is not a promise of "when" |
| **Current activities** | Platform development in existing slices; Workflow Desktop; this documentation | Visible in source |
| **Proposed enhancements** | WP-01 to WP-12 | Need priority and approval |
| **Research** | Section 9, first part | Question and experiment, no promise |
| **Conceptual** | Section 9, second part; marketplace; industry packages | Ideas |

## 3. Short term

**Aim: one honest, complete process.**

| Objective | Content | Package | Evidence of completion |
|---|---|---|---|
| Existing workflows assessed | CASMIQ mechanisms are inventoried in [05, section 2](05-IMPLEMENTATION-PLAN.md#2-foundation-assessment). Remaining: choose the first process | Q-15 | Named process and owner |
| Product boundary | Decide engine ownership, overlap with CASMIQ rules and place of tasks | Q-01 to Q-06 | Recorded decisions |
| Definition and rules corrected | Same rules in validator and interpreter | WP-01 | Shared test cases |
| Screens connected | Start, monitor, tasks, approvals | WP-01 | DEMO-1 in the Studio |
| Starts by event, form and schedule | Durable and without duplicates | WP-02 | Duplicate and restart tests |
| First assignment rules | Right person, no self-approval, reminder | WP-03 | Negative tests |
| CASMIQ preparation | Revised contract, test installation, identity decision | WP-07, first part | Contract accepted by both sides |
| Demonstration readiness | DEMO-1 to DEMO-3 repeatable with a script | WP-01 | Another person can repeat them |

## 4. Medium term

**Aim: a controlled pilot and the first intelligent step.**

| Objective | Content | Package |
|---|---|---|
| Designer for process owners | Generated forms, condition builder, data picker, undo, dry run | WP-01, WP-04 |
| CASMIQ scenario A | Events, reading, tasks, notices, escalation | WP-07 |
| Governance | Comparison, review, return to earlier version, retire | WP-04 |
| Reliable operation | Repair, measures, alerts | WP-05, WP-06 |
| Production foundation | Restore, encryption, retention, load and security tests | WP-12 |
| Reusable actions and templates | Notification, internal task, file, first application actions; template versions | WP-07, WP-11 |
| MJETHRO-AI | Classification with review, then extraction | WP-08 |
| Execution data | First report from real runs | WP-09 |
| Structure on demand | Parallel, event wait, calendar | WP-10 |

## 5. Long term

**Aim: reusable technology for several applications.** All rows are possibilities.

| Direction | Description | Class |
|---|---|---|
| Advanced orchestration | Sub-processes, long cases, coordination between organizations | Proposed or conceptual |
| Cross-application workflows | One process across CRM, files, finance and communication | Proposed |
| Guided design in natural language | Describe, review, correct, publish by a person | Proposed, after WP-08 |
| Advanced AI steps | Comparison of documents, preparation of decisions | Research |
| Reusable libraries | Reviewed processes by industry and task | Proposed, after WP-11 |
| Application-independent integration | Public contracts and a connector kit | Proposed |
| Workflow analytics and optimization | Find waiting time and unnecessary steps | Research |
| Industry packages | Terms, templates and connectors, with the same engine | Conceptual |
| Independent commercialization | Separate product, part of an application, or both | Open (Q-12) |

## 6. Release planning

No product release has been published. The proposed releases are defined by evidence and not by date.

| Release | Purpose | Required evidence | Status |
|---|---|---|---|
| **0.x Development preview** | Learn and demonstrate | Tests, labels for simulated parts | **Current** |
| **Alpha: complete loop** | Internal use with sample data | WP-01; three triggers; right person decides | Proposed |
| **Pilot** | One organization, one process, real people | WP-05, WP-06, WP-12; process owner; baseline; way back to manual work; support | Proposed |
| **1.0** | Dependable for the pilot type of process | Pilot results, security review, upgrade and restore tested, documentation, support terms | Proposed |
| **Later** | More applications, AI steps, partners | Second application without engine change; AI evaluation | Conceptual |

### Gates

| Gate | Question | Stop condition |
|---|---|---|
| Discovery | Is the problem real and is there an owner? | Nobody owns the process |
| Design | Do users understand flow and consequences? | Users cannot explain what happens |
| Prototype | Does the difficult part work? | Works only with the ideal case |
| Integration | Does the application refuse correctly? | Permission is checked only on one side |
| Pilot | Does work improve without new risks? | More control effort than benefit |
| Release | Can it be operated, supported and restored? | Restore or support unproven |

**Numbers.** The product, the definition format and each published workflow have separate version numbers. Product tags use the form `workflow-studio-vMAJOR.MINOR.PATCH`. A new major version of the definition format needs a tested conversion.

## 7. Direction by innovation area

| ID | Now | Next | Later |
|---|---|---|---|
| I-01 Visual Designer | Edits one definition in several views | Generated forms, condition builder, undo, dry run | Joint editing, process map across workflows |
| I-02 Definition | Schema, drafts, checks | Alignment with interpreter, package format | Conversion between format versions, exchange formats |
| I-03 Engine | Durable, sequential | Compatibility tests, load tests | Parallel, sub-processes, replaceable engine proven |
| I-04 Events | Contracts | Inbox, schedules, forms | Shared CrisHub event catalog |
| I-05 Rules | Expressions, default path | Aligned labels, builder, test cases | Decision tables, reusable policies |
| I-06 Actions | Three actions, locked versions | Notification, CASMIQ actions, risk display | Connector kit, partner actions |
| I-07 People | One decision, due time | Assignment, reminder, substitutes, stages | Mobile approval, workload-aware assignment |
| I-08 AI | Boundary decided | Classification with review | Extraction, drafting, design assistance |
| I-09 Versions | Exact versions, running work protected | Comparison, review, rollback | Planned migration at safe steps |
| I-10 Monitoring | Complete history in the service | Connected monitor, repair, alerts | Process analysis |
| I-11 Integration | Framework, draft contract | CASMIQ connector | Second application, public contracts |

## 8. Technology evolution

```mermaid
flowchart TB
    S1["Stage 1: independent core<br/>reached in first form"] --> S2["Stage 2: first application<br/>through a connector"]
    S2 --> S3["Stage 3: contracts proven<br/>by a second application"]
    S3 --> S4["Stage 4: kit for others<br/>to build connectors"]
    S4 --> S5["Stage 5: independent product<br/>with several ways to operate"]
```

*Stage 1 exists as a development preview. Stages 2 to 5 are proposed.*

| Topic | Path to reuse | Test of success |
|---|---|---|
| Engine independence | Core has no application terms | A search in the core finds no real estate term |
| Integration adapters | One connector per application, same contract tests | Second connector needs no core change |
| Action framework | Built-in, then internal kit, then partners | Another team delivers an action |
| Portable definitions | Package without secrets; mapping during import | Same package runs in two installations |
| Shared event contracts | Common envelope and naming across CrisHub products | One receiver for all products |
| Extensible node types | New step types only when actions are not enough | Old definitions unchanged |
| Deployment options | Shared, dedicated, partly local | Same tests in each form |
| Multi-application support | Identity and organization mapping by connection | No mixing in negative tests |

The best proof of independence is a **second, non-CRM process** early on, for example an internal purchase request. It costs little and reveals hidden CRM assumptions.

## 9. Research and development opportunities

These are questions, not product promises.

| Area | Question | First experiment | Risk |
|---|---|---|---|
| **AI-assisted workflow creation** | Can people correct a proposed process faster than they build one? | 20 invented descriptions; compare corrections and time | Plausible but incomplete processes |
| **Process recommendations** | Which hint is useful at design time? | Rule-based hints first, such as "no path for timeout" | Too many hints |
| **Workflow optimization** | Can waiting time be explained by structure? | Compare versions with the same type of cases | Wrong cause |
| **Process mining** | Can real behavior be derived from CASMIQ events? | Sample data, aggregated | Privacy, incomplete events |
| **Predictive analysis** | Can late cases be recognized early? | Simple baseline before any model | Too little data |
| **Adaptive workflows** | May a process adjust times or order within limits? | Suggest only; person publishes | Behavior nobody can explain |
| **Advanced simulation** | What happens to load and duration if a rule changes? | Replay recorded cases without effects | False confidence |
| **Workflow marketplace** | Can templates and actions of others be safe? | Internal exchange with review | Quality, liability, permissions |

Adaptive behavior has a fixed boundary: a system may **propose** a new version. Only an authorized person may publish it.

## 10. Market and industry extensibility

The same pattern (request, check, assign, decide, act, follow up) appears in many industries. The table lists plausible uses, not existing demand.

| Field | Example process | Needed beyond the core | Special care |
|---|---|---|---|
| Real estate | Inquiry, visit, reservation approval | CASMIQ connector | Personal data, responsibility for customers |
| Customer service | Complaint with deadline | Ticket or message source | Tone, legal deadlines |
| Human resources | Onboarding, leave request | Staff directory | Sensitive employee data |
| Administration | Document approval, permission request | File storage, signature | Retention |
| Procurement | Purchase request, supplier comparison | Budget and supplier data | Separation of duties |
| Professional services | Client intake, contract review | Calendar, documents | Confidentiality |
| Retail | Return, stock question, supplier delay | Shop or stock system | Many small cases |
| Small enterprises | One shared process in place of chat messages | Simple forms, phone use | Low effort, clear price |

**Realistic first integrations** use systems with clear interfaces and low risk: files, calendars, forms, internal notices. Payment, legal signature and public authorities need separate assessment.

**Possible commercial forms** (undecided): function inside CASMIQ; separate subscription; dedicated installation; setup and template service; license for other software producers. A decision needs pilot evidence on who has the problem, who pays and what support costs.

## 11. Risks to the direction

| Risk | Early sign | Response |
|---|---|---|
| Breadth before completeness | New screens with simulated data | Stop rule: no new area before WP-01 is complete |
| Two engines in one company | MJETHRO-AI, CASMIQ and Workflow Studio start the same follow-up | Q-01 and Q-02 decided first |
| Integration remains theoretical | Contracts without a test installation | Small joint scenario early |
| Core becomes a CRM engine | Application terms in the core | Second, non-CRM process |
| AI is promised too early | Demonstration without evaluation | A-01 to A-09 before any claim |
| Process owners cannot use it | Developers build every workflow | User tests in each stage |
| Operation is underestimated | Restore never tried | WP-12 begins in parallel |
