# 01. CASMIQ: Purpose and vision

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.2 (Workflow Studio's own status corrected to development preview; 1.1 recorded the owner decisions of December 25, 2026) |
| **Revision date** | December 29, 2026 |
| **Documentation status** | First complete edition, for review by the product owner |
| **Implementation status** | Mixed: a working application (functional prototype and MVP) and a broader vision. Each statement is labelled |
| **Source revision** | Main `57b1a82`, self-service line `e2a2491`, candidate line `742c2df` ([explanation](README.md#source-revisions)). Workflow Studio status: platform main `0ad0f49`, see its [readiness record](../workflow-studio/06-READINESS-AND-VALIDATION.md) |
| **Evidence** | Source structure, module manifests, decision records and tests of the CASMIQ repository. Value statements are intentions and have not been measured |
| **Related documents** | [README](README.md) · [02](02-DESIGN-AND-SPECIFICATIONS.md) · [03](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [04](04-PROCESS-AND-DESIGN-FLOWS.md) · [05](05-IMPLEMENTATION-PLAN.md) · [06](06-READINESS-AND-VALIDATION.md) · [07](07-ROADMAP.md) · [Master context](MASTER-CONTEXT.md) |
| **Open questions** | Last section of this document |

## Contents

1. [Product identity](#1-product-identity)
2. [Business problems and opportunities](#2-business-problems-and-opportunities)
3. [Target users and organizations](#3-target-users-and-organizations)
4. [Innovation strategy](#4-innovation-strategy)
5. [Competitive differentiation](#5-competitive-differentiation)
6. [Business and community value](#6-business-and-community-value)
7. [The seven questions applied to the main innovations](#7-the-seven-questions-applied-to-the-main-innovations)
8. [Long-term vision](#8-long-term-vision)
9. [Open questions](#9-open-questions)

## 1. Product identity

### 1.1 Definition

**CASMIQ is a business operations application, starting with real estate, in which every customer inquiry has one accountable owner, every step of the work leaves a governed record, and assistance (rules today, AI by design) acts only through the same permissions and business rules that bind a person.**

**Intelligent business operations, starting with real estate.**

Two statements are both true and must be kept apart:

| | What it is | Status |
|---|---|---|
| **The existing application** | A web application that runs the property sales cycle: capturing inquiries, assigning and handing over responsibility, following up, scheduling property viewings with transport, moving deals through stages, holding properties, processing internal requests and approvals, producing documents, and reporting | A functional prototype and MVP with an extensive automated test suite. It runs in a staging environment with synthetic data. It has no production customers |
| **The broader technology vision** | A business operations platform in which conversational AI ([JANE](#16-the-crishub-technologies-around-casmiq), powered by [MJETHRO-AI](../mjethro-ai/README.md)), configurable workflows ([Workflow Studio](../workflow-studio/README.md)), configurable analytics ([Report Studio](../report-studio/README.md)) and intelligent matching work over one governed record of the business | Partly prototyped, partly planned, partly conceptual. Each element is labelled in this documentation set |

Describing CASMIQ only as "a real estate CRM" is inaccurate in one direction, because much of its substance is general operations: assignment, approvals, requests, documents, rules, reporting and governed access. Describing it as "an AI platform" is inaccurate in the other, because no AI model is connected to a live CASMIQ installation today.

### 1.2 Positioning in one diagram

```mermaid
flowchart TB
    subgraph People["People in a sales organization"]
        A["Agents and team leaders"]
        M["Managers, directors, owners"]
        O["Operations and administration"]
    end
    subgraph CASMIQ["CASMIQ application"]
        direction TB
        RE["Real estate solution<br/>properties, viewings, reservations, transport"]
        BO["Reusable business operations<br/>leads, ownership, tasks, deals, requests, approvals, documents, reporting"]
        PL["Platform services<br/>identity, permissions, audit, modules, events, rules"]
        RE --> BO --> PL
    end
    subgraph Eco["CrisHub technologies, separate initiatives"]
        J["JANE<br/>conversational agent"]
        MJ["MJETHRO-AI<br/>reusable AI engine"]
        WS["Workflow Studio<br/>configurable processes"]
        RS["Report Studio<br/>configurable analytics"]
    end
    People --> CASMIQ
    J -. "interface built, live connection in development" .-> CASMIQ
    MJ -. "powers JANE, integration in development" .-> J
    WS -. "planned" .-> CASMIQ
    RS -. "in-app foundation built, product planned" .-> CASMIQ
```

Solid lines exist in the application. Dotted lines are developing, proposed or planned.

### 1.3 Product philosophy

These principles are visible in the way the application is built. They are listed with the mechanism that makes each one real, so that they can be checked.

| Principle | What it means in practice | Mechanism in the application |
|---|---|---|
| **One accountable owner** | A record is never "everybody's". It is held by one person, or by one pool that people claim from | Single-holder assignment, atomic claims, handover that moves responsibility only on acceptance ([CAS-LEA-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-03)) |
| **Nothing disappears silently** | Late, held, failed and excluded items stay visible with a reason | A lead synchronization ledger, a shared attention model, an exception inbox, held intake instead of dropped intake ([CAS-LEA-05](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-05)) |
| **Facts are derived, not typed** | "Neglected", "overdue" and "first response" are computed from recorded events | One attention model used by lists, dashboards and reports alike ([CAS-LEA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-02)) |
| **People keep consequential decisions** | The system suggests, warns and prepares. People merge customers, transfer owners, approve, reserve and close | No automatic merging, no automatic loss of ownership, no self-approval, rules that cannot message customers or change owners ([CAS-WFL-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-wfl-01)) |
| **The application is complete without AI** | AI is an additional way to reach and understand the work, not a dependency for doing it | AI features are separate modules, off by default. Each screen, rule and report works without them |
| **Assistance has no authority of its own** | An assistant can never see or do more than the person who is using it | Delegated identity bounded by the person's live permissions ([CAS-AIA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-aia-02)) |
| **One model for one agent or a whole company** | A solo agent is simply the smallest organization | One organization model, one team model, one authorization framework. Differences are entitlements and experience, not separate code |
| **General first, industry second** | Industry concepts sit on top of industry-neutral ones | Automated architecture tests reject a dependency from a general module to a real estate module ([document 03](03-ARCHITECTURE-AND-TECHNOLOGY.md#2-system-architecture)) |

### 1.4 Strategic objectives

1. **Make lead responsibility unambiguous.** At any moment, the organization can answer who is responsible for each inquiry, since when, and what happens next.
2. **Run the property sales cycle on one record**, from first inquiry through viewing and hold to a won or lost deal, without re-entering facts in chat groups and spreadsheets.
3. **Give managers evidence rather than assertion**, with figures that open the underlying records.
4. **Keep the operations layer reusable**, so that a second industry needs a new solution layer and not a new product.
5. **Introduce AI inside governance**, by first building the permissions, contracts, catalog and audit that an assistant must obey.
6. **Make configuration a product capability**, so that organizations change pipelines, routing, rules, request types, reports and branding without changing code.

### 1.5 Scope and market

| Dimension | Included | Deliberately outside today |
|---|---|---|
| **Primary market** | Property sales organizations: independent agents, brokerages, sales teams that market developments. The initial focus is the Philippines: peso amounts, Philippine phone formats, Asia/Manila time, "tripping" as the local term for a property viewing | Property listing portals for the public, mortgage origination, property management after sale |
| **Commercial status** | Pre-revenue. Controlled evaluation and pilots are the next step | Published prices, automated billing |
| **Functional scope** | Inquiry capture to closed deal, supporting operations, reporting | Accounting, payroll, commission calculation (a separate optional module is a recorded later decision), financial or legal policy |
| **Secondary markets** | Any sales-led business with inquiries, owners, appointments, deals and approvals | No second-industry solution exists yet. This is a design property and a direction, not a delivered product |

### 1.6 The CrisHub technologies around CASMIQ

| Technology | Role | Belongs to | Relationship to CASMIQ today |
|---|---|---|---|
| **MJETHRO-AI** | The reusable AI engine: language understanding, context, orchestration, tool use. Works behind the scenes | An independent CrisHub product | Not live in CASMIQ. A versioned integration contract exists, and both sides of the connection are in development. Each side has been tested only against a simulation of the other. See [MJETHRO-AI](../mjethro-ai/README.md) |
| **JANE** | The communicating AI agent that people talk to while they work in CASMIQ | The agent experience is CASMIQ-specific. The intelligence is MJETHRO-AI | The interface is built with scripted replies and is off by default. A live connection is in development and has not been run end to end with the engine. JANE's own agent profile is an [unapproved draft](../mjethro-ai/06-READINESS-AND-VALIDATION.md) |
| **Workflow Studio** | Design, execution and monitoring of configurable business processes | An independent CrisHub initiative | Not integrated. CASMIQ has its own built-in rule automation, which is a different and smaller thing |
| **Report Studio** | Configurable reporting, business intelligence and AI-assisted analytics | An independent CrisHub initiative | A first in-app implementation already runs inside CASMIQ. The standalone, reusable product and its AI analytics are planned |
| **Intelligent matching** | Turning a need into query filters, having AI analyze the results, and presenting a qualified recommendation | **Not decided.** This documentation set treats it as a CASMIQ capability built on reusable parts, and records ownership as an [open question](#9-open-questions) | No matching, scoring or recommendation logic exists. The data it would need partly exists |

**Why the names are kept apart.** A user talks to JANE. An engineer integrates MJETHRO-AI. A product owner may later license Workflow Studio or Report Studio to a business that has never heard of CASMIQ. Mixing the names hides which contract, permission boundary and release a statement is about.

### 1.7 What belongs to real estate and what is reusable

| Reusable business operations | Real estate solution |
|---|---|
| Contacts, companies, inquiries, qualification, attention, first response | Property records, types, lot details, availability and price history |
| Assignment pools, claims, handovers, routing, absences | Customer interest in a property |
| Tasks, follow-up, calendar, activities, timeline | Viewings (trippings), attendance and outcomes |
| Deals, configurable stages, forecast | Reservations (holds) with expiry |
| Requests, approvals, documents, templates | Transport and dispatch for viewings |
| Rules, events, webhooks, modules, plugins | Property-specific reports and fields |
| Dashboards, report catalog, in-app Report Studio | Local vocabulary such as "tripping" |

## 2. Business problems and opportunities

Each problem is described as cause, operational consequence, and the response that CASMIQ has built or proposes. The problem statements come from the product's own design work and from ordinary knowledge of how sales teams work. **CrisHub has not yet measured these problems in a pilot**, and this document does not present them as survey results.

### 2.1 Fragmented business systems

- **What happens:** an inquiry arrives in a social media form, is discussed in chat, is listed in a spreadsheet, is scheduled in a personal calendar and is reported in a slide. No system holds the whole story.
- **Consequence:** the state of a customer depends on who is asked. When an agent leaves, the history leaves too.
- **Response:** one contact record with inquiries, activities, tasks, viewings, deals, documents and property interests on a single timeline ([CAS-CNT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-cnt-01)). Status: implemented.

### 2.2 Delayed and unclear lead assignment

- **What happens:** several agents answer the same buyer, or each assumes that another one has. Ownership is agreed verbally.
- **Consequence:** duplicated contact, missed contact, and disputes about who is entitled to a sale.
- **Response:** exactly one holder per lead, pools with atomic first-wins claims, ordered routing rules, and handovers in which the sender stays responsible until the receiver accepts ([CAS-LEA-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-03), [CAS-LEA-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-04)). Status: implemented.

### 2.3 Inconsistent customer follow-up

- **What happens:** follow-up depends on memory. Teams confuse activity (a note, a status change) with contact (a call, a message, a meeting).
- **Consequence:** inquiries go cold, and reports show activity where there was no conversation.
- **Response:** an attention model in which only actual customer contact resets the clock, with reasons and next steps on every list, a first-response measure and optional task escalation ([CAS-LEA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-lea-02), [CAS-ENG-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-eng-02)). Status: implemented. Company-specific cadence and response targets are still open decisions.

### 2.4 Disconnected workflows around the sale

- **What happens:** a viewing needs a property, an agent, a client, a vehicle, a driver and sometimes a permission. Each is arranged in a separate conversation.
- **Consequence:** no-shows, double bookings, unavailable units shown to buyers.
- **Response:** viewings, transport, holds, requests and approvals are linked records with their own states and rules ([CAS-REA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-rea-02), [CAS-REA-03](02-DESIGN-AND-SPECIFICATIONS.md#cas-rea-03), [CAS-REA-04](02-DESIGN-AND-SPECIFICATIONS.md#cas-rea-04), [CAS-REQ-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-req-01)). Status: implemented, with reservations available per installation.

### 2.5 Limited business visibility

- **What happens:** the weekly report is assembled by hand from messages and sheets. Two reports disagree because each author used a different definition.
- **Consequence:** management time goes into reconciliation, and problems are found after they have cost something.
- **Response:** a metric dictionary, one definition per figure, drill-down from a number to its records, and reports that respect what the viewer may see ([CAS-RPT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-rpt-01)). Status: implemented. Several business definitions still run on proposed defaults.

### 2.6 Rigid workflows and rigid reporting

- **What happens:** packaged software fixes its stages, forms and reports, or offers a customization project.
- **Consequence:** teams keep the real process outside the system.
- **Response today:** pipeline stages, picklists, routing, request types, approval steps, automation rules, business rules, dashboards, report definitions and branding are configuration. **Response proposed:** Workflow Studio for processes that branch, wait and run for weeks, and Report Studio as a full analytics product.

### 2.7 Difficulty adapting software to business requirements

- **What happens:** each request becomes a code change, or the product becomes a different copy for every customer.
- **Consequence:** cost, delay, and versions that can no longer be upgraded.
- **Response:** a module system with declared dependencies, plugins with granted capabilities, one code base across customers and configuration kept as data ([CAS-PLT-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-plt-01)). Status: implemented for bundled plugins. Remote plugins are planned.

### 2.8 Lack of integrated intelligence, or intelligence without control

- **What happens:** staff copy customer records into general chat assistants. The assistant has no knowledge of permissions, current state or business rules, and the organization has no record of what was shared.
- **Consequence:** plausible but wrong answers, and uncontrolled disclosure of personal data.
- **Response:** an assistant that lives inside the application, reads only through authorized capabilities, shows records rendered by CASMIQ and not retold by a model, and prepares changes that a person saves ([CAS-AIA-01](02-DESIGN-AND-SPECIFICATIONS.md#cas-aia-01), [CAS-AIA-02](02-DESIGN-AND-SPECIFICATIONS.md#cas-aia-02)). Status: interface is a prototype, live connection is in development.

### 2.9 Opportunity map

```mermaid
flowchart LR
    P1["Unclear responsibility"] --> R1["Single-holder ownership"]
    P2["Inquiries lost between channel and system"] --> R2["Synchronization ledger<br/>held, never dropped"]
    P3["Follow-up by memory"] --> R3["Derived attention model"]
    P4["Reports that disagree"] --> R4["One metric dictionary<br/>with drill-down"]
    P5["Rigid software"] --> R5["Configuration, rules,<br/>modules, plugins"]
    P6["AI without control"] --> R6["Delegated identity and<br/>capability catalog"]
    R1 & R2 & R3 --> V1["Fewer forgotten buyers<br/>(intended, to be measured)"]
    R4 --> V2["Decisions from shared facts<br/>(intended)"]
    R5 & R6 --> V3["Adaptable, governed operations<br/>(intended)"]
```

## 3. Target users and organizations

### 3.1 People

| User | Main responsibility | Where they start | What CASMIQ is built to give them | Capability references |
|---|---|---|---|---|
| **Real estate agent** | Respond, qualify, show, close | My Day | What needs action now, own and team inquiries, one-tap contact, viewings, deals, personal reports | CAS-WSP-01, CAS-LEA-02, CAS-ENG-02, CAS-REA-02 |
| **Independent agent (solo owner)** | Everything | My Day | The same application with team administration out of the way. One organization, one default team, one owner | CAS-ORG-01, CAS-PLT-05 |
| **Team leader** | Balance work across a team | Team view | Workload, neglected leads, first response, coaching evidence. Read access to the units they lead | CAS-WSP-01, CAS-RPT-01 |
| **Sales manager** | Approve, reassign, unblock | Team view | Approvals, reassignment, transfers and results for managed units | CAS-LEA-03, CAS-REQ-01 |
| **Broker or business owner** | Accountability and growth | Management workspace | Organization-wide results, ownership history, audit, reports that open their records | CAS-RPT-01, CAS-PLT-03 |
| **Sales director** | Direction across teams | Management workspace | Organization-wide scope, escalated approvals, forecast | CAS-DEA-02, CAS-RPT-01 |
| **Operations coordinator** | Intake, routing, dispatch, requests | Operations home | Synchronization ledger, routing, imports, transport, request processing | CAS-LEA-04, CAS-LEA-05, CAS-REA-04 |
| **Operations manager** | Control of shared resources and rules | Operations home | Property price and availability, export approval, document templates, publishing of automation rules | CAS-REA-01, CAS-WFL-01, CAS-DOC-01 |
| **Site administrator** | Configuration and access | Settings | Users, roles, modules, integrations, branding. No access to business records through this role | CAS-ACC-01, CAS-PLT-01 |
| **Privacy officer** | Data subject requests | Privacy screens | Export, anonymize and erase with evidence | CAS-PLT-03 |
| **Buyer or property owner** | Not a user of the application | None | Indirect benefit through reliable response. A customer-facing assistant or portal is a possible direction and is not built | See [open questions](#9-open-questions) |

### 3.2 Organizations

| Organization | Shape in CASMIQ | Typical configuration |
|---|---|---|
| Independent professional | One organization, one default team, one person who is owner, administrator and agent | Few modules, direct action policies instead of approvals to oneself |
| Small sales team | One organization, one team, several agents and a leader | A shared pool or simple routing, team visibility of leads |
| Brokerage | One organization, several teams, managers and operations staff | Page-to-team routing, approvals, exports under control, role workspaces |
| Larger sales organization | One organization with a unit hierarchy | Hierarchical data scope, operations workspace, document templates, reporting categories |
| Other sales-led business | The same, without the real estate modules | **Proposed.** The module boundary allows it. No such configuration has been delivered |

## 4. Innovation strategy

This section describes engineering mechanisms, not slogans. "Innovation" here means a mechanism that CrisHub designed and that changes how the product behaves. No claim is made that a mechanism is the first or the only one of its kind.

### 4.1 Responsibility as a data model

Many systems store an "owner" as an editable field. CASMIQ treats responsibility as a sequence of recorded events with rules: a claim that only one person can win, an offer that does not move responsibility until it is accepted, a release that needs an authorized person, a transfer between teams with its own permission, and an absence that proposes a delegate. Every transition is written in the same transaction as its audit entry. The result is a queryable history of accountability rather than a last-known value. **Status: implemented.**

### 4.2 A ledger between the channel and the CRM

External lead channels deliver at least once, late, twice, or not at all. The Meta Lead Ads integration records each incoming item in a ledger with an explicit state: queued, held, imported, duplicate, excluded, erased or discarded. A periodic reconciliation compares the provider with the ledger. A paused form or a suspended workspace holds items and never deletes them. **Status: implemented and tested against a simulated provider. A live provider run has not been recorded.**

### 4.3 One derived attention model

Lists, My Day, dashboards, team views and reports all ask the same component whether a lead needs attention and why. It returns a level and one or more reasons, computed from facts at the moment of reading. Because the answer is never stored, it cannot become stale, and because there is one implementation, two screens cannot disagree. **Status: implemented.**

### 4.4 Configuration-driven operations with boundaries

Automation rules, business rules, request types, routing rules, pipeline stages, report definitions, dashboards and module settings are data with versions. Rules may only use an allow-list of actions, run at most once per event, cannot trigger chains, and are bounded by the author's own capabilities. Publishing needs a second person where the policy requires it. This gives adaptability without handing out the ability to damage the business. **Status: implemented for the listed subjects. A visual process designer is planned.**

### 4.5 AI inside the application's own governance

The CASMIQ approach to AI rests on four mechanisms:

1. **A capability catalog.** A machine-readable list of what the application can do, with inputs, permissions, a risk class and the API operation. An assistant is offered capabilities, not database access. **Status: implemented as a contract.**
2. **Delegated identity.** An assistant runs with a short-lived grant created from the person's own session, limited to a read list, cut down again by the person's live permissions on every call, and revocable. **Status: in development on an unmerged candidate line.**
3. **Reference, not retelling.** The assistant's reply names a presentation, for example "the new leads list". CASMIQ fetches and renders the records itself. A model therefore cannot alter a phone number, price or name in a record card. **Status: prototype.**
4. **Proposal, not action.** A change is returned as a proposal that opens CASMIQ's own form with values filled in. The person checks and saves it under the normal rules. **Status: prototype for tasks.**

### 4.6 Generative analytics on top of authoritative figures

The proposed direction separates three things that are often mixed: the **calculation** (performed by CASMIQ, defined once, authorized per viewer), the **composition** of a report (a declarative definition that a person or an assistant can write) and the **interpretation** (narrative that an AI may draft, labelled as such and tied to the figures). The first two exist in the in-app Report Studio. The third is planned. See [document 03, section 8](03-ARCHITECTURE-AND-TECHNOLOGY.md#8-reporting-and-analytics-architecture).

### 4.7 Intelligent matching: filter, analyze, recommend

The owner's direction (December 25, 2026) describes matching as three steps:

1. **Create the query filters.** The need, for example budget, area, type, size and timing, becomes data filters. They retrieve the right records and give the AI a proper instruction.
2. **Analyze the results with AI.** The AI studies the records that the query returned, not the whole database and not its own general knowledge.
3. **Recommend.** The AI acts as a qualified recommender and gives a formatted, presentable result.

This set proposes safeguards around those steps: a person confirms the filters, availability and permissions are decided by the query and never by the AI, every reason refers to a value in a record, and the agent's feedback is kept to measure quality. **Status: conceptual.** Nothing in CASMIQ analyzes or recommends properties today.

### 4.8 One organization model for every size of customer

A solo agent, a small team and a multi-team company use the same entities, permission checks and migrations. Plan limits are entitlements enforced on the server. This avoids a separate "personal edition" and lets a customer grow without migrating data. **Status: implemented. Commercial plans are not defined.**

### 4.9 Cross-product composition

```mermaid
flowchart LR
    U["Person"] --> J["JANE<br/>conversation"]
    J --> E["MJETHRO-AI<br/>understanding and planning"]
    E --> C["CASMIQ capability catalog<br/>authorized operations"]
    C --> D["CASMIQ domain services<br/>rules, records, audit"]
    D --> R["Report Studio<br/>authoritative figures, composed reports"]
    D --> W["Workflow Studio<br/>long-running processes"]
    W --> C
    R --> J
```

This is the **target** composition. Today the path from a person to the domain services exists directly through the application, the conversation path exists as a prototype, and the Workflow Studio path does not exist.

## 5. Competitive differentiation

**Method and limits.** The table compares *categories* of product by their usual design centre. It is reasoning from general market knowledge, not a feature benchmark, and it makes no claim about any named product. Individual products in each category differ, and many combine several categories. A dated, evidence-based comparison with named products is a recommended next step.

| Category | Usual design centre | What it typically does well | What CASMIQ emphasizes instead | Where the category is ahead of CASMIQ today |
|---|---|---|---|---|
| **Traditional CRM** | A flexible database of accounts, contacts and opportunities | Breadth, ecosystem, maturity | Responsibility transitions, held intake and viewing operations as built-in rules, not custom objects | Marketplace, email marketing, telephony, mature mobile apps, proven scale |
| **Real estate management application** | Listings, units, leases, contracts | Property depth, portals, accounting | The sales team's follow-up and accountability, with a reusable operations core below the property layer | Listing syndication, unit inventory at scale, post-sale management |
| **Standalone conversational AI** | An assistant that answers from supplied text | Language ability, general knowledge | An assistant bounded by the person's permissions, with records rendered by the application and changes saved by the person | General capability. CASMIQ's assistant is not yet live |
| **Workflow automation platform** | Connecting many applications by triggers and actions | Connectors, visual design | Rules that understand ownership, permissions and approval inside the domain | Visual designer, branching, long-running processes, hundreds of connectors |
| **Business intelligence platform** | Modelling and visualizing data from many sources | Query depth, visualization | Figures that obey record-level permissions and open the live record they count | Cross-source modelling, scheduled delivery, advanced visualization |
| **Conventional business software** | A fixed process for a defined job | Predictability | Modules, plugins, configuration and versioned rules | Track record, support organization, certifications |

**The defensible summary** is about combination and discipline: CASMIQ puts accountable ownership, domain operations, governed configuration and permission-bound assistance into one application with one record. Whether that combination produces better outcomes for customers is a hypothesis to be tested in pilots.

## 6. Business and community value

### 6.1 Intended value and how it could be measured

No pilot has been run, so **every item below is intended value**. The third column makes each one testable. Baselines and targets belong in the pilot plan, see [document 06](06-READINESS-AND-VALIDATION.md#7-success-metrics).

| Beneficiary | Intended value | Possible measure |
|---|---|---|
| Buyer | A timely reply from one responsible person | First response time, share of inquiries with recorded contact |
| Agent | Fewer lost inquiries, less administration, credit for work done | Neglected leads per agent, time spent on reporting |
| Manager | Problems visible while they can still be fixed | Age of unassigned leads, overdue handovers |
| Business owner | Continuity when people leave, evidence for decisions | Inquiries with complete history, time to produce a monthly report |
| Operations staff | Coordinated viewings and transport | No-show rate, viewings rescheduled because of a resource conflict |
| Small business | Access to disciplined processes without a customization project | Time from sign-up to first captured lead |

### 6.2 Community and economic value

- **Digital skills and employment:** the product is developed in and for a market where many property professionals work independently with chat and spreadsheets. Affordable structure may help them compete. This is a goal, not a measured effect.
- **Responsible use of data:** consent records, retention classes, privacy requests and audit are product functions, so good practice does not depend on a separate project.
- **Responsible AI:** simulated replies are labelled, AI is off until enabled, and a person confirms changes.
- **Reuse:** technologies developed for CASMIQ are intended to serve other products, which spreads the cost of building them well.

## 7. The seven questions applied to the main innovations

The documentation set answers seven questions about the product. The same questions are applied here to each main innovation, with links to the details.

### 7.1 Lead management

| Question | Answer |
|---|---|
| Purpose and vision | Every inquiry has one accountable owner and a visible next step |
| Design and specifications | [CAS-LEA-01 to CAS-LEA-06](02-DESIGN-AND-SPECIFICATIONS.md#33-lead-management) |
| Architecture and technology | Assignment as an industry-neutral module, transactional events, provider ledger: [document 03, section 2](03-ARCHITECTURE-AND-TECHNOLOGY.md#2-system-architecture) |
| Process and flows | [Document 04, sections 2, 3 and 10](04-PROCESS-AND-DESIGN-FLOWS.md#2-customer-lifecycle) |
| Implementation plan | Merge of the self-service line, live provider verification: [WP-01, WP-02, WP-04](05-IMPLEMENTATION-PLAN.md#3-work-packages) |
| Readiness and validation | Implemented, automated tests. Live provider evidence is missing: [document 06](06-READINESS-AND-VALIDATION.md#3-capability-readiness-matrix) |
| Roadmap | Follow-up cadence and response target decisions, additional channels: [document 07](07-ROADMAP.md) |

### 7.2 JANE integration

| Question | Answer |
|---|---|
| Purpose and vision | Reach any authorized part of the application by conversation, without giving the assistant authority of its own |
| Audience (decided December 25, 2026) | JANE is the agent for people who work in the sales CRM. It is not customer-facing |
| Guiding principle | What matters most is that an agent has the skills appropriate for the user it serves. A customer-facing assistant would likely use different skills. Whether it would be JANE or a new agent is not decided |
| Design and specifications | [CAS-AIA-01, CAS-AIA-02, CAS-AIA-04](02-DESIGN-AND-SPECIFICATIONS.md#39-ai-assistance) |
| Architecture and technology | Interface, broker, delegated identity, capability catalog: [document 03, section 6](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-ai-architecture) |
| Process and flows | [Document 04, section 6](04-PROCESS-AND-DESIGN-FLOWS.md#6-ai-interaction-flows) |
| Implementation plan | [WP-07 and WP-08](05-IMPLEMENTATION-PLAN.md#3-work-packages) |
| Readiness and validation | Prototype interface, connection in development, no AI model connected |
| Roadmap | Read-only pilot with synthetic data, then confirmed changes, then wider capabilities |

### 7.3 Workflow automation

| Question | Answer |
|---|---|
| Purpose and vision | Organizations shape their own processes without code and without losing control |
| Design and specifications | [CAS-WFL-01 and CAS-WFL-02](02-DESIGN-AND-SPECIFICATIONS.md#37-workflow-and-automation) |
| Architecture and technology | Event outbox, rule runner, allow-listed actions, proposed process engine contract: [document 03, section 7](03-ARCHITECTURE-AND-TECHNOLOGY.md#7-workflow-architecture) |
| Process and flows | [Document 04, section 7](04-PROCESS-AND-DESIGN-FLOWS.md#7-workflow-execution-flows) |
| Implementation plan | [WP-09](05-IMPLEMENTATION-PLAN.md#3-work-packages) |
| Readiness and validation | Built-in rules implemented. Workflow Studio is a separate platform in development preview, and its connection to CASMIQ is planned |
| Roadmap | Integration contract, pilot process, then designer |

### 7.4 Generative analytics

| Question | Answer |
|---|---|
| Purpose and vision | Ask a business question, receive a report whose figures are authoritative and whose interpretation is labelled |
| Design and specifications | [CAS-RPT-01 to CAS-RPT-04](02-DESIGN-AND-SPECIFICATIONS.md#38-reporting-and-analytics) |
| Architecture and technology | Dataset registry, declarative definitions, per-viewer authorization: [document 03, section 8](03-ARCHITECTURE-AND-TECHNOLOGY.md#8-reporting-and-analytics-architecture) |
| Process and flows | [Document 04, section 8](04-PROCESS-AND-DESIGN-FLOWS.md#8-reporting-and-analytics-flows) |
| Implementation plan | [WP-10](05-IMPLEMENTATION-PLAN.md#3-work-packages) |
| Readiness and validation | In-app report designer implemented. AI composition and interpretation are planned |
| Roadmap | Extraction as a reusable product after a second consumer exists |

### 7.5 Intelligent matching

| Question | Answer |
|---|---|
| Purpose and vision | Help an agent find suitable properties for a customer, and suitable customers for a property, through query filters, AI analysis and a presentable recommendation ([section 4.7](#47-intelligent-matching-filter-analyze-recommend)) |
| Design and specifications | [CAS-MAT-01 and CAS-MAT-02](02-DESIGN-AND-SPECIFICATIONS.md#310-intelligent-matching) |
| Architecture and technology | [Document 03, section 6.5](03-ARCHITECTURE-AND-TECHNOLOGY.md#65-matching-architecture-proposed) |
| Process and flows | [Document 04, section 9](04-PROCESS-AND-DESIGN-FLOWS.md#9-intelligent-matching-flows) |
| Implementation plan | [WP-11](05-IMPLEMENTATION-PLAN.md#3-work-packages) |
| Readiness and validation | Conceptual. Interests and qualification facts exist, structured requirements and attribute search do not |
| Roadmap | Structured requirements and query filters, then AI analysis and recommendation measured against a simple rule-based baseline |

## 8. Long-term vision

The intended evolution is from a **specialized application** to a **technology with several expressions**. Each step depends on evidence from the one before it.

```mermaid
flowchart TB
    S1["1. Working application<br/>property sales operations"] --> S2["2. Proven in pilots<br/>measured outcomes"]
    S2 --> S3["3. Conversational operations<br/>JANE with authorized capabilities"]
    S3 --> S4["4. Configurable processes and analytics<br/>Workflow Studio, Report Studio"]
    S4 --> S5["5. Second industry solution<br/>on the same operations core"]
    S5 --> S6["6. Reusable platform components<br/>offered independently"]
```

| Step | What must be true first |
|---|---|
| 1 to 2 | One release line, verified hosting, recovery drill, live provider evidence, completed legal and privacy review |
| 2 to 3 | A permission model proven in daily use, an approved position on personal data and AI providers |
| 3 to 4 | Stable contracts and process requirements from more than one customer |
| 4 to 5 | A real second customer in another industry. The team's own decision is to avoid abstractions before a second consumer exists |
| 5 to 6 | Independent versioning, documentation, support and commercial terms for each component |

The vision is direction, not commitment. The [roadmap](07-ROADMAP.md) classifies every item.

## 9. Open questions

| # | Question | Why it matters |
|---|---|---|
| Q1 | If a customer-facing assistant is built, is it JANE with different skills or a new agent? JANE's present audience is [decided](#72-jane-integration): people who work in the sales CRM | Different identity, privacy and safety designs |
| Q2 | Who owns intelligent matching: CASMIQ, MJETHRO-AI or a separate technology? How it works is [described](#47-intelligent-matching-filter-analyze-recommend); the owning product is not decided | Decides contracts, licensing and data flow |
| Q3 | What are the plans, prices and trial terms? | Required before commercial launch. No price is implied anywhere in this set |
| Q4 | Which second industry would be the first test of reuse? | Turns a design property into evidence |
| Q5 | Which outcomes will the first pilots measure, and from which baseline? | Turns intended value into demonstrated value |

---

[CASMIQ documentation index](README.md) · Next: [Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md)
