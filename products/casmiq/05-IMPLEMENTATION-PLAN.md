# 05. CASMIQ: Implementation plan

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.1 (owner decisions of December 25, 2026 on JANE's audience and intelligent matching) |
| **Revision date** | December 25, 2026 |
| **Documentation status** | First complete edition, for review by the product owner |
| **Implementation status** | Recommendation. The order, scope and staffing are not approved |
| **Source revision** | Main `57b1a82`, self-service line `e2a2491`, candidate line `742c2df` ([explanation](README.md#source-revisions)) |
| **Evidence** | Present source lines, recorded decisions, release review and the gaps in document 06 |
| **Related documents** | [README](README.md) · [01](01-PURPOSE-AND-VISION.md) · [02](02-DESIGN-AND-SPECIFICATIONS.md) · [03](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [04](04-PROCESS-AND-DESIGN-FLOWS.md) · [06](06-READINESS-AND-VALIDATION.md) · [07](07-ROADMAP.md) · [Master context](MASTER-CONTEXT.md) |
| **Open questions** | Last section of this document |

## Contents

1. [Development strategy](#1-development-strategy)
2. [Existing foundation](#2-existing-foundation)
3. [Work packages](#3-work-packages)
4. [Integration plans](#4-integration-plans)
5. [Development phases](#5-development-phases)
6. [Implementation decisions](#6-implementation-decisions)
7. [Dependencies and assumptions](#7-dependencies-and-assumptions)
8. [Traceability](#8-traceability)
9. [Open questions](#9-open-questions)

> This plan contains no dates and no staffing, because none have been approved. The order in section 5 is a **recommendation** and not an approved sequence.

## 1. Development strategy

1. **Application first.** The working property sales application is completed, released and measured before broader platform promises.
2. **Extend, do not replace.** An existing component is reused if it can carry the requirement. A parallel implementation needs a recorded reason.
3. **Smallest complete change.** A requirement is built with its essential dependencies, without unrelated redesign.
4. **Contracts before connections.** A second system starts with a versioned contract, a simulated partner and tests on both sides.
5. **Extract after a second consumer.** A component leaves CASMIQ when another real application needs it.
6. **Test-driven domain behaviour.** Business rules begin with a failing test. Evidence names the revision and the environment.
7. **Off by default.** New integrations and AI functions are optional modules until they are accepted.
8. **People release.** Production changes, destructive database steps and activation for real customers need explicit approval.

### 1.1 Reuse and components

| Need | Reuse | New |
|---|---|---|
| Assistant reads | Existing API, permissions and catalog | Grant and broker |
| Assistant changes | Existing forms and commands | Prefilled forms, idempotency keys |
| Long-running processes | Events, requests, tasks | Process engine outside CASMIQ |
| AI-written reports | Report definitions and dataset registry | Question to definition, evaluation |
| Matching | Interests, qualification facts, property records | Requirement profile, attribute search, AI analysis and recommendation |
| A second industry | Business modules | A solution module |

## 2. Existing foundation

| Component | State | Constraint for further work |
|---|---|---|
| 57 application modules with enforced boundaries | On the main line | Every new function needs a module and manifest |
| About 700 described API operations | On the main line | Changes follow the compatibility policy |
| Capability catalog with 708 entries, of which 674 exist and 665 have an API operation | On the main line | An entry is a description and not a permission |
| Transactional events, rule runner, webhooks | On the main line | Consumers must accept repetition |
| In-app Report Studio | On the main line | Datasets are single-subject |
| JANE interface with scripted replies | On the main line, off | No durable conversation |
| Self-service line: public access, sign-up, solo-owner policies, project attribution, page guides, renamed product | Separate line, large | Must be reconciled with main |
| Candidate line: live assistant connection, delegated identity, usability corrections | Separate line, under review | Depends on decisions about data and activation |
| Staging environment | Exists with synthetic data | The revision must be confirmed before a demonstration |

## 3. Work packages

Every work package has the same fields. "Acceptance" is what must be shown, not what must be coded.

### WP-01 One release line

| | |
|---|---|
| **Objective** | One revision that contains all accepted functions |
| **Existing foundation** | Main, self-service and candidate lines, each with tests |
| **Requirements** | All capabilities marked "In development" in document 02 |
| **Components** | All, chiefly identity, leads, reservations, public access, assistant |
| **Activities** | Inventory of differences, order of merging, conflict resolution, renaming to CASMIQ on main, migration rehearsal, complete test run |
| **Technical approach** | Small reviewed merges, database changes additive, one frozen candidate revision |
| **Dependencies** | Owner's decision about scope of the first release |
| **Integration requirements** | Contracts and catalog regenerated and checked |
| **Deliverables** | Release candidate with notes |
| **Testing** | Server engines, unit, component, browser and upgrade tests on the same revision |
| **Acceptance** | No capability is available only on another line. All suites have a recorded result for this revision |
| **Risks** | Hidden behavioural conflicts, late discovery in rarely used screens |
| **Unresolved** | Which functions stay out of the first release |

### WP-02 Verified operation on the target host

| | |
|---|---|
| **Objective** | A production installation that can be operated and restored |
| **Existing foundation** | Release scripts, checks, backup tools, health functions, rehearsals in a test environment |
| **Requirements** | Non-functional specifications in document 02, section 4 |
| **Components** | Platform operations, CAS-PLT-04 |
| **Activities** | Provision, release, connect mail and monitoring, take and restore a backup elsewhere, measure performance, rehearse an incident |
| **Technical approach** | The same steps for each installation, recorded results |
| **Dependencies** | WP-01, access to the host |
| **Integration requirements** | Mail, monitoring, off-site storage |
| **Deliverables** | Signed readiness record, runbook corrections |
| **Testing** | Restore drill with time measurement, load check with synthetic volume |
| **Acceptance** | Recovery objectives are met or changed by decision. An alert reaches a person |
| **Risks** | Limits of the hosting plan, background jobs not running at the expected frequency |
| **Unresolved** | Support hours, retention of backups |

### WP-03 Self-service entry

| | |
|---|---|
| **Objective** | From interest to a usable workspace with little assistance |
| **Existing foundation** | Public demonstration, verified request, activation, checklist, page guides on the self-service line |
| **Requirements** | CAS-PLT-05, CAS-ORG-01 |
| **Components** | Public site, provisioning, subscription, onboarding |
| **Activities** | Walk the complete path in a hosted environment, automate provisioning steps where safe, define trial end |
| **Technical approach** | One installation per customer, an operator confirms creation |
| **Dependencies** | WP-01, WP-02, decisions about plans and trial |
| **Integration requirements** | Mail, certificate and address management |
| **Deliverables** | Provisioning procedure or tool, onboarding measurements |
| **Testing** | Sign-up, expiry, abuse, abandoned request, upgrade from one person to a team |
| **Acceptance** | A test customer reaches the first captured lead without developer help |
| **Risks** | Manual provisioning becomes the bottleneck |
| **Unresolved** | Prices, trial length, end-of-trial behaviour |

### WP-04 Live provider verification

| | |
|---|---|
| **Objective** | Proof that inquiries from a real test Page arrive completely |
| **Existing foundation** | Adapter, ledger, reconciliation, health, simulated provider |
| **Requirements** | CAS-LEA-05, CAS-LEA-06, CAS-ENG-04 |
| **Components** | Meta integration, later the shared gateway |
| **Activities** | Test Page and form, permission request, delivery, repeated, late and failed cases, disconnection, provider review |
| **Technical approach** | Documented provider interfaces only |
| **Dependencies** | WP-02, business verification with the provider, privacy notice |
| **Integration requirements** | Application registration for each installation or the gateway |
| **Deliverables** | Dated evidence for each case |
| **Testing** | Compare the provider's list with the ledger |
| **Acceptance** | Every test inquiry has a final state. No duplicate lead |
| **Risks** | Review duration, changed provider versions |
| **Unresolved** | One application per customer, or a shared application with a gateway |

### WP-05 Controlled pilot

| | |
|---|---|
| **Objective** | Learn whether the product improves the work of real teams |
| **Existing foundation** | Core application, evaluation guide |
| **Requirements** | Success metrics in document 06 |
| **Components** | Whole application |
| **Activities** | Choose participants, agree on data handling, measure the baseline, train, support, observe, interview |
| **Technical approach** | Start with synthetic data, then real data after approval |
| **Dependencies** | WP-01 to WP-04, legal and privacy review |
| **Integration requirements** | Export of the previous data, import with preview |
| **Deliverables** | Pilot report with baseline, sample, result and limits |
| **Testing** | Acceptance scenarios with participants |
| **Acceptance** | Agreed measures are recorded, whatever their result |
| **Risks** | Low adoption, parallel use of chat, small sample |
| **Unresolved** | Participants, duration, support model |

### WP-06 Completion of core operations

| | |
|---|---|
| **Objective** | Close known everyday gaps |
| **Existing foundation** | Tasks, sharing, approvals, roles |
| **Requirements** | CAS-ENG-02, CAS-ACC-01, CAS-REQ-01, CAS-WSP-01 |
| **Components** | Tasks, authorization, workspaces |
| **Activities** | Reschedule and reassign tasks, screen for record shares, removal of a team, staged workspace rollout, conversion of older roles |
| **Technical approach** | Extend existing screens |
| **Dependencies** | WP-01 |
| **Integration requirements** | Catalog entries for new operations |
| **Deliverables** | Released functions with help text |
| **Testing** | Role matrix, phone width, accessibility |
| **Acceptance** | The scenarios can be completed by each role without an administrator |
| **Risks** | Scope growth |
| **Unresolved** | Follow-up cadence, response target |

### WP-07 JANE read-only connection

| | |
|---|---|
| **Objective** | JANE answers with live, authorized information through MJETHRO-AI |
| **Existing foundation** | Interface, broker, delegated grant, contract, simulated runtime. The engine side is planned in the [MJETHRO-AI implementation plan](../mjethro-ai/05-IMPLEMENTATION-PLAN.md) |
| **Requirements** | CAS-AIA-01, CAS-AIA-02 |
| **Components** | Assistant module, capability catalog, MJETHRO-AI connector |
| **Activities** | Review and merge, connect both systems in a test environment, adversarial tests, evaluation set, cost limits, consent text |
| **Technical approach** | Fixed read list, synthetic data, one organization at first |
| **Dependencies** | WP-01, a deployable MJETHRO-AI, an approved JANE agent profile, provider account, decisions about data |
| **Integration requirements** | Contract version 1, checksums on both sides, signed requests |
| **Deliverables** | End-to-end evidence, evaluation report, operating limits |
| **Testing** | Permission matrix, revocation during a conversation, hidden instructions, timeouts, wrong records |
| **Acceptance** | No read beyond the person's rights in the test matrix. Agreed answer quality. CASMIQ unaffected when the runtime is stopped |
| **Risks** | Unreliable answers, cost, latency, disclosure to a provider |
| **Unresolved** | Provider, region, retention, first users |

### WP-08 Confirmed changes by conversation

| | |
|---|---|
| **Objective** | Prepare common changes from a conversation |
| **Existing foundation** | Task proposal, normal forms |
| **Requirements** | CAS-AIA-04 |
| **Components** | Forms, proposal contract, domain commands |
| **Activities** | Prefilled viewing and transport forms, idempotency keys, stronger confirmation for higher risk, handling of missing fields |
| **Technical approach** | The person submits. No delegated write in the first stage |
| **Dependencies** | WP-07 accepted in use |
| **Integration requirements** | Additional capability entries with risk class |
| **Deliverables** | Supported actions with limits |
| **Testing** | Wrong record, ambiguous name, double submission, changed permission |
| **Acceptance** | No change without a person's submission. Each result can be traced to the proposal |
| **Risks** | Automatic agreement without reading |
| **Unresolved** | Which actions may ever be executed directly |

### WP-09 Workflow Studio integration

| | |
|---|---|
| **Objective** | One real long-running process outside the rule runner |
| **Existing foundation** | Events, commands, requests, tasks, rule versions |
| **Requirements** | CAS-WFL-02 |
| **Components** | Workflow Studio, integration contract, service identity |
| **Activities** | Choose the process, define events and commands, prototype engine, human steps, monitoring |
| **Technical approach** | Engine as a client of authorized capabilities |
| **Dependencies** | WP-01, idempotency from WP-08, product decisions in Workflow Studio |
| **Integration requirements** | Signed events, idempotent commands, version of definitions |
| **Deliverables** | Contract, pilot process, operating view |
| **Testing** | Restart, repeated event, refused command, engine unavailable, changed definition |
| **Acceptance** | An instance survives a restart and is complete in both audits |
| **Risks** | Two automation concepts confuse users, unclear authority |
| **Unresolved** | Hosting model, relationship to existing rules |

### WP-10 Report Studio and generative analytics

| | |
|---|---|
| **Objective** | Reusable reporting and AI-assisted composition with authoritative figures |
| **Existing foundation** | In-app Report Studio, dataset registry, metric dictionary |
| **Requirements** | CAS-RPT-02, CAS-RPT-04 |
| **Components** | Report Studio, dataset contract, MJETHRO-AI |
| **Activities** | Stabilize the dataset contract, complete designer gaps, question to definition, narrative with references, evaluation, extraction after a second consumer |
| **Technical approach** | AI proposes a definition. CASMIQ validates and calculates |
| **Dependencies** | WP-01, confirmed metric definitions. For AI parts WP-07 |
| **Integration requirements** | Authorization by the owning application for each viewer |
| **Deliverables** | Contract, functions, evaluation set, decision about extraction |
| **Testing** | Equality with reports built by hand, unsupported statements, different viewers |
| **Acceptance** | Generated figures equal manual figures in the test set |
| **Risks** | Persuasive but wrong explanations |
| **Unresolved** | Scheduled delivery, cross-dataset questions, second consumer |

### WP-11 Intelligent matching

| | |
|---|---|
| **Objective** | Explainable proposals of properties for a customer |
| **Existing foundation** | Interests, qualification facts, property records |
| **Requirements** | CAS-MAT-01, CAS-MAT-02 |
| **Components** | Requirement profile, property attributes, query filters, AI analysis, recommendation view |
| **Activities** | Interviews with agents, data model, attribute search, labelled examples, rule-based baseline, instruction and analysis with a model, recommendation format, screen, feedback |
| **Technical approach** | Query filters decide eligibility, AI analyzes the returned records and recommends, a rule-based ranking is the baseline |
| **Dependencies** | Pilot insight from WP-05, decision about projects as entities, a working AI connection (WP-07) for the analysis step |
| **Integration requirements** | Capability for JANE after the function works in the application |
| **Deliverables** | Requirement profile, search, evaluated prototype |
| **Testing** | Reproducible queries, reasons checked against records, availability change, missing data, fairness review of factors |
| **Acceptance** | An agreed share of the first five results is judged relevant by agents on a labelled set |
| **Risks** | Poor inventory data, hidden discrimination by proxies such as location |
| **Unresolved** | Ownership, factors, data entry effort |

### WP-12 Second industry

| | |
|---|---|
| **Objective** | Test the claim of reuse |
| **Existing foundation** | Neutral business modules, solution pattern |
| **Requirements** | A real customer need |
| **Components** | A new solution module |
| **Activities** | Domain study, mapping, minimum solution, findings about hidden real estate assumptions |
| **Technical approach** | No change of business modules unless both industries need it |
| **Dependencies** | WP-05, a partner in that industry |
| **Integration requirements** | Vocabulary, templates, datasets |
| **Deliverables** | Working solution, list of required generalizations |
| **Testing** | The complete existing suite plus solution tests |
| **Acceptance** | The solution runs without the real estate modules |
| **Risks** | Premature generalization, divided attention |
| **Unresolved** | Industry and partner |

## 4. Integration plans

### 4.1 MJETHRO-AI and JANE

| Topic | Plan | State |
|---|---|---|
| **Contracts** | One versioned contract, owned by CASMIQ, copied with checksums by the engine | Version 1 written |
| **Identity and permissions** | Delegated grant and live permission on every read | Built on the candidate line |
| **Authorized data access** | Fixed read list, small pages, only the required fields | List of 16 reads defined |
| **Action execution** | Proposal, human submission | Task proposal |
| **Confirmation** | In the CASMIQ form, stronger for higher risk classes | First form |
| **Error handling** | Named errors with a sentence for the person, no repetition of a turn | Defined |
| **Auditability** | One correlation identifier in both systems, no content in the audit | Built on the CASMIQ side |

**Order of activation (recommended):** simulated runtime, real engine with a simulated model, real model with synthetic data, internal users, pilot organization after approval of the data position.

### 4.2 Workflow Studio

| Topic | Plan |
|---|---|
| **Process definitions** | Stored and versioned in Workflow Studio. References to CASMIQ capabilities by identifier |
| **Execution** | Commands with idempotency keys. CASMIQ may refuse |
| **State** | Process state in Workflow Studio, business state in CASMIQ |
| **Events** | Signed, versioned, repeated delivery possible |
| **Human interaction** | CASMIQ tasks and requests |
| **Monitoring** | Instance view in Workflow Studio, link to records in CASMIQ |
| **Failure recovery** | Retry, compensation as an explicit step, manual continuation |

### 4.3 Report Studio

| Topic | Plan |
|---|---|
| **Data access** | Through dataset contracts, never by direct database access |
| **Semantic definitions** | The metric dictionary of the owning application |
| **Metrics** | One owner for each definition, versioned change |
| **Report definitions** | Portable JSON with a schema version |
| **AI-assisted generation** | Question to definition, inspection by the person |
| **Authorization** | The owning application decides for each viewer |
| **Rendering** | Screen, print and later server-side files with accessible alternatives |

### 4.4 Intelligent matching

| Topic | Plan |
|---|---|
| **Requirements** | Confirmed structured profile with priority (must, should) and unknown values |
| **Candidate data** | Property attributes with completeness and last check |
| **Processing** | Query filters decide eligibility before any AI analysis |
| **Analysis** | AI compares the returned records with the need. It cannot add records |
| **Presentation** | Formatted recommendation with order, reasons, mismatches and unknown values |
| **Feedback** | Shortlist, rejection reason, viewing outcome |
| **Evaluation** | Labelled set, baseline, periodic review |

## 5. Development phases

```mermaid
flowchart LR
    A["Phase A<br/>Consolidate<br/>WP-01, WP-02"] --> B["Phase B<br/>Prove<br/>WP-03, WP-04, WP-05, WP-06"]
    B --> C["Phase C<br/>Assist<br/>WP-07, WP-08"]
    B --> D["Phase D<br/>Configure and analyze<br/>WP-09, WP-10"]
    B --> E["Phase E<br/>Match<br/>WP-11"]
    C & D & E --> F["Phase F<br/>Generalize<br/>WP-12"]
    A -. "synthetic data only" .-> C
```

| Phase | Entry | Exit |
|---|---|---|
| **A Consolidate** | Present state | One tested revision on a verified host |
| **B Prove** | A complete, privacy position approved | Pilot report with measured results |
| **C Assist** | Contract accepted. Technical work with synthetic data can start during A | Evaluated read-only assistant, then confirmed changes |
| **D Configure and analyze** | Process and reporting needs from B | One process and one generated report type accepted |
| **E Match** | Requirement knowledge from B | Baseline evaluated |
| **F Generalize** | A second real customer need | A solution without real estate modules |

**Why this order is recommended:** differences between source lines grow with time, so consolidation is cheapest now. AI, workflow and matching depend on stable operations and on real requirements. They can be prototyped earlier but should not delay A and B.

### 5.1 Stage gates

| Gate | Evidence |
|---|---|
| Discovery | Validated problem and scope |
| Design | Reviewed flows, permissions and architecture |
| Prototype | Repeatable scenario with stated limits |
| Integration | Authorized end-to-end behaviour with error handling |
| Pilot | Baseline and observed results |
| Release | Version, tests, security review, support and documentation |

## 6. Implementation decisions

| Decision | Reasoning | Alternatives | Result |
|---|---|---|---|
| Real estate first, general core | Concrete needs protect against empty abstraction | General platform first | Working application with a reusable core |
| Report Studio inside CASMIQ first | Learn from one consumer | Separate product from the start | Definitions and datasets ready for later extraction |
| Broad library extraction postponed | No second consumer | Extract all shared code now | Less effort without use |
| New customers by request, operator provisions | Isolation, control and support in the early phase | Immediate shared workspace | Safer, but not instant |
| Manual subscription administration first | Prices are not decided | Payment integration now | No automated billing |
| Scripted assistant before a model | Test interaction, safety and presentation without cost or uncertainty | Start with a model | Interface and contract tested |
| No customer data to external AI yet | Privacy controls and agreements are missing | Early use with consent only | AI evaluation uses synthetic data |

## 7. Dependencies and assumptions

| Item | Type | If it does not hold |
|---|---|---|
| Provider approves the requested permissions | External dependency | Continue with forms, import and connector |
| The host supports frequent scheduled jobs and sufficient resources | Assumption, partly observed in staging | Move to another host. The application does not depend on one provider |
| MJETHRO-AI becomes deployable and supports contract version 1 | Internal dependency | JANE stays a prototype, CASMIQ is unaffected |
| Pilot organizations agree to measurement | Assumption | Results remain qualitative |
| Legal review confirms notices and retention | External dependency | No real customer data |
| Engineering capacity | Unknown | Order matters more than parallel work |

## 8. Traceability

| Requirement | Capabilities | Current implementation | Remaining work | Work package | Flow | Acceptance evidence |
|---|---|---|---|---|---|---|
| One accountable owner | CAS-LEA-03, 04 | Implemented | Live use | WP-05 | [3.2](04-PROCESS-AND-DESIGN-FLOWS.md#32-claim-and-handover) | Concurrency tests, pilot history |
| No lost inquiry | CAS-LEA-01, 05, 06 | Implemented with simulation, attribution unmerged | Live proof, merge | WP-01, WP-04 | [3.1](04-PROCESS-AND-DESIGN-FLOWS.md#31-inquiry-intake-and-assignment) | Provider list equals ledger |
| Timely follow-up | CAS-LEA-02, CAS-ENG-02 | Implemented with defaults | Business targets, task changes | WP-06 | [3.3](04-PROCESS-AND-DESIGN-FLOWS.md#33-attention-and-follow-up) | Response measured against a baseline |
| Coordinated viewing | CAS-REA-02, 04 | Implemented | Pilot | WP-05 | [3.4](04-PROCESS-AND-DESIGN-FLOWS.md#34-viewing-with-transport) | No-show and conflict rates |
| No conflicting hold | CAS-REA-03 | Implemented | Policy line merge | WP-01 | [3.5](04-PROCESS-AND-DESIGN-FLOWS.md#35-reservation) | Concurrency test |
| Governed decisions | CAS-REQ-01 | Implemented | Task-oriented approval view | WP-06 | [3.6](04-PROCESS-AND-DESIGN-FLOWS.md#36-internal-request) | Decision history |
| Shared facts | CAS-RPT-01, 02 | Implemented | Confirm definitions | WP-10 | [8.1](04-PROCESS-AND-DESIGN-FLOWS.md#81-report-creation-and-viewing-existing) | Figure equals records |
| Permission-bound assistance | CAS-AIA-01, 02, 04 | Prototype and unmerged | Engine connection, evaluation | WP-07, WP-08 | [6.1](04-PROCESS-AND-DESIGN-FLOWS.md#61-question-and-answer-with-live-records) | Permission matrix, evaluation set |
| Configurable processes | CAS-WFL-01, 02 | Rules only | Workflow Studio | WP-09 | [7.3](04-PROCESS-AND-DESIGN-FLOWS.md#73-proposed-long-running-process-with-workflow-studio) | Restart test, two audits |
| Generated analytics | CAS-RPT-04 | None | All | WP-10 | [8.3](04-PROCESS-AND-DESIGN-FLOWS.md#83-generative-analytics-proposed) | Equality with manual report |
| Reasoned matching | CAS-MAT-01, 02 | Data foundation only | All | WP-11 | [9.2](04-PROCESS-AND-DESIGN-FLOWS.md#92-proposed-matching) | Relevance on labelled set |
| Self-service start | CAS-PLT-04, 05 | Unmerged, manual provisioning | Hosted walk-through | WP-03 | [4.6](04-PROCESS-AND-DESIGN-FLOWS.md#46-visitor-and-new-customer-self-service-line) | Time to first lead |
| Recoverable operation | CAS-PLT-04 | Tools and rehearsals | Drill on host | WP-02 | [03, section 10](03-ARCHITECTURE-AND-TECHNOLOGY.md#10-security-reliability-and-scalability) | Measured restore |
| Reuse in another industry | CAS-PLT-01 | Boundaries tested | Proof | WP-12 | [11.5](04-PROCESS-AND-DESIGN-FLOWS.md#115-scenario-e-a-different-industry) | Solution without real estate |

## 9. Open questions

| # | Question | Blocks |
|---|---|---|
| Q20 | Which functions of the self-service and candidate lines belong to the first release? | WP-01 |
| Q21 | Is the recommended phase order approved? | All |
| Q22 | Who accepts each stage gate? | All |
| Q23 | Which test results are mandatory for a release, given that no hosted automation enforces them? | WP-01, WP-02 |

---

[CASMIQ documentation index](README.md) · Previous: [Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md) · Next: [Readiness and validation](06-READINESS-AND-VALIDATION.md)
