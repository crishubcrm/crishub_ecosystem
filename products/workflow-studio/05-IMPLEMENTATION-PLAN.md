# 05. Implementation plan

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Proposed plan; not a commitment |
| Implementation status | A plan. Completed work is named with its evidence; everything else is proposed |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Related | [03 Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md), [06 Readiness](06-READINESS-AND-VALIDATION.md), [07 Roadmap](07-ROADMAP.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

**Contents:** [1 Strategy](#1-implementation-strategy) · [2 Foundation](#2-foundation-assessment) · [3 Work packages](#3-work-packages) · [4 Phases](#4-phases-and-dependencies) · [5 Design questions](#5-design-and-implementation-questions) · [6 Open questions](#6-open-questions) · [7 Traceability](#7-traceability)

No dates, team sizes or budgets are stated, because none has been approved.

## 1. Implementation strategy

The platform's foundation is stronger than its visible product. Definitions, publishing and durable execution work and are tested, but the Studio still shows simulated runs and no process starts by itself. The strategy follows from that:

> **Finish one real, complete path before adding breadth.** One process, one application, real people, real history.

| Topic | Approach |
|---|---|
| Engineering philosophy | Contracts first; server decides; no simulated function is presented as real |
| Development approach | Small, complete slices through screen, service, engine, permission, test and document |
| Existing foundation | Extend the current platform. Do not start another engine |
| Increments | Each package ends with something that can be demonstrated and refused correctly |
| Reuse | Use CASMIQ's events, operations, permissions and approvals through contracts, not by copying code |
| Separation | Core without domain terms; connector and templates carry them. Test with a second, non-CRM process |
| Integration | Start with reading and internal low-risk actions; changes to important records later |
| Priorities | Truthful core loop, then triggers and assignment, then CASMIQ, then AI |
| Quality | Automated tests with a real database and engine; failure tests are part of "done"; user test before a pilot |
| Risk control | Each integration can be switched off; nothing sends to customers automatically |

## 2. Foundation assessment

### 2.1 Workflow Studio platform

| Component | Decision | Reason |
|---|---|---|
| Definition format, validation, drafts, versions | **Reuse directly** | Implemented and tested |
| Interpreter, engine adapter, worker | **Reuse directly** | Restart, timeout and duplicate tests passed |
| Action registry, dispatcher, connections | **Reuse and extend** | Add application actions and an AI action |
| Customer-hosted agent | **Reuse; harden** | Works with sample data |
| Studio editing screens | **Adapt** | Generated forms, condition builder, undo |
| Studio run, task, approval and report screens | **Replace the data source** | Layout is usable; data is simulated |
| Browser simulation | **Keep, clearly labeled** | Useful for learning; not a test of real behavior |
| Keyword-based "AI" view | **Replace** | Must not be presented as AI |

### 2.2 CASMIQ

CASMIQ contains solid mechanisms. They were built for one application and one company per installation, so "reuse" mostly means *use through a contract*.

| Mechanism | What exists | Decision |
|---|---|---|
| Business events | Recorded with the business change; versioned schemas | **Reuse directly** as event source |
| Outbound signed messages | Repetition, list of undeliverable messages, automatic stop for failing receivers | **Reuse directly**; adapt format in the connector |
| Background jobs and scheduling | Regular jobs for reminders, escalation, delivery | **Keep in CASMIQ**; not a general scheduler |
| Approval systems | Record approvals; request types with several steps, substitutes, escalation, no self-approval | **Keep in CASMIQ**; use the rules as requirements for WP-03 |
| Automation rules | Limited triggers, conditions and actions; review, publication, return to an earlier version, trial run | **Keep in CASMIQ**; **generalize the ideas** of loop limits, trial run and separate reviewer |
| Notifications | In-app notices and preferences | **Reuse through an operation** |
| Business rules and permissions | Central checks per operation | **Reuse directly**: every action goes through them |
| Application services | Versioned interface and capability catalog with risk classes | **Reuse directly** for selecting actions |
| Audit | Recorded actor and change | **Adapt**: record the workflow and run as origin |
| Plugin interface | Declared permissions, events, jobs, screens | **Adapt** as a possible place for embedded tasks |
| Fixed life cycles (lead, deal, reservation) | Enforced state changes | **Do not replace.** They protect data |

### 2.3 MJETHRO-AI and Report Studio

| Component | State | Decision |
|---|---|---|
| Structured results, evidence checks, limits | Exist in the MJETHRO-AI preview | **Reuse through a contract** (WP-08) |
| Procedure and workflow drafts | Prototype; executes nothing | **Adapt**: convert a draft to a definition |
| Tool approval of the AI platform | Prototype | **Keep separate**; process approval belongs to Workflow Studio |
| CASMIQ's built-in report designer | Works in CASMIQ with described data sets | **Generalize the data set idea** (WP-09) |
| Standalone Report Studio | Planning stage | Agree on the data contract early |

## 3. Work packages

Gaps G-01 to G-15 are defined in [06, section 9](06-READINESS-AND-VALIDATION.md#9-gaps-and-differences).

### WP-01 Complete the core loop

| Field | Specification |
|---|---|
| Objective | Build, publish, start, decide and inspect a real process entirely in the Studio |
| Existing foundation | Service, engine and screens exist separately |
| Requirements | C-02, C-08, C-12, C-25, C-26, C-30; closes G-03, G-05, G-13; reduces G-04 |
| Required components | Studio data layer, run and task service, validator, interpreter |
| Implementation activities | Connect start, monitor, inbox and approval screens; remove simulated values in connected mode; align yes and no paths; check form answers; show actions without an executor as "design only" |
| Engineering approach | Shared test cases for validator and interpreter; screen test against a real service |
| Dependencies | None |
| Integration requirements | None |
| Deliverables | Working screens; corrected rules; demonstration DEMO-1 through the screen |
| Tests | Screen tests for start, approve, reject, double decision, no permission, lost connection |
| Acceptance criteria | A person without technical knowledge can complete DEMO-1 without the service interface. No simulated number appears in connected mode |
| Risks | Hidden differences between simulated and real data |
| Unresolved decisions | Live updates or regular refresh |

### WP-02 Triggers: events, schedules and forms

| Field | Specification |
|---|---|
| Objective | Processes start by themselves, once and for the right organization |
| Existing foundation | Trigger definitions, event envelope draft, duplicate key, engine timers |
| Requirements | C-09, C-10, C-11; closes G-01 |
| Required components | Event inbox, matcher, schedule manager, form intake, trigger activation |
| Implementation activities | Receive and verify messages; store before processing; match and filter; activate and pause; prevent loops; publish forms with protection |
| Engineering approach | Durable inbox; schedules on the same engine |
| Dependencies | WP-01 |
| Integration requirements | Signed source registration; contract tests with a stand-in application |
| Deliverables | Three working trigger types with history |
| Tests | Duplicate, forged, late, unknown and out-of-order events; restart at the due time; wrong organization |
| Acceptance criteria | One event gives one run per workflow in all duplicate tests. A paused trigger starts nothing |
| Risks | Loops between application and workflow; load after an outage |
| Unresolved decisions | Q-07 missed schedules |

### WP-03 Assignment, escalation and approval rules

| Field | Specification |
|---|---|
| Objective | The right person decides, and absence does not stop the work |
| Existing foundation | Assignment and deadline fields in the format; tasks in the service |
| Requirements | C-27, C-26; closes G-02 |
| Required components | People and role resolver, decision check, reminders, substitutes, approval levels |
| Implementation activities | Resolve at opening; check at decision; block self-approval; remind; escalate; record substitutes; several approvers |
| Engineering approach | Rules in the service, waiting in the engine |
| Dependencies | WP-01 |
| Integration requirements | Organization structure from the application or the platform |
| Deliverables | Assignment service; approval templates with one and two stages |
| Tests | Wrong person, requester as approver, absent person, no match, change of role during waiting |
| Acceptance criteria | Only an entitled person can decide, also through the interface |
| Risks | Copied organization data becomes outdated |
| Unresolved decisions | Q-05 home of limits and structure |

### WP-04 Version governance and portability

| Field | Specification |
|---|---|
| Objective | Changes are understood, reviewed and reversible |
| Existing foundation | Revisions, immutable versions, checksum |
| Requirements | C-07; closes G-15 |
| Required components | Comparison, review, return to earlier version, retire, package export and import |
| Implementation activities | Readable differences; review record; choose current version; package without secrets; mapping of connections |
| Engineering approach | Differences on definition level; signed package later |
| Dependencies | WP-01 |
| Integration requirements | Same package format for templates and Workflow Desktop |
| Deliverables | Comparison screen; review step; package format |
| Tests | Changed action, missing connection, damaged package, attempt to publish without review |
| Acceptance criteria | A reviewer who did not make the change can explain it from the comparison |
| Risks | Migration of running work is underestimated |
| Unresolved decisions | Q-13 running work and urgent corrections |

### WP-05 Operator repair and reconciliation

| Field | Specification |
|---|---|
| Objective | Failed work can be repaired without repeating effects |
| Existing foundation | Typed errors, repeat keys, history |
| Requirements | C-24; closes G-08 |
| Required components | Failure list, repair function, target lookup, comparison of engine and record |
| Implementation activities | Show failed work; repeat a step; linked new run; ask target for uncertain results; detect differences between engine and database |
| Engineering approach | New linked run first, repeat inside a run later |
| Dependencies | WP-01 |
| Integration requirements | Each connector must state how a past effect can be found |
| Deliverables | Repair screen and procedure |
| Tests | Crash between effect and record; second failure; cancelled during repair |
| Acceptance criteria | No test case creates a second effect |
| Risks | Unclear effects in systems without lookup |
| Unresolved decisions | Who may repair: operator or process owner |

### WP-06 Monitoring, measures and alerts

| Field | Specification |
|---|---|
| Objective | Problems are noticed before customers notice them |
| Existing foundation | Recorded transitions, health checks |
| Requirements | C-30, C-33; closes G-09 |
| Required components | Measures, alert rules, operations view, outcome report |
| Implementation activities | Define measures; technical and business alerts; delay to start; oldest waiting task; replace simulated reports |
| Engineering approach | Use records as the source; standard measurement tools |
| Dependencies | WP-01 |
| Integration requirements | Data set for Report Studio (WP-09) |
| Deliverables | Measure catalog; alerts; first outcome report |
| Tests | Engine outage, stuck run, wave of failures, wrong time zone |
| Acceptance criteria | Each measure can be traced to its runs. An induced outage raises an alert |
| Risks | Alarm fatigue; monitoring of individuals |
| Unresolved decisions | Which measures are visible to whom |

### WP-07 CASMIQ connector

| Field | Specification |
|---|---|
| Objective | One useful, low-risk CASMIQ process runs end to end in a test environment |
| Existing foundation | CASMIQ events, signed messages, operations, permissions; action framework |
| Requirements | C-34, C-10, C-16; closes G-06, G-07 |
| Required components | Event translation, action mapping, identity, origin marking, embedded or linked task |
| Implementation activities | Revise the draft contract; register one installation; translate three or four events; read lead summary; create task, note and notice; show result; record the run in CASMIQ's audit |
| Engineering approach | CASMIQ's published contract is the reference. No change to CASMIQ's core rules |
| Dependencies | WP-01, WP-02; WP-03 for escalation |
| Integration requirements | Agreement on identity (Q-04), ownership (Q-06) and overlap (Q-02) |
| Deliverables | Connector; template for scenario A; joint contract tests |
| Tests | Refused operation, changed permission, duplicate event, CASMIQ unavailable, wrong installation, loop |
| Acceptance criteria | Scenario A runs with sample data. CASMIQ works normally when Workflow Studio is switched off. A forbidden action is refused by CASMIQ itself |
| Risks | Double reminders; a powerful service identity; contract changes |
| Unresolved decisions | Q-02, Q-03, Q-04, Q-06, Q-09 |

### WP-08 AI steps and AI-assisted design

| Field | Specification |
|---|---|
| Objective | AI helps in one bounded task, and the process still works without it |
| Existing foundation | Accepted boundary (D-09); MJETHRO-AI preview with structured results |
| Requirements | C-28, C-29; closes G-10 |
| Required components | AI action, result checks, review screen, usage limits, draft converter |
| Implementation activities | Define the request contract; classification first; evidence check; fallback; cost record; then drafts of workflows |
| Engineering approach | Test with a stand-in service first, then with approved data |
| Dependencies | WP-01, WP-03; MJETHRO-AI service identity and release |
| Integration requirements | Contract with MJETHRO-AI; approved data classes |
| Deliverables | AI step; evaluation report; scenario B with sample messages |
| Tests | Invalid answer, invented value, hostile text, outage, limit reached, different languages |
| Acceptance criteria | All failure cases take the fallback. Accuracy is measured on an agreed set before any automatic path |
| Risks | Overconfidence, cost, personal data |
| Unresolved decisions | Q-01, Q-10 |

### WP-09 Execution data for Report Studio and JANE

| Field | Specification |
|---|---|
| Objective | Others can present and explain process facts without owning them |
| Existing foundation | Run and task records |
| Requirements | C-33, C-34 |
| Required components | Described data set, permission check, explanation interface |
| Implementation activities | Define runs, steps, tasks and measures; version the data set; read-only access; pass the viewer's permission |
| Engineering approach | Read interface, never direct database access |
| Dependencies | WP-06; Report Studio direction; JANE integration |
| Integration requirements | Contracts with Report Studio and MJETHRO-AI |
| Deliverables | Data contract; example report; list of permitted questions |
| Tests | Viewer without permission; late data; renamed workflow |
| Acceptance criteria | A report and the monitor show the same value for the same question |
| Risks | Two definitions for one measure |
| Unresolved decisions | Q-14 |

### WP-10 Advanced process structure

| Field | Specification |
|---|---|
| Objective | Processes can do several things at once and react to events while they wait |
| Existing foundation | Interpreter with sequential steps |
| Requirements | C-14, part of C-21; closes G-14 |
| Required components | Format extension, joins, limits, event wait, calendar |
| Implementation activities | Prioritize by real use cases; extend format and validator; test compatibility with running work |
| Engineering approach | Smallest useful set: parallel with "all", list as separate runs, wait for event |
| Dependencies | WP-01, WP-02 |
| Integration requirements | Event identifiers for matching a reply to a run |
| Deliverables | New step types; example "visit coordination" |
| Tests | Partial failure, late branch, event arrives before the wait begins |
| Acceptance criteria | Older definitions run unchanged |
| Risks | Complexity for users; engine compatibility |
| Unresolved decisions | Which structure is needed first |

### WP-11 Templates, connector kit and process pages

| Field | Specification |
|---|---|
| Objective | Good processes and actions can be shared safely |
| Existing foundation | Template gallery, manifests, page builder prototype |
| Requirements | C-03, C-19, C-35; reduces G-04 |
| Required components | Template packages, developer kit, review process, page service |
| Implementation activities | Version templates; publish connector guidelines and tests; isolate foreign code; connect pages to real runs |
| Engineering approach | Internal use first, partners later |
| Dependencies | WP-04; WP-02 for forms |
| Integration requirements | Security review for every external connector |
| Deliverables | Template set; developer guide; first connector by another team |
| Tests | Harmful package, too wide permission, missing action, withdrawn version |
| Acceptance criteria | Another team builds a working connector without changing the core |
| Risks | Quality and support of foreign code; license questions |
| Unresolved decisions | Which parts are public |

### WP-12 Production foundation

| Field | Specification |
|---|---|
| Objective | The platform can be operated responsibly for a pilot |
| Existing foundation | Development environment, secret storage, tests, container build |
| Requirements | N-01 to N-15; closes G-11, G-12 |
| Required components | Backup and restore, encryption of engine content, object storage, retention, limits, operations guide |
| Implementation activities | Prove restore; protect sensitive content; separate environments; test with live provider; load test; security review; incident and support process |
| Engineering approach | Decide by risk; document what was tested |
| Dependencies | Can start in parallel; required before a pilot with real data |
| Integration requirements | CASMIQ installations and network rules |
| Deliverables | Release checklist; test reports; service description |
| Tests | Restore, lost server, expired secret, overload by one organization |
| Acceptance criteria | Restore succeeds within an agreed time. No critical finding is open |
| Risks | Early use with real data; underestimated operating effort |
| Unresolved decisions | Q-08, Q-09 |

## 4. Phases and dependencies

The product direction proposed seven phases that begin with discovery and end with production readiness. The source review shows that some of the early work is already done and some of it was done in a different order: the engine came before the connected screens. The table reconciles both.

| Proposed phase | Finding | Remaining work |
|---|---|---|
| 1 Foundation and discovery | **Mostly complete.** Platform, architecture decisions and CASMIQ mechanisms are documented here | Choose the first real process; answer Q-01 to Q-06 |
| 2 Definition and execution foundation | **Complete in its first form**, with tests | WP-01 corrections |
| 3 Visual Workflow Designer | **Prototype** connected for editing and connections | WP-01, WP-04 |
| 4 Operational capabilities | **Partly**: approvals, timers, history and automatic recovery exist | WP-02, WP-03, WP-05, WP-06 |
| 5 CASMIQ integration | **Not started**; draft contract needs revision | WP-07 |
| 6 Intelligent integration | **Not started**; boundary decided | WP-08 |
| 7 Production readiness and extensibility | **Partly** prepared | WP-12 early, WP-09 to WP-11 |

```mermaid
flowchart LR
    W1["WP-01<br/>Core loop"] --> W2["WP-02<br/>Triggers"]
    W1 --> W3["WP-03<br/>Assignment"]
    W1 --> W4["WP-04<br/>Governance"]
    W1 --> W5["WP-05<br/>Repair"]
    W1 --> W6["WP-06<br/>Monitoring"]
    W2 --> W7["WP-07<br/>CASMIQ"]
    W3 --> W7
    W3 --> W8["WP-08<br/>AI"]
    W6 --> W9["WP-09<br/>Execution data"]
    W2 --> W10["WP-10<br/>Structure"]
    W4 --> W11["WP-11<br/>Templates and kit"]
    W12["WP-12<br/>Production foundation"] --> PI{{"Pilot with<br/>real data"}}
    W7 --> PI
    W5 --> PI
    W6 --> PI
```

*Proposed dependencies. AI is not a condition for a first pilot.*

### Technical dependencies

| Dependency | Needed for | State | Owner side |
|---|---|---|---|
| CASMIQ operations for reading and low-risk actions | WP-07 | Exist; machine access off by default | CASMIQ |
| CASMIQ signed event delivery | WP-02, WP-07 | Exists; off by default | CASMIQ |
| Person-bound access to CASMIQ | Changes with a person's rights | Proposal only | CASMIQ |
| Organization structure and limits | WP-03 | Exists in CASMIQ; no contract | Open (Q-05) |
| Durable engine | All execution | In use | Platform |
| Scheduled starts | WP-02 | Engine capability; not used yet | Platform |
| MJETHRO-AI structured service | WP-08 | Preview; no contract for this use | MJETHRO-AI |
| Report data contract | WP-09 | None | Workflow Studio and Report Studio |
| Design system and components | WP-01 | Exist | Platform |
| Shared file storage | WP-12 | Local only | Platform |
| Test installation of CASMIQ with sample data | WP-07 | Needs an arrangement | CASMIQ |

## 5. Design and implementation questions

| Question | Answer at this revision | Reference |
|---|---|---|
| Embedded or independently deployed execution? | Independent. Tasks can appear inside applications | D-01 |
| Which representation? | Declarative graph as data | D-02 |
| How are application actions registered? | Versioned manifest with schema, effect, permission and location; installed per organization | D-06, C-15 |
| How are permissions evaluated? | At design, publication, start, decision and finally by the target application. Authority is chosen by step | D-12, Q-04 |
| How is state persisted? | Engine for continuation, platform database for the record | D-03 |
| How do long-running processes resume? | The engine wakes any free worker with the stored state | [04, section 3](04-PROCESS-AND-DESIGN-FLOWS.md#3-workflow-execution-lifecycle) |
| How do versions affect running work? | They do not. Running work keeps its version; migration is an exception | D-05, Q-13 |
| Which AI capability first? | Classification with a small list, with review | D-09, Q-10 |
| Which CASMIQ parts should be generalized? | Ideas and contracts: event delivery, loop limits, trial run, approval rules, data sets. Not the CRM code | Section 2.2 |

## 6. Open questions

Recommendations are proposals for the product owner.

| ID | Question | Recommendation | Blocks |
|---|---|---|---|
| Q-01 | Which CrisHub component executes workflows: Workflow Studio, a small executor in MJETHRO-AI, or both? | Workflow Studio for business processes. MJETHRO-AI only for short tool sequences within one answer. One owner per run | WP-08 |
| Q-02 | Where is the line between CASMIQ's automation rules and Workflow Studio? | Immediate and simple stays in CASMIQ; waiting, several people or several systems goes to Workflow Studio; one owner per follow-up | WP-07 |
| Q-03 | Does Workflow Studio appear inside CASMIQ or as a separate application? | Tasks and status inside CASMIQ, design in the Studio | WP-07 |
| Q-04 | Under which identity does a workflow act in CASMIQ? | Narrow service identity for low-risk steps; person-bound access for changes made on a person's decision | WP-07 |
| Q-05 | Where do approval limits and organization structure live? | In the application that owns the people; Workflow Studio reads them when needed | WP-03 |
| Q-06 | Who owns the CASMIQ connector and its contract tests? | Workflow Studio owns the connector, CASMIQ owns its contract, both run the tests | WP-07 |
| Q-07 | What happens to schedules missed during an outage? | Choice per workflow; default: run once | WP-02 |
| Q-08 | How long is run history kept, and what personal data may it contain? | Identifiers instead of copies; period set per organization; legal review | WP-12 |
| Q-09 | Shared installation or dedicated installation per customer? | Shared for a first pilot; dedicated on demand. CASMIQ installations connect individually | WP-07, WP-12 |
| Q-10 | Which AI capability and which evaluation set come first? | Inquiry classification with sample messages in the languages actually used | WP-08 |
| Q-11 | Are permissions per workflow or folder needed for the first pilot? | Needed as soon as departments share an installation | WP-03 |
| Q-12 | Is Workflow Studio offered separately, as part of CASMIQ, or both? | Decide after a pilot shows who buys what | Release |
| Q-13 | How is an urgent error handled in running work? | Stop starts, cancel with approval, restart on the corrected version; no silent migration | WP-04 |
| Q-14 | Who defines execution measures? | Workflow Studio defines, Report Studio presents | WP-09 |
| Q-15 | Which process and organization come first? | One internal approval or lead follow-up with a named process owner | Pilot |
| Q-16 | Which name is used where: Workflow Studio, Workflow Platform, FlowCanvas? | Workflow Studio for the product; the other names stay internal | Public material |

## 7. Traceability

| Innovation | Capabilities | Architecture | Flow | Work package | Validation | Roadmap |
|---|---|---|---|---|---|---|
| I-01 Visual Designer | C-01 to C-03 | [03, 2.2](03-ARCHITECTURE-AND-TECHNOLOGY.md#22-components) | [04, 2](04-PROCESS-AND-DESIGN-FLOWS.md#2-workflow-design-lifecycle) | WP-01, WP-04, WP-11 | F-01 to F-03, usability test | Short, medium |
| I-02 Definition | C-04, C-05 | [03, 4](03-ARCHITECTURE-AND-TECHNOLOGY.md#4-workflow-definition-architecture), D-02 | [04, 2](04-PROCESS-AND-DESIGN-FLOWS.md#2-workflow-design-lifecycle) | WP-01, WP-04 | F-01, F-04 | Short |
| I-03 Engine | C-20 to C-23 | [03, 5](03-ARCHITECTURE-AND-TECHNOLOGY.md#5-execution-architecture), D-03, D-04 | [04, 3](04-PROCESS-AND-DESIGN-FLOWS.md#3-workflow-execution-lifecycle) | WP-01, WP-10 | F-09, R-01 to R-10 | Short |
| I-04 Events | C-08 to C-11 | [03, 6](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-integration-architecture) | [04, 4](04-PROCESS-AND-DESIGN-FLOWS.md#4-event-processing), [10](04-PROCESS-AND-DESIGN-FLOWS.md#10-scheduled-and-delayed-processing) | WP-02 | F-02, F-08, R-01 | Short |
| I-05 Rules | C-12 to C-14 | [03, 4](03-ARCHITECTURE-AND-TECHNOLOGY.md#4-workflow-definition-architecture) | [04, 5](04-PROCESS-AND-DESIGN-FLOWS.md#5-rules-and-decisions) | WP-01, WP-10 | F-03, F-06, DEMO-1 | Short, medium |
| I-06 Actions | C-15 to C-19 | D-06, D-07 | [04, 6](04-PROCESS-AND-DESIGN-FLOWS.md#6-action-execution) | WP-05, WP-07, WP-11 | F-05, R-02, SEC-03 | Short to long |
| I-07 People | C-25 to C-27 | D-08 | [04, 7](04-PROCESS-AND-DESIGN-FLOWS.md#7-human-approval) | WP-01, WP-03 | F-07, SEC-06, DEMO-1 | Short, medium |
| I-08 AI | C-28, C-29 | [03, 7](03-ARCHITECTURE-AND-TECHNOLOGY.md#7-ai-assisted-execution-architecture), D-09 | [04, 8](04-PROCESS-AND-DESIGN-FLOWS.md#8-ai-assisted-processing) | WP-08 | A-01 to A-09 | Medium |
| I-09 Versions | C-06, C-07 | [03, 5.5](03-ARCHITECTURE-AND-TECHNOLOGY.md#55-versioning-and-running-work), D-05 | [04, 12](04-PROCESS-AND-DESIGN-FLOWS.md#12-version-transitions) | WP-04 | F-11, DEMO-2 | Medium |
| I-10 Monitoring | C-24, C-30 to C-33 | [03, 5.4](03-ARCHITECTURE-AND-TECHNOLOGY.md#54-reliability-mechanisms) | [04, 11](04-PROCESS-AND-DESIGN-FLOWS.md#11-failure-and-recovery) | WP-05, WP-06 | R-06, DEMO-3 | Short, medium |
| I-11 Integration | C-34 to C-36 | [03, 6](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-integration-architecture), D-01, D-11, D-12 | [04, 9](04-PROCESS-AND-DESIGN-FLOWS.md#9-end-to-end-casmiq-scenarios) | WP-07, WP-09, WP-11 | SEC-04, SEC-05 | Short to long |
