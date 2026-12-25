# 06. Readiness and validation

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | Authoritative record of status for all documents |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | Tests and demonstrations executed on 2026-12-25, listed in sections 3 and 5 |
| Related | [02 Design](02-DESIGN-AND-SPECIFICATIONS.md), [05 Plan](05-IMPLEMENTATION-PLAN.md), [07 Roadmap](07-ROADMAP.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

**Contents:** [1 Current implementation](#1-current-implementation) · [2 Readiness matrix](#2-readiness-matrix) · [3 Demonstrations](#3-demonstrations) · [4 Showcase](#4-product-showcase) · [5 Test evidence](#5-test-evidence) · [6 Test catalog](#6-test-catalog) · [7 AI validation](#7-ai-assisted-workflow-validation) · [8 Metrics](#8-success-metrics) · [9 Gaps](#9-gaps-and-differences) · [10 Evidence](#10-supporting-evidence)

## 1. Current implementation

**In one paragraph.** Workflow Studio exists as a separate platform in development. A process can be edited in the browser, stored, checked, published as an unchangeable version and executed reliably through the service, including waiting for a human decision, deadlines, repetition after errors and continuation after a crash. Three real actions can run. Processes cannot yet start by themselves, and the browser screens for runs, tasks, approvals and reports still show simulated data. Nothing is in production, there is no pilot, and CASMIQ is not connected.

> **CASMIQ's built-in workflows and automation rules are not evidence that Workflow Studio is finished.** They are separate functions of a separate product. They are listed below because they are useful foundations for the integration.

### 1.1 The five categories

| Category | What exists | Where | Status |
|---|---|---|---|
| **A** Fixed application workflows | Life cycles of leads, deals, tasks, handovers and reservations with enforced state changes | CASMIQ | Working in staging with sample data |
| **B** Configurable mechanisms | Automation rules with review, publication and trial run; request types with approval chains; routing; follow-up sequences; reminder and escalation settings | CASMIQ | Working in staging; automation rules off by default |
| **C** Reusable components | Events with versioned contracts, signed delivery, audit, plugin interface, capability catalog, central permissions | CASMIQ | Working; machine access and outbound delivery off by default |
| **D** Workflow Studio platform | Studio, definition service, engine, action framework, tasks, agent | Own repository | Development preview |
| **E** Independent multi-application product | Contracts and decisions | Documents | Planned |

### 1.2 Existing mechanisms in detail

| Subject | Workflow Studio platform | CASMIQ |
|---|---|---|
| Workflow functions | General definitions with eight step kinds | Fixed life cycles |
| Automation | Three executable actions | Rules with eight event types and four action types. By design they do not send messages to customers, change responsibility or delete records |
| Approval | One decision per step, due time, timeout path | Record approvals; request chains with substitutes and escalation |
| Events | Envelope contract only | Recorded with the transaction; signed delivery |
| Scheduling | Timers inside a run | Regular background jobs |
| Background processing | Durable engine with workers | Queue and scheduled jobs |
| Configuration | Definitions, connections, roles | Business rules as data, automation packages |
| Prototypes | Marketplace, templates, page publisher, custom action creator, reports, keyword assistant | Assistant screen with scripted answers, off by default |
| Partly built | Assignment, escalation and warning time are stored, not enforced | Workflow specifications in planning documents, not built |

## 2. Readiness matrix

| Label | Meaning in this documentation |
|---|---|
| **Implemented** | On `main`, works end to end within its stated scope, and has automated tests. Not a production approval |
| **Prototype** | On `main` and demonstrable, but an essential part is missing, temporary or simulated |
| **In development** | Substantial code exists on an unmerged branch, or `main` holds only part of the function |
| **Planned** | Accepted or proposed work with a design, no working implementation |
| **Conceptual** | An idea or possible use without an implementation design |
| **Requires verification** | Code or a claim exists, but the evidence is not sufficient |

"(service)" means that the function works through the service and engine, while the Studio screen does not use it yet.

| ID | Capability | Status | Evidence | Main limitation | Validation still needed |
|---|---|---|---|---|---|
| C-01 | Visual canvas editing | Prototype | Browser tests: editing, saving, reopening | No undo, export or shared editing | Usability and accessibility tests |
| C-02 | Step list, inspector and multiple views | Prototype | Browser tests: typed text, selection and position kept | Forms not generated from action schema | Test with process owners |
| C-03 | Workflow templates | Prototype | Five templates in source; screenshot | Fixed gallery | Template review process |
| C-04 | Definition format and draft storage | Implemented | Service tests: save, conflict, isolation | One trigger, no loops | Format change with old definitions |
| C-05 | Workflow validation | Implemented | Service tests; more than twenty problem codes | G-05 mismatch | Shared cases with interpreter |
| C-06 | Publishing and immutable versions | Implemented | Service tests; DEMO-2 | No review step | Two-person publishing |
| C-07 | Version comparison, governance and portability | Planned | Revision history only | Nothing else built | All |
| C-08 | Manual and API start | Implemented (service) | Service and end-to-end tests; DEMO-1 | Studio start is simulated | Start through the screen |
| C-09 | Form submission trigger | Prototype in the browser; server intake planned | Browser prototype | No server intake | Abuse protection |
| C-10 | Business event trigger | Planned | Schema and contract examples | No receiver | All |
| C-11 | Scheduled trigger | Planned | Schema and expression check | No scheduler | All |
| C-12 | Conditional branching | Prototype | DEMO-1; interpreter tests | Yes and no paths fail | Condition builder with test data |
| C-13 | Expressions and data mapping | Implemented (engine) | Interpreter tests | No data picker | Complex data shapes |
| C-14 | Parallel paths, repetition and sub-processes | Planned | None | Cycles are refused | All |
| C-15 | Action registry and connector manifests | Implemented | Service tests: install, lock, refuse changed manifest | Design entries without executor | External connector |
| C-16 | Action execution | Implemented for the listed actions | End-to-end tests with three actions | No application actions | Second application |
| C-17 | Connections and credentials | Implemented (framework); live provider operation Requires verification | Service and end-to-end tests with a stand-in provider | Live provider not verified | Live account, renewal over time |
| C-18 | Customer-hosted action execution | Implemented | Service and end-to-end tests; agent unit tests | Sample data only | Customer network, update process |
| C-19 | Creation of custom actions | Prototype (description only); execution planned | Browser prototype | No execution | Isolation and review |
| C-20 | Durable workflow execution | Implemented | End-to-end tests with forced termination; DEMO-3 | Sequential only | Load and long duration |
| C-21 | Delays, checkpoints and deadlines | Implemented (delay, checkpoint, due time); warnings and calendars planned | End-to-end tests of delay and due time | No calendar, warnings unused | Time zones, many timers |
| C-22 | Retry, timeout and failure paths | Implemented | End-to-end tests with injected errors | Not every action supports a repeat key | Uncertain effects |
| C-23 | Cancellation and automatic recovery | Implemented | End-to-end tests | No undo of completed effects | Backup restore |
| C-24 | Operator repair | Planned | None | Failed runs stay failed | All |
| C-25 | Human tasks | Implemented (service); inbox screen is a Prototype | End-to-end tests | Screen simulated; answers not checked | Real users |
| C-26 | Approvals | Implemented (service); approval screen is a Prototype | End-to-end tests; DEMO-1 | Screen simulated; one approver | Approver experience |
| C-27 | Assignment, escalation, delegation and multi-stage approval | Planned | Fields in the definition | Not enforced | All |
| C-28 | AI-assisted workflow authoring | Planned | Keyword demonstrator, no AI | No AI connection | All |
| C-29 | AI steps in running workflows | Planned | Accepted decision | No executor | All |
| C-30 | Execution monitoring and history | Implemented (service); monitor screen is a Prototype; alerts Planned | Service tests | Screen simulated; no alerts | Operator exercise |
| C-31 | Audit trail | Implemented | Service tests | No export or retention | Audit walkthrough |
| C-32 | Identity, roles and organization isolation | Implemented | Service tests for roles and isolation | Fixed roles | Independent security review |
| C-33 | Outcome reporting | Prototype (simulated data); real measures planned | Prototype screen | Simulated numbers | Measure definitions |
| C-34 | Business application integration | Planned | Draft contract; source comparison | Contracts differ | Joint contract tests |
| C-35 | Workflow-to-application publishing | Prototype (browser only) | Browser prototype | Not connected | Access and forms |
| C-36 | Local execution on a workstation | In development (Workflow Desktop) | Separate repository; tests recorded there, not executed for this review | No installer | Clean Windows installation |

Dependencies of each capability are part of its specification in [02, section 3](02-DESIGN-AND-SPECIFICATIONS.md#3-capability-specifications).

**Overall judgment.** Ready for: internal demonstrations, technical review and preparation of a design partner pilot with sample data. Not ready for: production, sensitive data, unattended operation or claims of business results.

## 3. Demonstrations

All three demonstrations were executed on 2026-12-25 with source `0ad0f49` in a disposable local environment with a real database and a real execution engine. They used the **service interface**, not the Studio screens. The outputs below are observed results. All data is invented.

### DEMO-1 Conditional approval

| Field | Content |
|---|---|
| Objective | Show that a rule selects the path, that the process waits for a person and that each decision has one result |
| Prerequisites | Platform service, database, engine, one worker, one user with the administrator role |
| Setup | Create the workflow from the example in [02, section 4.2](02-DESIGN-AND-SPECIFICATIONS.md#42-content-of-a-definition), validate, publish |
| User roles | Administrator, acting as requester and approver. Separation of the two is not enforced yet |
| Workflow definition | Above 5,000: approval; otherwise accepted. Rejected or expired: declined |
| Limitations | No screen, no assignment check. The validator also reports a harmless "duplicate connection" warning because rejection and timeout lead to the same step |

| Input | Expected | Observed |
|---|---|---|
| Amount -1 | Refused before a run exists | Refused as invalid input |
| Amount 3,000 | Accepted without approval | Completed at "Accepted", no task |
| Amount 3,000 again with the same duplicate key | No second run | First run returned |
| Amount 25,000, approve | Wait, then accepted | Waiting; after approval completed at "Accepted" |
| Same task, second decision "reject" | Refused | Refused as a conflict |
| Amount 8,000, reject | Wait, then declined | Waiting; after rejection completed at "Declined" |

Recorded history of the 25,000 case:

```text
0  needs-approval  started
1  needs-approval  completed  default
2  approve         started
3  approve         waiting
4  approve         completed  approved
5  accepted        started
6  accepted        completed  success
```

**Counter-example.** The same workflow with paths labeled "yes" and "no" in place of the expression and default was published without an error and **failed** at run time with "no matching path". This is gap G-05.

### DEMO-2 Change a process while cases are open

| Field | Content |
|---|---|
| Objective | Show that a new version does not change running work |
| Prerequisites | As DEMO-1 |
| Setup | Version 1 with limit 5,000. Two cases wait for approval |
| Steps | Raise the limit to 10,000; publish version 2; publish identical content again; decide the waiting cases; start a new case with 8,000 |
| Expected | Waiting cases finish as version 1. The new case follows version 2 |
| Observed | Version 2 created. Both waiting cases completed as version 1. The new 8,000 case completed as version 2 without approval. Publishing identical content was refused |
| Limitations | No comparison screen and no rollback function |

### DEMO-3 Survive interruption

| Field | Content |
|---|---|
| Objective | Show that a crash neither loses nor repeats work |
| Prerequisites | As DEMO-1, with the customer report workflow: build a table, approve, wait, finish |
| Steps | Start; when the run waits, **terminate the worker by force**; approve while no worker exists; start a worker; terminate it again during the delay; start another |
| Expected | Run completes; each transition is recorded once; file is correct |
| Observed | Run completed. No duplicate transition. The generated file matched its stored checksum |
| Further cases in the same test | Rejection; expired due time across a restart; cancellation; duplicate start; start while the engine is unavailable; missing executor; separation of organizations; customer records through the agent; upload with repetition after an injected error; withdrawn consent; revoked agent |
| Limitations | One machine, few runs. Google Drive was replaced by a local stand-in that imitates its interface |

### Demonstrations still to be prepared

| Demonstration | Needs |
|---|---|
| Event-triggered start | WP-02 |
| Customer follow-up (scenario A) | WP-07 |
| Automated notification | An executable notification action |
| Multi-stage approval with substitutes | WP-03 |
| Scheduled start | WP-02 |
| AI-assisted classification (scenario B) | WP-08 |
| Complete process through the Studio | WP-01 |

## 4. Product showcase

Authentic screenshots of source `0ad0f49`, captured on 2026-12-25 with built-in sample data. They show the interface, not production use.

| Subject | Image | What is real |
|---|---|---|
| Design canvas | [Visual designer](assets/screenshots/studio-visual-designer.png) | Editing is real; it can also be stored through the service |
| Step and rule configuration | [Step builder](assets/screenshots/studio-step-builder.png) | As above |
| Action selection | [Marketplace](assets/screenshots/studio-action-marketplace.png) | Catalog; most entries cannot run yet |
| Templates | [Templates](assets/screenshots/studio-templates.png) | Five examples |
| Approval | [Approvals](assets/screenshots/studio-approvals.png) | Simulated |
| Execution and history | [Execution monitor](assets/screenshots/studio-execution-monitor.png) | Simulated |
| Phone layout | [Step builder on a phone](assets/screenshots/studio-step-builder-phone.png) | Real layout |

Not available and therefore not shown: trigger settings for a live event, a comparison of versions, a monitor with real runs, an AI step, or a task inside CASMIQ.

## 5. Test evidence

### 5.1 Tests executed for this documentation

Executed on 2026-12-25 on Linux against the stated source revisions.

| Suite | Scope | Result |
|---|---|---|
| Platform service | Definitions, validation, publishing, registry, runs, identity, isolation, connections, agent gateway; real database | **120 passed, 0 failed** |
| Worker unit tests | Expressions, path choice, table output and related functions | **8 passed, 0 failed** |
| Agent unit tests | Local policy and records | **3 passed, 0 failed** |
| End-to-end run test | Real service, database, engine and worker with forced termination | **Passed** |
| Contract check | Schemas, examples, interface description | **All valid** |
| Studio browser tests | Five scripts: workflow list, stored workflows, connections, failed saving, continuity of input | **All five passed** |
| CASMIQ automation | Rules, versions, packages | **80 passed** |
| CASMIQ approvals and requests | Decisions, chains, substitutes, escalation | **154 passed** |
| CASMIQ follow-up sequences and outbound messages | | **92 passed** |
| CASMIQ event contracts and business rules | | **41 passed** |

CASMIQ tests were run with the fast in-memory database. They support statements about CASMIQ mechanisms, **not** about Workflow Studio.

### 5.2 Tests found but not executed

| Tests | Note |
|---|---|
| Studio layout comparison at three widths | Used in the source project's own checks |
| Account service tests | Separate component for identity |
| Workflow Desktop tests | Results are recorded in its repository |
| Full CASMIQ suites, browser tests and tests with its production type of database | Recorded in its own handbook |
| MJETHRO-AI tests | See its [documentation](../mjethro-ai/06-READINESS-AND-VALIDATION.md) |

### 5.3 Tests that do not exist

Load and long-duration tests, restore from backup, independent security test, accessibility audit, user tests, live provider test, any joint test with CASMIQ or MJETHRO-AI.

## 6. Test catalog

Result "passed" refers to the executions above.

### Functional

| ID | Test | Coverage today |
|---|---|---|
| F-01 | Definition validation: structure, cycles, unreachable steps, inputs | Passed |
| F-02 | Trigger matching and filters | Definition only; no execution |
| F-03 | Rule evaluation, default, no match, error | Passed; yes and no labels fail (G-05) |
| F-04 | Definition round trip between Studio and service without loss | Passed |
| F-05 | Parameter resolution and input check | Passed |
| F-06 | Conditional branching end to end | Passed (DEMO-1) |
| F-07 | Approval: approve, reject, expire, second decision | Passed in the service |
| F-08 | Scheduled start | Not possible yet |
| F-09 | Completion, failure and cancellation | Passed |
| F-10 | Action execution and typed output | Passed for three actions |
| F-11 | Old and new version side by side | Passed (DEMO-2) |

### Reliability

| ID | Test | Coverage today |
|---|---|---|
| R-01 | Duplicate events | Not possible yet; duplicate starts passed |
| R-02 | Duplicate action prevention | Passed for file creation and upload |
| R-03 | Repetition with growing pause | Passed with injected errors |
| R-04 | Timeout of action and person | Person passed; action partly |
| R-05 | Partial failure and failure path | Partly |
| R-06 | Worker crash during wait and delay | Passed (DEMO-3) |
| R-07 | Engine unavailable at start | Passed |
| R-08 | Database interruption during a run | To be defined |
| R-09 | Concurrent execution | Simultaneous saving and decisions passed; many runs not tested |
| R-10 | Process running for weeks, with an update in between | To be defined |

### Security

| ID | Test | Coverage today |
|---|---|---|
| SEC-01 | Design without permission | Passed |
| SEC-02 | Publish without permission | Passed |
| SEC-03 | Changed, revoked or unregistered action | Passed for the main cases |
| SEC-04 | Access to another organization's workflows and runs | Passed |
| SEC-05 | Refusal by a connected application | Needs WP-07 |
| SEC-06 | Decision by a person who is not the approver; self-approval | Not enforced yet; needs WP-03 |
| SEC-07 | Invalid definition, oversized or hostile input | Main cases passed; systematic test open |
| SEC-08 | Credentials in history, logs or browser | Stored encrypted; systematic search open |
| SEC-09 | AI result tries to trigger an unapproved action | Needs WP-08 |

## 7. AI-assisted workflow validation

**Nothing has been measured, because no AI step exists.** These are requirements for WP-08.

| ID | Subject | How to evaluate | Condition for use |
|---|---|---|---|
| A-01 | Extraction accuracy | Field by field against reviewed samples | Agreed value per field, reported by language |
| A-02 | Classification accuracy | Correct, wrong and "unknown" per category | Errors in critical categories reported separately |
| A-03 | Structure | Share of answers that pass the schema | Every invalid answer takes the fallback |
| A-04 | Decision assistance | Reviewer accepts, corrects or refuses | Reasons recorded |
| A-05 | Rule compliance | Attempts to violate a rule | No violation in the test set |
| A-06 | Human approval | Consequential proposals without approval | None |
| A-07 | Failure handling | Outage, refusal, timeout, limit | Process continues by fallback |
| A-08 | Fallback | Same process with AI switched off | Completes |
| A-09 | Cost | Usage per completed process | Within the organization's limit |

Test messages must be invented or approved, in the languages customers use, including mixed languages, misspellings and instructions hidden in the text.

## 8. Success metrics

**No operational measurement exists.** Targets are proposed for discussion and must be set with the first process owner before a pilot begins.

| Metric | Definition | Proposed target | Measured |
|---|---|---|---|
| Execution success | Runs that end by a defined path, of all finished runs | Set after two weeks of baseline | None |
| Trigger accuracy | Correct starts, of all relevant events; also false starts | No missed and no double start in the test | None |
| Action reliability | Actions completed without an operator | By action | None |
| Completion time | Start to end, median and slow tenth | Improvement against baseline | None |
| Approval time | Opening to decision | Set by the owner | None |
| Configuration effort | Time from template to published version by a trained owner | Under one hour for a three-step approval | None |
| Manual steps removed | Steps per case before and after | By process | None |
| Developer involvement | Process changes that needed a developer | Decreasing | None |
| Recovery | Time from failure to a safe state | Set by risk | None |
| Duplicate effects | Business effects that happened twice | None | None in tests; no operational value |
| Consistency | Cases that followed the published process | Baseline first | None |
| Adoption | Entitled people who use it each week | Set in the pilot | None |
| Operating cost | Infrastructure and AI cost per completed process | Set in the pilot | None |

Time measurements of people need purpose, transparency and agreement. They serve the process and not the ranking of individuals.

## 9. Gaps and differences

### 9.1 Implementation gaps

| ID | Gap | Effect | Work package |
|---|---|---|---|
| G-01 | Event, schedule and form triggers can be defined but nothing starts them | Every start is manual or by interface | WP-02 |
| G-02 | Assignment, warning time and escalation are stored but not enforced. The right to complete tasks is given by role | Approvals are not yet bound to a named approver | WP-03 |
| G-03 | Studio screens for runs, tasks, approvals, reports and pages use simulated data | The product looks more complete than it is | WP-01 |
| G-04 | Many catalog actions have no executor | A published workflow can fail at such a step | WP-01, WP-07, WP-11 |
| G-05 | Validator accepts yes and no paths that the interpreter does not match | Valid workflow fails at run time | WP-01 |
| G-06 | Draft contract for CASMIQ does not match CASMIQ's real event and identity design | Connector cannot be built from the draft | WP-07 |
| G-07 | No person-bound access for automated work in CASMIQ | Changes with a person's rights are not possible | WP-07 |
| G-08 | No repair of failed runs | Work must be started again | WP-05 |
| G-09 | No measures, alerts or real reports | Problems are found by looking | WP-06 |
| G-10 | No AI connection; the present AI view uses keywords | No AI function may be claimed | WP-08 |
| G-11 | Production foundation incomplete: tested restore, encryption of engine content, shared file storage, retention | No sensitive data, no pilot with real data | WP-12 |
| G-12 | Google Drive not verified with the live service | External operation unproven | WP-12 |
| G-13 | Form answers are not checked against the form; field bindings in the format are ignored | Wrong data can enter a run | WP-01 |
| G-14 | No parallel paths, repetition, sub-process or event wait | Some target processes cannot be modeled | WP-10 |
| G-15 | No comparison, review or rollback function | Governance depends on discipline | WP-04 |

### 9.2 Differences between documents and source

| Subject | Document | Source | Resolution here |
|---|---|---|---|
| Existence of the product | Public pages called Workflow Studio a planned initiative without a detailed description | A separate working platform exists | Called "development preview", with limits stated |
| Architecture | Earlier public text: conceptual components | A smaller structure with one service, workers and an engine | [03, section 2.2](03-ARCHITECTURE-AND-TECHNOLOGY.md#22-components) |
| Position of the milestones | Earlier public roadmap began with an inventory and a prototype | Both exist | [07](07-ROADMAP.md) |
| Platform roadmap | Some finished parts still appear as open in the platform's own roadmap | Code and tests exist | Status here follows the source |
| CASMIQ planning papers | Describe a workflow builder with versions and visual editing | Not built in CASMIQ | Treated as requirements only |
| CASMIQ draft contract of the platform | Assumes event names, contents and access that differ | CASMIQ's own contract is built and tested | Follow CASMIQ (D-11) |
| Studio reports and AI | Screens suggest function | Simulated or keyword-based | Labeled here; to be corrected in the product |

## 10. Supporting evidence

| Evidence | Reference |
|---|---|
| Workflow Studio platform | [crismag/crishub-workflow-platform](https://github.com/crismag/crishub-workflow-platform), private, `main` at `0ad0f49` |
| Architecture decisions | Decision records in the same repository, summarized in [03, section 10](03-ARCHITECTURE-AND-TECHNOLOGY.md#10-architecture-decisions) |
| CASMIQ | Private source, `main` at `57b1a82` |
| MJETHRO-AI | [Public documentation](../mjethro-ai/README.md), source `dbbb206` |
| Report Studio | [Public directory](../report-studio/README.md); standalone source is at the planning stage |
| Workflow Desktop | Private source, `main` at `112c165`, with further unmerged work |
| Internal product notes | [crishub_ecosystem_private](https://github.com/crishubcrm/crishub_ecosystem_private), private |
| Screenshots | [Provenance](assets/screenshots/README.md) |
| Releases | None. See [releases](releases/README.md) |

Private links open only for people with access.
