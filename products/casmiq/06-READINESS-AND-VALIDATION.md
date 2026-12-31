# 06. CASMIQ: Readiness and validation

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.2 (source and live-check update of 31 December 2026) |
| **Revision date** | 31 December 2026 |
| **Documentation status** | Updated edition, for review by the product owner |
| **Implementation status** | Evaluation and controlled pilot preparation. No production customer |
| **Source revision** | `main` `ff5b3f40` (29 December 2026) ([explanation](README.md#source-revision)) |
| **Evidence** | Source read of `ff5b3f40`, live URL checks of 31 December 2026, screenshots of 25 December 2026, and the test tables below |
| **Related documents** | [README](README.md) · [01](01-PURPOSE-AND-VISION.md) · [02](02-DESIGN-AND-SPECIFICATIONS.md) · [03](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [04](04-PROCESS-AND-DESIGN-FLOWS.md) · [05](05-IMPLEMENTATION-PLAN.md) · [07](07-ROADMAP.md) · [Master context](MASTER-CONTEXT.md) |
| **Open questions** | Last section of this document |

## Contents

1. [Summary](#1-summary)
2. [Current implementation](#2-current-implementation)
3. [Capability readiness matrix](#3-capability-readiness-matrix)
4. [Product showcase](#4-product-showcase)
5. [Demonstration scenarios](#5-demonstration-scenarios)
6. [Engineering readiness and testing](#6-engineering-readiness-and-testing)
7. [Success metrics](#7-success-metrics)
8. [Supporting evidence](#8-supporting-evidence)
9. [Discrepancies found](#9-discrepancies-found)
10. [Open questions](#10-open-questions)

## 1. Summary

| Question | Answer |
|---|---|
| Does the application work? | Yes, as a functional prototype and MVP. The core operations are implemented and covered by automated tests |
| Is it in production? | **No.** There is a staging environment with synthetic data. No customer organization uses CASMIQ |
| Is there revenue or a measured customer result? | **No.** The product is pre-revenue and no pilot has been run |
| Is there AI in it? | The JANE broker is on `main` and off by default. A separate controlled preview exists at jane.casmiq.uk. **This edition does not claim that a model answers ordinary CASMIQ demonstration users** |
| Is it one release? | Source is one `main` line. There is still no tagged release |
| What prevents a launch with real customers? | Consolidation into one tested release, proof on the target host including restore, live provider verification, legal and privacy review, commercial terms |

**Overall classification: evaluation and controlled pilot preparation.** This is the classification of the project's own release review of the self-service line, which found that line not ready to merge at that time.

## 2. Current implementation

| Area | Description |
|---|---|
| **Repository** | One private source repository with server, browser application, contracts, tests and decision records |
| **Runtime** | One server application, a relational database and scheduled background work |
| **Installation model** | One installation for each customer organization |
| **Modules** | 60 module manifests on `main` `ff5b3f40` |
| **Contracts** | 737 described API operations, 86 event schemas and a capability catalog with 715 entries |
| **Tests present** | 627 server test files, 426 browser-application test files and 57 browser journey files |
| **Prototypes** | JANE interface, relationship summary |
| **Demonstration data** | Generators for fictional companies with teams, leads, viewings and history |

The catalog contains more entries than existing functions because it also names gaps. Counts above were taken from the files on `ff5b3f40`.

## 3. Capability readiness matrix

Status words are defined in [document 02, section 1](02-DESIGN-AND-SPECIFICATIONS.md#1-how-to-read-this-specification). "Implemented" does not mean "validated with customers".

| Capability | Status | Evidence | Known limitations | Dependencies | Validation required |
|---|---|---|---|---|---|
| [CAS-IDN-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-idn-01) Identity and session assurance | **Implemented** | Code, automated tests, screens | Mail delivery depends on the installation | Foundation modules | Sign-in, recovery and second factor on the production host |
| [CAS-ORG-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-org-01) Organization, teams and hierarchy | **Implemented** | Code, automated tests, screens | No screen to delete a team | Foundation modules | Pilot with a real structure |
| [CAS-ACC-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-acc-01) Roles, permissions and data scope | **Implemented** | Code, permission and isolation tests | No custom roles. No screen for record shares | Foundation modules | Independent review of the role matrix |
| [CAS-WSP-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-wsp-01) Role workspaces and daily work | **Implemented** | Code, browser tests, screenshots | Rollout to all roles is staged | Foundation modules | Usability test per role |
| [CAS-CNT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-cnt-01) Contacts, companies and customer history | **Implemented** | Code, automated tests, screenshot | Exact matching only | Foundation modules | Duplicate rate with real data |
| [CAS-LEA-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-01) Lead capture and intake | **Implemented** | Code, automated tests for each intake path | Website forms off by default | Foundation modules | Import of a real customer file |
| [CAS-LEA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-02) Qualification, status and attention | **Implemented** | Code, automated tests, screenshots | Interval and targets are defaults | Foundation modules | Business confirmation of definitions |
| [CAS-LEA-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-03) Ownership, claims and handover | **Implemented** | Code, tests with parallel processes, screenshot | None known in the core function | Foundation modules | Use by a real team |
| [CAS-LEA-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-04) Lead routing | **Implemented** | Code, automated tests, dry run | No learned distribution | Foundation modules | Rules of a real organization |
| [CAS-LEA-05](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-05) Meta Lead Ads connection and synchronization ledger | **Requires verification** | Code, tests with a simulated provider | Provider review not submitted, no live delivery recorded | Provider | Live test Page, comparison of ledger and provider |
| [CAS-LEA-06](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-06) Multi-source inquiries and project attribution | **Implemented** | Code on `main`, including project-question mapping | Live provider identifiers still depend on Meta verification | CAS-LEA-05 | Live identifiers from the provider |
| [CAS-ENG-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-eng-01) Activities and timeline | **Implemented** | Code, automated tests, screenshot | No telephony integration | Foundation modules | Quality of logging in a pilot |
| [CAS-ENG-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-eng-02) Tasks, follow-up and escalation | **Implemented** | Code, automated tests | No screen to reschedule or reassign | Foundation modules | Cadence decision |
| [CAS-ENG-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-eng-03) Calendar and scheduling view | **Implemented** | Code, automated tests, screenshot | External copy in test mode | Google account for the copy | Real calendar account |
| [CAS-ENG-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-eng-04) Messaging channels | **Requires verification** | Code, tests with a simulated provider | Replies off by default | Provider | Live channel and provider approval |
| [CAS-DEA-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-dea-01) Deals and pipeline | **Implemented** | Code, automated tests, screenshot | No accounting link | Foundation modules | Conversion definition |
| [CAS-DEA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-dea-02) Forecast and goals | **Implemented** | Code, automated tests | Optional. Weights are defaults | Foundation modules | Comparison with real results |
| [CAS-REA-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-rea-01) Property records | **Implemented** | Code, automated tests, screenshot | No attribute search, project is not an entity | Foundation modules | Real inventory import |
| [CAS-REA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-rea-02) Property viewings (trippings) | **Implemented** | Code, automated tests, browser journey | None known in the core function | Foundation modules | Pilot |
| [CAS-REA-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-rea-03) Reservations (holds) | **Implemented** | Code, automated tests, screenshot | Optional per installation | Foundation modules | Policy confirmation |
| [CAS-REA-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-rea-04) Transport for viewings | **Implemented** | Code, automated tests, screenshot | No route planning | Foundation modules | Pilot with a dispatcher |
| [CAS-REQ-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-req-01) Requests and approvals | **Implemented** | Code, automated tests, screenshot | Sequential steps only | Foundation modules | Real request types |
| [CAS-WFL-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-wfl-01) Rule-based automation and business rules | **Implemented** | Code, automated tests, screenshot | No branching or waiting | Foundation modules | Rules chosen by a customer |
| [CAS-WFL-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-wfl-02) Workflow Studio integration | **Planned** | None | Not designed in detail | Workflow Studio | Contract and prototype |
| [CAS-RPT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-rpt-01) Operational dashboards and reports | **Implemented** | Code, automated tests, screenshots | Some definitions are defaults | Foundation modules | Confirmation of metric dictionary |
| [CAS-RPT-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-rpt-02) In-app Report Studio | **Implemented** | Code, automated tests, screenshot | No joins, undo, schedule or server PDF | Foundation modules | Reports made by business users |
| [CAS-RPT-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-rpt-03) My Reports and prompt-to-template | **Implemented** | Code, automated tests, screenshot | Keyword matching, not AI | Foundation modules | Usefulness for agents |
| [CAS-RPT-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-rpt-04) Report Studio product and generative analytics | **Planned** | None | Depends on dataset contract and AI position | Report Studio, MJETHRO-AI | Evaluation set |
| [CAS-AIA-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-aia-01) JANE conversation interface | **Prototype** | Code, unit and browser tests, screenshots | Scripted replies, off by default, no stored conversation | Foundation modules | Usability test |
| [CAS-AIA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-aia-02) JANE live connection and delegated identity | **Requires verification** | Code and tests on `main`, off by default | Live run of deployed CASMIQ against the real runtime not verified in this edition | MJETHRO-AI, data decision | End-to-end run, adversarial tests |
| [CAS-AIA-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-aia-03) Relationship summary pilot | **Prototype** | Code, automated tests | Demonstration only, off by default | Foundation modules | Quality evaluation |
| [CAS-AIA-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-aia-04) Conversational operations with confirmation | **Implemented** | Prefilled task form on `main` | One action. Live AI use depends on CAS-AIA-02 | CAS-AIA-02 | Further forms, idempotency |
| [CAS-MAT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-mat-01) Interest and requirement foundation | **Implemented** | Code, automated tests | No structured requirement profile | Foundation modules | Data completeness |
| [CAS-MAT-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-mat-02) Intelligent matching | **Conceptual** | None. A search of the source found no scoring, recommendation or learning code | Everything is open | CAS-MAT-01, ownership decision | Research and labelled examples |
| [CAS-DOC-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-doc-01) Documents and templates | **Implemented** | Code, automated tests | No electronic signature | Storage provider (optional) | Storage provider account, legal text review |
| [CAS-DAT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-dat-01) Import, export and saved views | **Implemented** | Code, automated tests | Row limits | Foundation modules | Real files |
| [CAS-PLT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-plt-01) Module system, plugins and configuration | **Implemented** | Code, architecture tests, screenshot | Bundled plugins only | Foundation modules | Third-party plugin |
| [CAS-PLT-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-plt-02) API, events, webhooks and capability catalog | **Implemented** | Code, contract tests, catalog | No idempotency key on several create operations | Foundation modules | External integrator |
| [CAS-PLT-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-plt-03) Audit, privacy and retention | **Implemented** | Code, automated tests | Retention off until chosen | Foundation modules | Legal review |
| [CAS-PLT-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-plt-04) Provisioning, subscription and operations | **Implemented** | Scripts, tests, staging releases, rehearsals | No production customer, no restore on the host, manual billing | Host | Host drill |
| [CAS-PLT-05](02-DESIGN-AND-SPECIFICATIONS.md#cas-plt-05) Self-service access and public demonstration | **Implemented** | Code on `main`. Live demo checked on 31 December 2026 | Landing says free trials open soon. Manual provisioning remains | Host, plans | Hosted walk-through of sign-up |

```mermaid
pie showData title Capabilities by status
    "Implemented" : 33
    "Requires verification" : 3
    "Prototype" : 2
    "Planned" : 2
    "Conceptual" : 1
```

The number of capabilities is not a measure of completeness, because capabilities differ greatly in size.

## 4. Product showcase

All images are **actual screens** of the application, captured on December 25, 2026 from a local build in sample mode. People, companies, telephone numbers, prices and results are **fictional**. No image shows a customer, and no figure in an image is a business result.

- Images without JANE: captured on 25 December 2026 from the then self-service line `e2a2491`, now merged to `main`.
- Images with JANE: captured on 25 December 2026 from the then candidate line `742c2df`, scripted replies, now merged to `main`.
- Live captures of 31 December 2026: [assets/screenshots/live-2026-12-31](assets/screenshots/live-2026-12-31/).

### 4.1 The agent's day

![My Day](assets/screenshots/agent-my-day.webp)

*My Day: overdue and due work, sales progress, schedule. Capability CAS-WSP-01.*

![Leads list with attention and first response](assets/screenshots/agent-leads.webp)

*Leads: status tabs with counts, reasons for attention, first response, next action. CAS-LEA-02.*

![Lead page](assets/screenshots/lead-record.webp)

*One inquiry: attention, other inquiries of the customer, possible deal, offered handover. CAS-LEA-02, CAS-LEA-03.*

![Contact page](assets/screenshots/contact-360.webp)

*One customer: deals, inquiries, timeline, possible duplicates that only a person can merge. CAS-CNT-01.*

| My Day on a phone | Leads on a phone |
|---|---|
| ![My Day at phone width](assets/screenshots/phone-my-day.webp) | ![Leads at phone width with contact actions](assets/screenshots/phone-leads.webp) |

### 4.2 Property sales

![Deals board](assets/screenshots/deals-board.webp)

*Deals by stage with totals. CAS-DEA-01.*

![Properties](assets/screenshots/properties.webp)

*Properties with price and state, including the derived "On hold". CAS-REA-01.*

![Calendar](assets/screenshots/calendar.webp)

*Viewings (trippings) with transport state, and dated tasks. CAS-ENG-03, CAS-REA-02.*

![Reservations](assets/screenshots/reservations.webp)

*Holds with states and expiry. CAS-REA-03.*

![Transport](assets/screenshots/logistics.webp)

*Transport requests. One is flagged because its viewing changed. CAS-REA-04.*

### 4.3 Management and operations

![Team page](assets/screenshots/team-command-center.webp)

*Team workload and leads by arrival time. The page states that shading shows volume and not quality. CAS-RPT-01.*

![Lead routing](assets/screenshots/lead-routing.webp)

*Routing rules in order. CAS-LEA-04.*

![Requests](assets/screenshots/requests.webp)

*Internal requests with type, state and priority. CAS-REQ-01.*

![Automation rule](assets/screenshots/automation-rule.webp)

*A published rule with version and run history. CAS-WFL-01.*

![Modules](assets/screenshots/modules.webp)

*Modules with dependencies and sensitive capabilities. CAS-PLT-01.*

### 4.4 Reporting

![Reporting overview](assets/screenshots/reporting.webp)

*Overview compared with the previous period. CAS-RPT-01.*

![Report Studio templates](assets/screenshots/report-studio-templates.webp)

*In-app Report Studio: templates by category. CAS-RPT-02.*

![My Reports](assets/screenshots/my-reports.webp)

*My Reports: the page states that no AI service is used. CAS-RPT-03.*

### 4.5 JANE prototype

![JANE side panel](assets/screenshots/jane-side-panel.webp)

*Side panel. The card is a CASMIQ component with records loaded under the person's own access. CAS-AIA-01.*

![JANE workspace view](assets/screenshots/jane-workspace.webp)

*Workspace view: the conversation stays open while the page changes. CAS-AIA-01.*

![JANE task proposal](assets/screenshots/jane-task-proposal.webp)

*A proposed task. "Nothing has been saved" remains visible until the person saves it in the form. CAS-AIA-04.*

## 5. Demonstration scenarios

"Observed" states only what was seen on December 25, 2026 in the preparation of this document. Sample mode uses a simulated server inside the browser, so it proves interface behaviour and not server behaviour. Server behaviour is covered by the tests in section 6.

### DS-01 Daily work of an agent

| | |
|---|---|
| **Objective** | Show how an agent finds and completes the next action |
| **Prerequisites** | Build in sample mode or an evaluation installation with fictional data |
| **Setup** | Sign in as the fictional agent |
| **Roles** | Agent |
| **Inputs** | None |
| **Steps** | 1. Open My Day. 2. Read "Needs action". 3. Open Leads. 4. Open a lead. 5. Read attention and next task |
| **Expected** | Overdue work first, reasons visible, the same state on list and lead page |
| **Observed** | Pages opened with matching content |
| **Evidence** | Section 4.1 |
| **Limitations** | Fictional data, no measurement of time saved |

### DS-02 Handover without a gap

| | |
|---|---|
| **Objective** | Show that the sender stays responsible |
| **Prerequisites** | Two agents and one lead |
| **Setup** | Evaluation installation |
| **Roles** | Two agents |
| **Inputs** | Receiver and reason |
| **Steps** | 1. Offer. 2. Check the holder. 3. Accept as the other agent. 4. Check history |
| **Expected** | The holder changes in step 3 and not in step 1 |
| **Observed** | The offered state and its explanation were seen (lead page). The complete exchange is covered by automated tests and was not repeated by hand |
| **Evidence** | Lead page in section 4.1 |
| **Limitations** | As stated |

### DS-03 Viewing with transport

| | |
|---|---|
| **Objective** | Show a viewing, its transport and a change |
| **Prerequisites** | Contact, property, driver, vehicle |
| **Setup** | Sample data |
| **Roles** | Agent, manager as dispatcher |
| **Inputs** | Date, pickup, passengers |
| **Steps** | 1. Open Calendar. 2. Open Transport. 3. Find the flagged request |
| **Expected** | State of transport on the viewing, flag after a change |
| **Observed** | Both states were visible |
| **Evidence** | Section 4.2 |
| **Limitations** | Creation was not repeated by hand in this session |

### DS-04 Built-in automation

| | |
|---|---|
| **Objective** | Show a rule that explains its own runs |
| **Prerequisites** | A published rule |
| **Setup** | Sample data |
| **Roles** | Manager |
| **Inputs** | None |
| **Steps** | 1. Open Automation. 2. Open "Call new website leads". 3. Read version and run history |
| **Expected** | One matched run with a task and one skipped run with a reason |
| **Observed** | As expected, with sample history |
| **Evidence** | Section 4.3 |
| **Limitations** | The history is sample data and not a live run |

### DS-05 Self-made report

| | |
|---|---|
| **Objective** | Show reporting without code |
| **Prerequisites** | Report Studio module |
| **Setup** | Sample data |
| **Roles** | Manager |
| **Inputs** | A template |
| **Steps** | 1. Open Report Studio. 2. Choose a template. 3. Change a filter. 4. Save and share. 5. Open as another person |
| **Expected** | Two people see figures according to their scope |
| **Observed** | Step 1 and the list of templates. The remaining steps were not repeated by hand |
| **Evidence** | Section 4.4 |
| **Limitations** | As stated |

### DS-06 JANE with scripted replies

| | |
|---|---|
| **Objective** | Show conversation beside work and a proposal that a person controls |
| **Prerequisites** | A build with the scripted assistant |
| **Setup** | Sample data |
| **Roles** | Manager |
| **Inputs** | "What should I focus on today?", "Open my new leads", "Create a follow-up task" |
| **Steps** | 1. Ask in the side panel. 2. Change to the workspace view and ask to open leads. 3. Change to full page and ask for a task |
| **Expected** | Live card, page opened, proposal that is not saved |
| **Observed** | As expected in all three steps |
| **Evidence** | Section 4.5 |
| **Limitations** | **No AI.** Only prepared questions work |

### DS-07 Proposed: integrated journey

Inquiry, briefing by JANE with a real model, matching, viewing, process and generated report ([document 04, section 11.1](04-PROCESS-AND-DESIGN-FLOWS.md#111-scenario-a-from-social-media-inquiry-to-viewing)). **Cannot be demonstrated today.** It must not be shown without a label that identifies the conceptual parts.

## 6. Engineering readiness and testing

### 6.1 Tests executed for this documentation

A new server run on in-memory SQLite was started on 31 December 2026 against `main` `ff5b3f40`. The result is recorded in section 6.1a when the run finishes. SQLite is not MySQL verification. No live provider and no paid API key were used.

The earlier runs below were made on December 25, 2026 in an isolated cloud environment, without access to any installation. They remain historical evidence for that edition.

| Suite | Revision | Result |
|---|---|---|
| Server tests: unit, integration, feature, regression, on in-memory SQLite | Main `594e775` | 4,008 tests: 3,982 passed, 6 skipped, **20 failed**. All 20 are in the generator of demonstration data. It refused a fixed sample date that has passed since the tests were written |
| The same 23 generator tests after a correction was merged the same morning | Main `57b1a82` | 23 passed |
| Browser application unit and component tests | Main `594e775` | 2,389 tests: 2,388 passed, 1 failed in the parallel run. The failing file passed when it was repeated alone (5 of 5), so the test appears to be sensitive to load |
| Browser journeys against the simulated server | Main `57b1a82` | 214 passed, 7 skipped |
| Assistant broker and delegated identity | Candidate `742c2df` | 128 passed |

The two main revisions differ only in the demonstration-data generator.

**Reading these results correctly.** In-memory SQLite is a quick check. It does not replace a run on the server database engines. The journeys use a simulated server. No provider, no AI model and no production host took part.

### 6.1a Server run of 31 December 2026

| Suite | Revision | Result |
|---|---|---|
| Server tests on in-memory SQLite | `main` `ff5b3f40` | 4,527 tests: 4,449 passed, 77 skipped, **1 failed**. The failure is `SetupAccessTest` expecting the MySQL driver check to pass. This documentation environment had SQLite PDO and did not have the MySQL PDO extension. The run is not MySQL verification |



### 6.2 Tests recorded by the project and not repeated here

| Suite | Recorded result | Date |
|---|---|---|
| Server tests on MySQL 8.4 and MariaDB 11.8, main line | Passed, about 3,430 on each engine | 2026-12-06 |
| Server tests on both engines, self-service line | Passed, 4,136 on each engine | 2026-12-11 |
| Portability run on PostgreSQL 17 | Passed, 2,844 | 2026-12-04 |
| Rehearsal of release and rollback scripts | Passed in a test environment | December 2026 |
| Journeys against a live local server | An earlier run passed. In the latest recorded run most journeys failed because the suite had not followed changes in the application | 2026-12-11 |

**Not found:** a complete run on a server database engine for the present main or candidate revision, a run in browsers other than Chromium, a load test on the target host, an external security test, and any live provider test.

### 6.3 Engineering assessment

| Area | Assessment | Gap |
|---|---|---|
| **Build** | Reproducible from locked dependencies. Built and run for this document | Three lines |
| **Tests** | Broad at several levels, including concurrency and permissions | Date- and load-sensitive tests, live-server journeys out of date, no enforced run |
| **Integration** | Contracts and simulators | Live evidence |
| **Security** | Server-side control, isolation, audit, assurance programme | External test, completion of host-related measures |
| **Performance** | Automated statement and index budgets | Measurement on the host |
| **Reliability** | Transactional events, retries, visible exceptions | Observation over time |
| **Backup and recovery** | Tools and rehearsals | Restore on the target host with time measurement |
| **Monitoring** | Health and heartbeat functions | Alerts that reach a person |
| **Deployment** | Staging releases have been made. An installation for production qualification is being prepared | Production not live |
| **Release management** | Decision record and checklist | Version tags, release notes, one candidate |
| **Legal and privacy** | Functions for rights, consent and retention | Professional review of texts, periods and roles |

### 6.4 Conditions for a first pilot with real data

1. One frozen revision with complete results on the target database engine.
2. A restore demonstrated on the target host.
3. Monitoring with a named recipient.
4. Working mail for invitations and recovery.
5. Privacy notice, agreement and retention approved.
6. Live provider verification, or a pilot that uses forms and import only.
7. A baseline measurement and a support contact.

## 7. Success metrics

No target below has been approved, and **no value has been measured with customers**. The targets are proposals for the pilot plan. A baseline has to be taken first.

| Metric | Definition | Proposed target | Measured |
|---|---|---|---|
| **Task completion** | Share of defined tasks that a user completes without help | At least 90% in a usability test | Not measured |
| **First response** | Median time from arrival to first recorded customer contact | To be set from the baseline | Not measured |
| **Leads without a holder** | Share of open leads that are in a pool longer than an agreed time | Close to zero | Not measured |
| **Forgotten customers** | Open leads without contact for longer than the interval | At least a clear reduction from the baseline | Not measured |
| **Reporting effort** | Time to produce the weekly report | To be set from the baseline | Not measured |
| **Workflow success** | Rule runs without failure | At least 99% | Not measured in use |
| **Synchronization completeness** | Provider items with a final state in the ledger | 100% | Simulation only |
| **AI permission safety** | Reads outside the person's rights in the test matrix | 0 | Covered by tests with a simulated runtime, not with the engine |
| **AI answer quality** | Correct and sufficient answers in an evaluation set | To be set with the evaluation set | Not measured |
| **AI proposals corrected** | Share of proposals changed before saving | Observe, no target at first | Not measured |
| **Matching relevance** | Relevant results among the first five | To be set after the baseline method | Not applicable yet |
| **Report accuracy** | Equality of figure and record list | 100% | Covered by tests, not by a business audit |
| **Response time** | 95th percentile of list reads on the host | Under 500 ms | Not measured on the host |
| **Reliability** | Availability in service hours | To be set | Not measured |
| **Recovery** | Data loss and time to restore | Within the decided objectives | Not proven on the host |
| **Adoption** | Weekly active share of invited users | To be set from pilot size | Not measured |

**AI evaluation should include:** understanding of English, Filipino and mixed language as agents use it, ambiguous names, missing records, forbidden records, hidden instructions in customer text, wrong or outdated context, and refusal quality. No statement about language support is made before this evaluation.

## 8. Supporting evidence

| Evidence | Where | Access |
|---|---|---|
| Screenshots | [assets/screenshots](assets/README.md) | Public |
| Test runs of December 25, 2026 | Section 6.1 | Public summary |
| Source, decision records, test records | Private CASMIQ source repository | Authorized people |
| Staging demonstration | [staging.casmiq.uk](https://staging.casmiq.uk) | Reachable on 31 December 2026. Demo and sign-in pages rendered. Live commit not confirmed |
| Public landing | [casmiq.uk](https://casmiq.uk) | Reachable on 31 December 2026. Sample-data labels present |
| Application host | [app.casmiq.uk](https://app.casmiq.uk) | Sign-in page reachable on 31 December 2026. Health endpoint reported degraded |
| JANE preview | [jane.casmiq.uk](https://jane.casmiq.uk) | Controlled preview. Credentials not published |
| Releases | [releases](releases/README.md) | None published |

## 9. Discrepancies found

| # | Discrepancy | Treatment here |
|---|---|---|
| D1 | Earlier documents in this directory called the architecture "proposed, not as-built". The application is largely built | Replaced by as-built descriptions with status |
| D2 | Ecosystem pages call Report Studio "planned", while an in-app implementation exists | Both are true for different things. The in-app function is CAS-RPT-02, the product is planned |
| D3 | The repository instructions and the startup submission called JANE "customer-facing", while the product brief and the MJETHRO-AI documents describe an agent for users inside CASMIQ | Resolved on December 25, 2026. JANE is the agent for the sales CRM and is not customer-facing. The wording was corrected |
| D4 | Ecosystem pages placed JANE in "preview branches only". The live connection is now on `main`, off by default, and a controlled preview site exists | Corrected in this edition. Commercial deployment is still not claimed |
| D9 | 25 December CASMIQ documents described three unmerged lines | Those commits are ancestors of `ff5b3f40`. This edition reads one `main` line |
| D10 | Product notes call `app.casmiq.uk` production. Ecosystem notes called it a planned production address | Both hosts answer. This edition does not claim commercial production or customers |
| D5 | CASMIQ is described as a "real estate sales CRM" in several places and as intelligent business operations in the new positioning | This set uses the new positioning and states the present market |
| D6 | The CASMIQ name is complete only on the self-service line. An earlier working name remains in parts of the main line | Part of WP-01 |
| D7 | Some project status pages are older than the code | Code and tests were given priority |
| D8 | "My Reports" has a prompt field that could be mistaken for AI | Described as keyword matching, as the page itself says |

## 10. Open questions

| # | Question |
|---|---|
| Q24 | Which revision runs in staging, and is it the one to be shown to reviewers? |
| Q25 | Which pilot organizations, period and baseline will be used? |
| Q26 | Who confirms the metric definitions that run on defaults? |
| Q27 | Should tests that depend on the date or on load be corrected before the release candidate? |

---

[CASMIQ documentation index](README.md) · Previous: [Implementation plan](05-IMPLEMENTATION-PLAN.md) · Next: [Roadmap](07-ROADMAP.md)
