# 03. CASMIQ: Architecture and technology

**Intelligent business operations, starting with real estate.**

| | |
|---|---|
| **Product** | CASMIQ |
| **Category** | Business operations application, real estate first |
| **Document version** | 1.2 (Workflow Studio's own status corrected to development preview; 1.1 recorded the owner decisions of December 25, 2026) |
| **Revision date** | December 29, 2026 |
| **Documentation status** | First complete edition, for review by the product owner |
| **Implementation status** | The application architecture is as-built. AI connection in development. Workflow, analytics product and matching are proposed |
| **Source revision** | Main `57b1a82`, self-service line `e2a2491`, candidate line `742c2df` ([explanation](README.md#source-revisions)). Workflow Studio status: platform main `0ad0f49`, see its [readiness record](../workflow-studio/06-READINESS-AND-VALIDATION.md) |
| **Evidence** | Source structure, architecture tests, contracts and accepted architecture decisions |
| **Related documents** | [README](README.md) · [01](01-PURPOSE-AND-VISION.md) · [02](02-DESIGN-AND-SPECIFICATIONS.md) · [04](04-PROCESS-AND-DESIGN-FLOWS.md) · [05](05-IMPLEMENTATION-PLAN.md) · [06](06-READINESS-AND-VALIDATION.md) · [07](07-ROADMAP.md) · [Master context](MASTER-CONTEXT.md) |
| **Open questions** | Last section of this document |

## Contents

1. [Executive architecture](#1-executive-architecture)
2. [System architecture](#2-system-architecture)
3. [Technology stack](#3-technology-stack)
4. [Data architecture](#4-data-architecture)
5. [Extensibility and platform architecture](#5-extensibility-and-platform-architecture)
6. [AI architecture](#6-ai-architecture)
7. [Workflow architecture](#7-workflow-architecture)
8. [Reporting and analytics architecture](#8-reporting-and-analytics-architecture)
9. [Integration architecture](#9-integration-architecture)
10. [Security, reliability and scalability](#10-security-reliability-and-scalability)
11. [Architecture decisions](#11-architecture-decisions)
12. [Known architectural gaps](#12-known-architectural-gaps)
13. [Open questions](#13-open-questions)

This document describes the logical architecture for a public audience. It leaves out host details, configuration names, internal addresses and exact schema definitions on purpose.

## 1. Executive architecture

CASMIQ is a **modular monolith**: one deployable application whose parts are separated by enforced boundaries. A browser application talks to a versioned API. Business rules live in domain services. Every change is written together with its audit entry and its event. Each customer company has its own installation and database.

```mermaid
flowchart TB
    U["People<br/>browser and phone"] --> FE["Web application<br/>React, TypeScript, CrisGen UI"]
    FE --> API["Versioned HTTP API<br/>authentication, organization context, authorization"]
    X["Lead channels and<br/>other systems"] --> IN["Signed intake"]
    IN --> DOM
    API --> DOM["Domain modules<br/>platform, business, real estate"]
    DOM --> DB[("Installation database")]
    DOM --> OB["Event outbox"]
    OB --> BG["Background processing<br/>rules, notices, deliveries, reconciliation"]
    BG --> DOM
    BG --> OUT["Outgoing integrations"]
    subgraph Proposed["Developing or planned"]
        J["JANE broker<br/>and MJETHRO-AI"]
        W["Workflow Studio"]
        R["Report Studio product"]
    end
    J -.-> API
    W -.-> API
    R -.-> API
```

| Element | State |
|---|---|
| Web application, API, domain modules, outbox, background processing, signed intake | **Existing** |
| Provider integrations | **Existing**, tested with simulated providers |
| JANE broker with delegated identity | **In development**, unmerged |
| MJETHRO-AI connection | **In development** on both sides, contract version 1 written, each side tested only against a simulation of the other |
| Workflow Studio connection | **Planned**. Workflow Studio itself is a separate platform in development preview |
| Report Studio as a separate product | **Planned** |

### 1.1 Architecture in five sentences

1. The server is the authority. The interface presents and never decides.
2. General business operations do not know that real estate exists.
3. A side effect starts only after the business fact is safely stored.
4. A caller of any kind (a person, a token, a rule or an assistant) passes through the same rules.
5. Complexity such as separate services is added when a real need exists, not in advance.

## 2. System architecture

### 2.1 Layers and dependency direction

```mermaid
flowchart TB
    PG["Plugins<br/>Reports Assistant (bundled)"] --> PC["Plugin contracts"]
    RE["Real estate solution<br/>properties, viewings, reservations, transport"] --> BM["Business modules<br/>contacts, leads, assignments, tasks, pipelines,<br/>requests, documents, automation, reporting ..."]
    IN["Integrations<br/>Meta, messaging, web forms, connector, webhooks, storage, calendar"] --> BM
    BM --> PF["Platform<br/>identity, organization, authorization, audit,<br/>configuration, modules, events, rules, search, privacy"]
    RE --> PF
    IN --> PF
    PC --> PF
```

Arrows mean "may depend on". The opposite direction is forbidden and tested. Consequences that can be checked in the code:

- a platform service cannot import a business module;
- a business module cannot import the real estate solution, and general tables have no property columns;
- a module declares what it requires, and an undeclared use fails a test;
- the bundled plugin uses published contracts only.

The main source line contains **57 application modules** and one bundled plugin.

| Layer | Modules (summary) |
|---|---|
| **Platform** | Identity, organization, authorization, audit, configuration, module registry, API conventions, events, inbox of external events, plans, subscriptions, business rules, search, plugins, setup, operations, API tokens |
| **Business** | Contacts, companies, leads, assignments, routing, activities, tasks, follow-up, cadences, notifications, calendar, pipelines, forecast, campaigns, approvals, requests, documents, imports, exports, automation, reporting, dashboards, saved views, operations reports, Report Studio, relationship summaries |
| **Integrations** | Meta connection, Meta lead intake, Messenger, WhatsApp, web forms, inbound connector, outgoing webhooks, document storage, calendar copy |
| **Real estate** | Properties, viewings, reservations, transport, demonstration data |

### 2.2 Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant E as API edge
    participant A as Authorization
    participant S as Domain service
    participant D as Database
    participant O as After commit
    B->>E: Request with session
    E->>E: Limit rate, identify person, resolve organization
    E->>E: Check second factor, subscription state, workspace, module
    E->>E: Validate input
    E->>A: May this person do this to this record?
    A-->>E: Yes, within this scope
    E->>S: Command or query
    S->>D: Begin transaction, check version and rules
    S->>D: Write change, audit entry, event
    S->>D: Commit
    S-->>E: Result
    E-->>B: Resource or structured error
    D-->>O: Event available
    O->>O: Rules, notices, webhooks, calendar copy
```

Points of design:

- **Fail closed.** Without an organization context there is no query result.
- **Optimistic concurrency.** A client sends the version it read. A different version answers with a conflict and changes nothing.
- **Idempotency by meaning.** External references, unique guards and operation keys prevent duplicates. Some manual create operations do not have a key yet, see [section 12](#12-known-architectural-gaps).
- **No outside call in a page load.** A slow provider cannot slow a screen, because providers are called in background work or by an explicit button.

### 2.3 Service boundaries

There are no separate services today. The boundaries are inside the process: each module owns its tables, offers services and contracts, and publishes events. An accepted decision allows components in other languages (for example an AI runtime) when a workload justifies them, but only behind versioned contracts. MJETHRO-AI would be the first.

### 2.4 Event flow

```mermaid
flowchart LR
    T["Business transaction"] --> E["Event stored<br/>with the change"]
    E --> P["Publisher after commit"]
    P --> N["Notifications"]
    P --> A["Automation rules"]
    P --> H["Outgoing webhooks"]
    P --> G["Plugins"]
    P --> C["Calendar copy"]
    H -->|fails| RT["Retry with backoff"]
    RT -->|limit reached| X["Parked for review"]
```

Events are versioned and described by schemas. They carry identifiers and the facts needed by a consumer, and avoid personal data where an identifier is enough. Consumers must accept repeated delivery.

### 2.5 Background processing

A scheduler starts short jobs: event publishing, rules, reminders, hold expiry, provider reconciliation, retention and health checks. Work queues are stored in the database, which keeps the first installations simple because no message broker is needed. Jobs record heartbeats, so a scheduler that stops is visible. A broker or permanent workers can be added later without changing module code.

## 3. Technology stack

### 3.1 Existing stack

| Area | Technology | Reason for the choice | Built by |
|---|---|---|---|
| Server language and framework | PHP 8.2 or later, Laravel 12 | Fast delivery of a data-centred application, mature validation, authorization, migrations and queues, inexpensive hosting for a single-customer installation | Third party |
| Browser application | TypeScript 5.7, React 18.3, React Router 7, Vite 5 | Typed contracts, component reuse, fast builds | Third party |
| Component library | **CrisGen UI** | Consistent, accessible components under CrisHub's control | **CrisHub** |
| Charts | Own chart components | Small size, table alternative and text description for every chart | **CrisHub** |
| Database | MariaDB 11.8 in the staging environment, MySQL 8.4 as the reference engine in tests | Widely available, sufficient transactional features | Third party |
| Portability checks | PostgreSQL 17, SQLite | Keeps a later move possible. Not a support promise | Third party |
| Authentication | Laravel Sanctum sessions, time-based second factor | Server-side sessions for browsers, no token in browser storage | Third party with CrisHub policies |
| Documents | PHPWord | Word templates that customers can edit | Third party |
| Contracts | OpenAPI, JSON Schema, standard problem documents | Independent verification of client and server | Open standards |
| Tests | PHPUnit 11, Vitest 2, Testing Library, Playwright | Unit, integration, component and browser levels | Third party |
| Domain platform, modules, rules engine, in-app Report Studio, plugin host, capability catalog, assistant contract | CASMIQ | The subject of this documentation | **CrisHub** |

The browser application has only three run-time dependencies beyond CrisHub code. This reduces exposure to supply-chain problems and keeps the first load small.

### 3.2 External services

| Service | Use | State |
|---|---|---|
| Meta Graph API | Lead forms, Messenger, WhatsApp | Adapter built and tested with a simulated provider |
| Google Calendar | One-way copy of viewings | Test mode |
| Object and file storage providers | Optional document source | Adapter built, verification with real accounts outstanding |
| Email delivery | Invitations, recovery, notices | Configured per installation |
| AI provider | None in normal operation | An optional external provider exists only in the summary pilot for demonstration organizations |

### 3.3 Technologies considered

| Alternative | Why it was not chosen now | When to reconsider |
|---|---|---|
| Microservices | Distributed transactions and operations effort without a matching need | A component with a different load, language or release cycle |
| One shared database for all customers | A mistake would affect several customers. Harder individual restore | Many small customers for whom one installation each is not economical |
| Low-code platform as the base | Limited control of ownership, audit and assistant boundaries | Not planned |
| Server-rendered pages only | The interaction density of boards, calendars and the report designer | Not planned |
| Message broker | Another service to run | Sustained event volume above what the database queue handles |

## 4. Data architecture

### 4.1 Conceptual model

The diagram shows business concepts. It is not the physical schema.

```mermaid
erDiagram
    ORGANIZATION ||--o{ UNIT : "is structured in"
    ORGANIZATION ||--o{ MEMBER : "employs"
    UNIT ||--o{ MEMBER : "groups"
    MEMBER ||--o{ ROLE_ASSIGNMENT : "holds"
    CONTACT ||--o{ LEAD : "makes"
    COMPANY |o--o{ CONTACT : "has"
    LEAD ||--|| ASSIGNMENT : "is held through"
    DEAL ||--|| ASSIGNMENT : "is held through"
    ASSIGNMENT ||--o{ HANDOVER : "moves by"
    CONTACT ||--o{ DEAL : "is party to"
    LEAD |o--o| DEAL : "may become"
    LEAD ||--o{ ACTIVITY : "is worked by"
    LEAD ||--o{ TASK : "needs"
    DEAL ||--o{ STAGE_CHANGE : "passes"
    DEAL ||--o{ DOCUMENT : "produces"
    REQUEST ||--o{ DECISION : "is decided by"
```

```mermaid
erDiagram
    CONTACT ||--o{ PROPERTY_INTEREST : "states"
    PROPERTY ||--o{ PROPERTY_INTEREST : "attracts"
    PROPERTY ||--o{ PRICE_CHANGE : "has"
    PROPERTY ||--o{ VIEWING : "is shown in"
    CONTACT ||--o{ VIEWING : "attends"
    VIEWING ||--o{ TRANSPORT_REQUEST : "needs"
    PROPERTY ||--o{ RESERVATION : "is held by"
    DEAL |o--o{ RESERVATION : "supports"
    RESERVATION ||--o| APPROVAL : "is decided by"
```

Relationships that are easy to misread:

- An assignment points to any assignable record. It is one mechanism and not one per record type.
- At most one reservation of a property is open at a time.
- A lead may be linked to an existing deal instead of creating one.

### 4.2 Data ownership

| Data | Owner | How others use it |
|---|---|---|
| Contact identity | Contacts | Service, contract, event |
| Responsibility | Assignments | Service. Nobody else writes it |
| Lead state | Leads | Service, event |
| Property and availability | Properties | Service. Holds are read as a derived state |
| Decisions | Approvals and requests | Contract with a callback to the subject |
| Metric definitions | Reporting | Dataset registry |
| Conversations and AI traces | The assistant runtime (proposed) | CASMIQ keeps references, permissions and its own audit |

### 4.3 Data classification

| Class | Examples | Handling |
|---|---|---|
| Personal | Name, phone, email, message text | Scope checks, export and erasure, left out of logs, no transfer to an external AI provider before approval |
| Business confidential | Prices, pipeline, performance | Scope checks, controlled export |
| Secret | Credentials, keys, second-factor seeds | Encrypted or stored as a hash, never returned |
| Operational | Health, job state | Administrators |
| Public | Marketing text | Public site only |

### 4.4 Data lifecycle

Creation with source, validation and normalization, use within scope, correction with version, history and audit, retention by class, anonymization or erasure on request, backup and restore. Retention periods must be chosen by each organization and are off until then.

## 5. Extensibility and platform architecture

### 5.1 Four levels of adaptation

```mermaid
flowchart LR
    L1["1. Configure<br/>stages, lists, branding, routing"] --> L2["2. Compose<br/>rules, request types, reports, templates"]
    L2 --> L3["3. Extend<br/>modules and bundled plugins"]
    L3 --> L4["4. Integrate<br/>API, events, webhooks, runtimes"]
```

| Level | Who | Control |
|---|---|---|
| Configure | Administrator | Validation, version history |
| Compose | Business owner of the process | Allow-lists, review, publication |
| Extend | Developer | Manifest, contracts, architecture tests, granted capabilities |
| Integrate | Developer of another system | Authentication, scopes, signatures, contract versions |

### 5.2 Modules

A module is described by a manifest with its identity, version, dependencies, permissions, routes, settings and sensitive capabilities. Three gates decide whether it is active: the installation allows it, the organization has switched it on, and its dependencies are active. Switching a module off hides and refuses its functions and **keeps its data**.

### 5.3 Plugins

A plugin declares the capabilities that it needs, for example "read lead statistics". An administrator grants them at installation. The plugin reaches CASMIQ only through a gateway that checks the grants. Its state can be installed but disabled, enabled, failed or uninstalled. Today plugins are part of the release. Plugins hosted elsewhere are planned and need a separate security design.

### 5.4 Reuse in other industries

| Needed for a new industry | Provided today | Work required |
|---|---|---|
| Inquiries, ownership, follow-up, deals, requests, documents, reports | Yes, neutral modules | Vocabulary, templates |
| The industry's central object (for example a vehicle, a policy, a course) | Pattern: the property module | A new solution module |
| Scheduling around that object | Pattern: viewings | Adaptation or generalization after the second case |
| Industry reports | Dataset registry | New datasets and templates |
| Proof | None | A real customer case |

## 6. AI architecture

> **Status:** interface prototype on the main line, live connection with MJETHRO-AI in development and not run end to end. The engine's internal design is documented in the MJETHRO-AI set ([architecture and integration](../mjethro-ai/03-ARCHITECTURE-AND-TECHNOLOGY.md#4-integration-architecture), [readiness](../mjethro-ai/06-READINESS-AND-VALIDATION.md)) and is not repeated here.

### 6.1 Division of responsibility

| Concern | CASMIQ | MJETHRO-AI |
|---|---|---|
| Who the person is and what they may do | **Decides**, on every call | Uses the answer |
| Business records, rules, valid transitions, metric values | **Owns** | Reads what it is allowed to read |
| Which operations exist and how risky they are | **Publishes** a capability catalog | Keeps a registry of those it has integrated and verified |
| Understanding language, planning, choosing tools | Not its task | **Owns** |
| Model provider, cost control, conversation state | Shows limits and use | **Owns** |
| Rendering records | **Owns** | Names a presentation |
| Changing records | **Owns**, after a person's confirmation | Proposes |
| Working without the other | **Yes, completely** | For other applications |

### 6.2 Components

```mermaid
flowchart LR
    subgraph Browser
        P["Person"] --> JI["JANE interface<br/>panel, workspace, full page"]
        JI --> PR["Presentation registry<br/>checks name, parameters, permission"]
        PR --> CC["CASMIQ components"]
    end
    subgraph CASMIQ["CASMIQ server"]
        BR["Assistant broker<br/>(in development)"]
        DG["Delegated grant<br/>(in development)"]
        API["Normal API and<br/>authorization"]
        CAT["Capability catalog"]
        AU["Audit"]
    end
    subgraph Runtime["Assistant runtime"]
        OR["MJETHRO-AI<br/>understanding, tools, limits"]
        MO["Model provider"]
    end
    JI --> BR
    BR --> DG
    BR -- "signed turn" --> OR
    OR --> MO
    OR -- "signed read with grant" --> API
    CAT -. "integrated and verified subset" .-> OR
    DG --> API
    API --> AU
    BR --> AU
    CC --> API
```

The browser never talks to the runtime. The runtime has no account, no database access and no permission of its own in CASMIQ.

### 6.3 Delegated identity

```mermaid
flowchart LR
    S["Person's session"] --> G["Grant<br/>one person, one session,<br/>one question, short life"]
    G --> I{"Effective right"}
    L["Fixed read list"] --> I
    V["Person's current permissions<br/>and record scope"] --> I
    I --> R["Allowed read"]
```

- The grant is opaque. It contains no claims, and CASMIQ stores only a hash.
- Requests in both directions are signed, bound to their content and valid for a short time.
- It ends with the question, sign-out, disconnection, a change of password or access, or when the assistant is switched off.
- Certain permissions are never delegable, whatever the person holds.
- The audit names the person and the assistant acting for them, without storing the content.

### 6.4 Reply contract

A reply contains text, references to presentations and proposals. It cannot contain HTML, scripts or addresses. This design limits what a manipulated or mistaken model can do: the worst reply is a wrong sentence or an unhelpful page, not a changed record or a disclosed one. Text from records is untrusted input for the model, because a customer's message may contain instructions.

### 6.5 Matching architecture (proposed)

```mermaid
flowchart TB
    RQ["Customer's need"] --> QF["Step 1: Query filters<br/>confirmed by a person"]
    QF --> DQ["Authorized data query<br/>availability, budget ceiling, type, area"]
    INV["Property attributes"] --> DQ
    QF --> IN["Instruction for the AI"]
    DQ --> AN["Step 2: AI analyzes<br/>the returned records"]
    IN --> AN
    AN --> CK["Reasons checked<br/>against the records"]
    CK --> RC["Step 3: formatted recommendation<br/>reasons, mismatches, unknown values"]
    RC --> AG["Agent decides"]
    AG --> FB["Feedback and outcome"]
    FB --> EV["Evaluation against<br/>a rule-based baseline"]
```

The three steps are the owner's direction. The confirmation, the check and the evaluation are proposed safeguards. The filters have two uses: they select the data and they shape the instruction, so the AI works on a small, relevant and authorized set of records.

Eligibility, availability and permissions must be calculated by CASMIQ in the query, because CASMIQ holds the records. Language understanding and analysis need an AI model, which MJETHRO-AI could supply. Which product owns the matching function as a whole is [open](#13-open-questions).

### 6.6 AI risk controls

| Risk | Control | State |
|---|---|---|
| Disclosure beyond rights | Live permission check per read, scope in the query | In development |
| Instructions hidden in record text | Data and instructions separated, no write right, fixed read list | Contract rule, needs adversarial evaluation |
| Invented figures or records | CASMIQ renders records and figures | Prototype |
| Unwanted change | Proposal and human submission | Prototype |
| Personal data to a provider | Synthetic data only until privacy controls are approved | Policy |
| Uncontrolled cost | Reservation and limits in the runtime, shown in CASMIQ | In development |
| Overtrust | Labels, links to records, no "done" before a save | Prototype |

## 7. Workflow architecture

### 7.1 What exists: built-in rules and governed requests

```mermaid
flowchart LR
    EV["Stored event"] --> M{"Published rule<br/>matches?"}
    M -- no --> SK["Recorded as skipped"]
    M -- yes --> GU{"Guards<br/>once per event, no chain,<br/>limits, owner still has access"}
    GU -- stop --> SK
    GU -- pass --> AC["Allow-listed action"]
    AC --> SV["Domain service"]
    SV --> RH["Run history"]
```

| Property | Built-in automation | Requests and approvals |
|---|---|---|
| State | None between events | A stored state machine |
| Human step | No | Yes, one to five in sequence |
| Branching | Conditions select whether to act | Return, reject, approve |
| Time | Follows events | Escalation |
| Definition | Versioned rule | Versioned request type |

Rules have three origins: supplied with the system, supplied by a feature as a package, and created by users within limits.

### 7.2 What does not exist

A visual process designer, branching and parallel paths, waiting for an outside answer, compensation, process variables and process-level monitoring. This gap is what Workflow Studio is meant to fill. It should not be closed by adding these properties one at a time to the rule runner.

### 7.3 Proposed integration

```mermaid
flowchart LR
    subgraph CASMIQ
        EO["Event outbox"]
        CMD["Capability API"]
        HT["Tasks and requests"]
    end
    subgraph WS["Workflow Studio (development preview, connection planned)"]
        DS["Designer and versions"] --> EN["Process engine"]
        EN --> MON["Monitoring"]
    end
    EO -- "signed event" --> EN
    EN -- "command with idempotency key" --> CMD
    EN -- "human step" --> HT
    HT -- "result event" --> EN
```

Principles for the design: CASMIQ validates each command as it would for a person, a process has a declared identity with minimum rights, commands can be repeated, a running instance keeps its version, and CASMIQ works when the engine is not available.

## 8. Reporting and analytics architecture

### 8.1 Separation of calculation, composition and interpretation

```mermaid
flowchart TB
    D[("Operational data")] --> CA["Calculation<br/>dataset providers, metric dictionary"]
    AZ["Authorization per viewer"] --> CA
    CA --> CO["Composition<br/>report definition: widgets, filters, layout"]
    CO --> RV["Rendering<br/>screen, print, snapshot"]
    CA -. "figures only" .-> AI["Interpretation by AI (planned)<br/>labelled, linked to figures"]
    AI -.-> RV
    Q["Question in words (planned)"] -.-> DF["Proposed definition"]
    DF -.-> CO
```

| Layer | Authority | State |
|---|---|---|
| **Calculation** | Authoritative. Defined once. Computed by the application under the viewer's rights | Existing |
| **Composition** | A person's choice. Schema-validated, no query language | Existing |
| **Rule-made summary** | Deterministic sentences from figures | Existing in My Reports |
| **AI composition** | A proposal for a definition that a person inspects | Planned |
| **AI interpretation** | Not authoritative. Must be labelled and refer to displayed figures | Planned |

### 8.2 In-app Report Studio

A report is a JSON definition. Each widget names a registered dataset, measures and dimensions. When a report is opened, the server validates the definition, authorizes each dataset for the present viewer, aggregates with a limit and returns data for rendering. A **live** report therefore differs correctly between viewers, while a **snapshot** freezes one author's view and is marked.

This foundation was designed with later extraction in mind: definitions, dataset descriptions and rendering do not depend on real estate. The extraction itself has not started. [Report Studio](../report-studio/README.md) remains the home of the reusable product.

## 9. Integration architecture

| Direction | Mechanism | Safeguards | State |
|---|---|---|---|
| In: provider events | Webhook endpoint per provider application | Signature, replay protection, store before processing | Built, simulated |
| In: other systems | Signed lead connector | Registered source, signature, external reference | Built |
| In: website | Hosted form | Validation, abuse limits, consent | Built, off by default |
| In: files | Import with preview | Row results, repeatable | Built |
| Out: events | Webhook subscriptions | Allow-list, signature, retry, restricted destinations | Built, off by default |
| Out: provider calls | Adapter in background or on an explicit action | Timeouts, encrypted credentials, health | Built |
| Both: machine access | Tokens with scopes | Hash storage, expiry, off by default | Built |
| Both: assistant | Broker and delegated grant | Section 6.3 | In development |

**Synchronous or asynchronous.** A person's command is answered synchronously with the result of the business transaction. Everything that leaves the installation happens asynchronously, except an explicit "test connection" or "refresh" chosen by a person.

**Error handling.** Temporary provider errors are retried with growing intervals. Permanent errors are recorded with a readable reason and shown in health and exception views. Repeated failure parks an item for a person.

**Shared provider applications.** An accepted decision describes a gateway that receives events for several isolated installations and forwards them. It is not built.

## 10. Security, reliability and scalability

This table describes principles and state at a level suitable for publication. It is not a security assessment.

| Area | Implemented | Proposed or outstanding |
|---|---|---|
| **Authentication** | Sessions, second factor, recovery codes, attempt limits | Single sign-on for larger customers (idea) |
| **Authorization** | Central permissions, scope inside queries, module gates | Custom roles per organization |
| **Isolation** | Separate installation and database per customer, plus organization context in code | A shared model would need a new decision and threat model |
| **Data protection** | Encrypted credentials, redacted logs, private files, privacy requests | Approved retention periods, legal review, encryption choices for the host |
| **Auditability** | Append-only entries in the business transaction | Longer-term archive |
| **Input and output** | Validation, strict error format, content security policy, restricted outgoing destinations | Independent test |
| **Failure recovery** | Rehearsed scripts for backup, migration inspection and rollback in a test environment | Restore on the real host, off-site copy |
| **Observability** | Health, heartbeat, request identifiers, error forwarding | Alerts connected to people, service objectives |
| **Performance** | Statement budgets, index checks, page-size budgets | Measurement on the production host |
| **Scaling** | More installations for more customers | More than one server for one customer |
| **Release safety** | A person releases. Checks before and after the switch | Release from one line, signed release record |

### 10.1 Trust boundaries

```mermaid
flowchart LR
    subgraph Untrusted["Not trusted"]
        BR["Browser input"]
        PV["Provider payload"]
        MT["Model output"]
        RT["Text inside records"]
    end
    subgraph Edge["Verification"]
        V1["Session, validation"]
        V2["Signature, deduplication"]
        V3["Reply contract"]
    end
    subgraph Core["Trusted core"]
        AU["Authorization"]
        DS["Domain rules"]
        DB[("Data and audit")]
    end
    BR --> V1 --> AU
    PV --> V2 --> DS
    MT --> V3 --> AU
    RT --> V3
    AU --> DS --> DB
```

## 11. Architecture decisions

Decisions with status **Accepted** have been accepted by the product owner in the project's decision records. **Working** means applied in code without a separate formal acceptance. **Proposed** is a recommendation.

### AD-01 Modular monolith on a mature web framework

- **Context:** a small team must deliver a broad application with strong consistency.
- **Approach:** one Laravel application with enforced internal modules.
- **Alternatives:** Python or Go services, microservices, a low-code base.
- **Rationale:** transactions across modules are simple, operation is inexpensive, and boundaries can still be tested.
- **Trade-offs:** all modules are released together. Discipline depends on tests and review.
- **Consequences:** extraction is possible where contracts are clean.
- **Status:** Accepted.

### AD-02 One installation and database per customer, organization-aware code

- **Context:** customer data must be isolated, and the first customers are few.
- **Approach:** separate installations. The code still carries an organization context everywhere.
- **Alternatives:** a shared database with a customer key, a schema per customer.
- **Rationale:** a strong boundary, individual backup and restore, and a later shared model remains possible.
- **Trade-offs:** operating effort grows with the number of customers. Sign-up cannot be immediate without automated provisioning.
- **Consequences:** provisioning and fleet tools become important.
- **Status:** Accepted. A shared model is outside the current direction.

### AD-03 Other languages only behind contracts

- **Context:** AI and automation may need other runtimes.
- **Approach:** the core stays the system of record. Other components use versioned APIs, signed messages and events.
- **Alternatives:** direct database access for other components.
- **Rationale:** rules and audit cannot be bypassed.
- **Trade-offs:** contracts must be maintained in two places.
- **Status:** Accepted. No second runtime is in operation.

### AD-04 React and TypeScript with an own component library

- **Context:** dense, role-specific screens on desktop and phone.
- **Approach:** a separate browser application on CrisGen UI.
- **Alternatives:** server-rendered pages, a commercial component suite.
- **Rationale:** typed contracts and full control of accessibility and size.
- **Trade-offs:** the library must be maintained.
- **Status:** Accepted.

### AD-05 Business change, audit and event in one transaction

- **Context:** a lost event or a missing audit entry destroys trust.
- **Approach:** a transactional outbox with idempotent consumers.
- **Alternatives:** publish directly after saving, a broker with distributed transactions.
- **Rationale:** no partial truth, without a new service.
- **Trade-offs:** side effects follow with a short delay.
- **Status:** Working, applied throughout.

### AD-06 One assignment mechanism for all records

- **Context:** leads, conversations and deals need responsibility.
- **Approach:** a neutral assignment module with pools, claims and handovers.
- **Alternatives:** an owner column in each table.
- **Rationale:** the same guarantees and history everywhere.
- **Trade-offs:** reading a record needs an additional relationship.
- **Status:** Working.

### AD-07 CASMIQ is the authority for lead ownership

- **Context:** lead providers have their own assignment fields.
- **Approach:** ownership is decided and recorded in CASMIQ. Forms carry no agent identifiers. Agents use their own provider login.
- **Alternatives:** two-way synchronization of owners.
- **Rationale:** one truth. Only documented provider interfaces are used.
- **Trade-offs:** the provider's own screens may show a different or no owner.
- **Status:** Accepted.

### AD-08 Built-in rules with narrow power

- **Context:** customers want automation, and errors at machine speed are expensive.
- **Approach:** allow-listed actions, one run per event, no chains, versions and review.
- **Alternatives:** scripts, a general workflow engine inside the application.
- **Rationale:** useful for routine reactions and safe by construction.
- **Trade-offs:** complex processes are not possible.
- **Consequences:** Workflow Studio is a separate component, not a larger rule editor.
- **Status:** Working. The Workflow Studio boundary is proposed.

### AD-09 Reports as definitions, not queries

- **Context:** users need their own reports without a way around permissions.
- **Approach:** definitions over registered datasets, authorized for each viewer.
- **Alternatives:** direct SQL, export to an external BI tool as the main path.
- **Rationale:** safe sharing and a path to AI-written definitions.
- **Trade-offs:** only prepared datasets can be used, and there are no free joins.
- **Status:** Accepted as an in-app module first. Extraction waits for a second consumer.

### AD-10 Assistant through delegated identity and capabilities

- **Context:** an assistant needs data and must not become a super-user.
- **Approach:** a CASMIQ broker, a short-lived grant, a fixed read list, live permission checks and proposals instead of writes.
- **Alternatives:** an administrator account for the assistant, copying data to a vector store, letting the browser call the runtime.
- **Rationale:** the smallest right that is useful, immediate revocation and a complete audit.
- **Trade-offs:** more requests per question, and the assistant cannot act alone.
- **Unresolved:** activation, data protection for real customers, durable conversations, wider capabilities.
- **Status:** boundary accepted for development with synthetic data. The implementation is under review.

### AD-11 CASMIQ is complete without AI

- **Context:** model quality, price and availability change.
- **Approach:** no core function depends on an AI component.
- **Alternatives:** conversation as the primary interface.
- **Rationale:** reliability, cost control and trust.
- **Trade-offs:** each conversational function also needs a conventional path.
- **Status:** Working principle.

### AD-12 No automatic merge of customers

- **Context:** a wrong merge discloses and destroys history.
- **Approach:** exact hints, and a person decides.
- **Alternatives:** automatic merging above a threshold.
- **Trade-offs:** some manual work remains.
- **Status:** Working.

### AD-13 Matching filters first, then AI analyzes and recommends

- **Context:** no outcome data exist. The owner set the direction on December 25, 2026: query filters, AI analysis of the results, and a qualified, presentable recommendation.
- **Approach:** the query decides which records are eligible. AI analyzes only those records and explains its recommendation. A simple rule-based ranking is kept as the baseline.
- **Alternatives:** visible weights as the only ranking (an earlier proposal in this set); a language model or embeddings searching the whole inventory without filters.
- **Rationale:** filters keep the result authorized and relevant, and AI can weigh facts that fixed weights miss. Agents must be able to defend a recommendation to a customer.
- **Trade-offs:** needs structured data entry. AI analysis adds cost, response time and variation, and its reasons must be checked.
- **Status:** Direction set, details proposed. Not built.

### AD-14 Tests on the real database engine, without hosted CI

- **Context:** behaviour differs between database engines.
- **Approach:** server engines in disposable containers for verification, a fast engine for the developer loop, and runs started by people or agents.
- **Alternatives:** hosted continuous integration.
- **Trade-offs:** nobody is forced to run tests. The date and revision of a run must be recorded.
- **Status:** Accepted. A mandatory release gate is recommended in [document 05](05-IMPLEMENTATION-PLAN.md).

## 12. Known architectural gaps

| Gap | Effect | Proposed direction |
|---|---|---|
| Three source lines carry different capabilities | No single revision contains the complete product | WP-01 |
| No idempotency key on several manual create operations | A repeated request could create a second task or viewing | Needed before an assistant or process executes changes |
| No property search by attributes | Matching and useful conversation about inventory are not possible | WP-11 |
| Development project is not an entity | Weak link between marketing, inventory and reporting | Decision Q8 |
| Assistant conversations are kept in memory | Lost on restart | Decide retention first, then storage |
| Shared provider gateway not built | Each installation needs its own provider application for now | WP-04 |
| Provisioning needs an operator | Time between request and use | WP-03 |
| Report definitions cannot join datasets | Some questions need two widgets | WP-10 |

## 13. Open questions

| # | Question |
|---|---|
| Q2 | Does intelligent matching belong to CASMIQ, to MJETHRO-AI or to a separate component? |
| Q12 | Which component stores conversations, for how long, and who may read them? |
| Q13 | Which AI providers and regions are acceptable for personal data, and under which agreement? |
| Q14 | Is Workflow Studio one shared service or one installation per customer? |
| Q15 | Which application is the second consumer that justifies the extraction of Report Studio? |
| Q16 | At which number of customers does one installation per customer stop being economical? |

---

[CASMIQ documentation index](README.md) · Previous: [Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md) · Next: [Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md)
