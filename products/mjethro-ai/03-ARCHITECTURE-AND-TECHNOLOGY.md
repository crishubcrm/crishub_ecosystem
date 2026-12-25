# 03. Architecture and technology

| | |
|---|---|
| Product | MJETHRO-AI |
| Category | Reusable AI agent and orchestration platform |
| Document version | 1.0 (replaces the earlier `ARCHITECTURE.md`) |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | Sections marked **Current** describe source `main`; **Candidate** describes unmerged work; **Proposed** is not built |
| Evidence | Source `main` `dbbb206`; candidate branch `33cf5b9` |
| Related | [02 Design](02-DESIGN-AND-SPECIFICATIONS.md), [04 Flows](04-PROCESS-AND-DESIGN-FLOWS.md), [05 Plan](05-IMPLEMENTATION-PLAN.md) |

**Contents:** [1 Executive architecture](#1-executive-architecture) · [2 System architecture](#2-system-architecture) · [3 Technology](#3-technology-and-engineering) · [4 Integration](#4-integration-architecture) · [5 Security](#5-security-and-reliability) · [6 Decisions](#6-architecture-decisions) · [7 Open questions](#7-open-questions)

## 1. Executive architecture

MJETHRO-AI separates three responsibilities. **Applications** own business data, rules, permissions and screens. **MJETHRO-AI** owns understanding, knowledge, coordination and controlled use of tools. **Agents** own a specialist role. Language models are external services that the platform calls; they hold no authority.

```mermaid
flowchart LR
    U(["User"]) --> A["Business application<br/>authority over data and actions"]
    A <-->|"identity, context,<br/>authorized operations"| M["MJETHRO-AI<br/>understand, retrieve, coordinate, control"]
    M <-->|"minimum necessary context"| P["Model providers"]
    M --- K[("Governed knowledge")]
    J["Agents<br/>JANE and others"] --- M
```

*Target relationship. The application connection is in development.*

The architecture has three main consequences:

1. A user keeps the same rights with the AI as without it.
2. A wrong model response can be unhelpful, but it cannot by itself change a business record.
3. Models, agents and applications can change separately because they meet at contracts.

The integration architecture was adopted by CrisHub on 2026-12-25 ([Integration architecture CH-ARCH-001](https://github.com/crishubcrm/mjethro-ai/blob/dbbb206a7f420988013c9ed5d098f2d8ff5c75a6/docs/architecture/CH-ARCH-001.md), private).

## 2. System architecture

### 2.1 Current architecture

**Current.** One Python service, organized into modules with clear boundaries, with small worker processes for tools and file parsing.

```mermaid
flowchart TB
    subgraph CLIENT["Clients"]
        WEB["Preview web page"]
        API["API callers"]
    end
    subgraph CORE["MJETHRO-AI service"]
        GW["API layer<br/>authentication, validation, limits"]
        AS["Assistant runtime<br/>bounded turn loop"]
        SK["Agent and skill registry"]
        CX["Context composition"]
        KN["Knowledge service"]
        TG["Tool gateway<br/>authorize, ground, approve, audit"]
        CR["Capability registry"]
        PM["Provider adapters and metering"]
        FI["File gate and router"]
        RL["Release control"]
    end
    subgraph WORK["Local worker processes"]
        SY["Synthetic CRM"]
        FW["File reader"]
        CP["Workflow validator and simulator"]
    end
    subgraph STORE["Storage"]
        KDB[("Knowledge and personal items<br/>SQLite")]
        ADB[("Accounts and usage<br/>SQLite")]
        MEM["Traces, approvals, audit<br/>memory only"]
    end
    LLM["External model providers"]
    WEB --> GW
    API --> GW
    GW --> AS
    GW --> FI
    RL --> SK
    AS --> SK
    AS --> CX
    AS --> KN
    AS --> PM
    AS --> TG
    TG --> CR
    TG -->|MCP| SY
    TG -->|MCP| FW
    TG -->|MCP| CP
    PM --> LLM
    KN --- KDB
    PM --- ADB
    TG --- MEM
```

### 2.2 Layers and components

| Layer | Component | Responsibility | Capability |
|---|---|---|---|
| Access | API layer | Authenticate, validate requests, apply rate and size limits | CAP-01 |
| Intelligence | Assistant runtime | Run one bounded turn from message to answer | CAP-01 |
| Intelligence | Agent and skill registry | Load, validate and select configuration | CAP-02, CAP-04 |
| Intelligence | Context composition | Build prompt layers with trust labels | CAP-05 |
| Knowledge | Knowledge service | Lifecycle, access filter, search, packs, personal items | CAP-07, CAP-08 |
| Control | Tool gateway | The only path to a tool | CAP-09 to CAP-11 |
| Control | Capability registry | What is verified and enabled | CAP-09 |
| Control | Release control | What may start, where, with which model | CAP-02 |
| Model access | Provider adapters and metering | Translate requests, reserve and settle cost | CAP-06 |
| Files | File gate, router, readers | Safe reading and generation | CAP-12, CAP-13 |
| Operations | Operations view, evaluation tools | Inspect and measure | CAP-17 |

### 2.3 Service responsibilities and communication

- Clients use HTTP with JSON. Progress is sent as server-sent events.
- The service calls tools through the Model Context Protocol over local process input and output.
- Application APIs use a common connector interface that handles response envelopes, errors, one retry for reads, and correlation identifiers. `main` contains the interface; the candidate contains the CASMIQ connector.
- Model providers are called through their official software libraries.
- There is no message queue, background scheduler or service-to-service network on `main`.

### 2.4 Data architecture

| Data | Owner | Storage today | Notes |
|---|---|---|---|
| Business records | Application | Not stored. Results used during a run and in short-lived conversation state | Live results expire from history after ten minutes |
| Application knowledge | Application subject owner, maintained in the platform today | Files, then SQLite index | Target: published by the application |
| Organization and personal knowledge | Organization or user | SQLite | Access policy per version |
| Conversations | User | Memory by default; optional SQLite with 30-day retention | |
| References | Conversation | With the conversation | Ten-minute life |
| Approvals, traces, audit | Platform | Memory | **Gap:** must become durable |
| Usage and accounts | Platform | SQLite | |
| Uploaded files | User | Temporary, tied to the conversation | |
| Agent, skill and registry configuration | Platform | Version-controlled files | |

### 2.5 Configuration architecture

Behavior that needs review is kept in versioned files: agents, prompts, skills, models, roles, applications, tools, capabilities and releases. Schemas validate them. Environment settings hold only deployment choices and secrets. The runtime checks digests between configuration and release record at start-up. This makes behavior reproducible. The cost is that business users cannot yet change configuration in a screen.

### 2.6 Runtime architecture

A turn runs within one process and one set of limits. File parsing and tools run in separate processes, so a parser failure does not stop the service. The main process keeps shared state in memory. For that reason only one service instance can run at present.

### 2.7 Deployment architecture

**Current.** A container behind a reverse proxy that provides HTTPS. A controlled preview with synthetic data runs this way. Access is limited to named testers. The release is identified in the health response, and a runbook covers start, backup and rollback. Addresses and operating details are not published.

**Proposed.**

```mermaid
flowchart TB
    LB["HTTPS entry point"] --> S1["MJETHRO-AI service"]
    LB --> S2["MJETHRO-AI service"]
    S1 --> PG[("PostgreSQL<br/>row-level isolation")]
    S2 --> PG
    S1 --> OBJ[("Object storage")]
    S2 --> OBJ
    PG --> JW["Job workers<br/>ingestion, workflows, evaluation"]
    S1 --> MON["Monitoring and alerts"]
    S2 --> MON
    JW --> MON
    S1 --> LLM["Model providers"]
    S2 --> LLM
```

*Proposed. PostgreSQL, object storage and job workers are candidates awaiting an owner decision. Nothing here is built.*

### 2.8 Difference between current and proposed

| Area | Current | Proposed | Reason |
|---|---|---|---|
| Identity | Development or preview accounts; signed delegation on the candidate | Delegated user identity from each application | Real permissions |
| Data store | SQLite and memory | Shared relational database | Several instances, durability, isolation |
| Tenant isolation | Application-level filters | Filters plus database-level rules | Defense in depth |
| Retrieval | Words (BM25) | Words plus meaning, if measured as better | Synonyms and mixed languages |
| Workflows | Validate and simulate | Durable execution | Long tasks |
| Knowledge ownership | Files in the platform | Published by application owners | Accuracy and scale |
| Observability | In-memory trace | Durable trace, metrics and alerts | Operation and audit |

## 3. Technology and engineering

### 3.1 Technology stack

| Area | Current choice | Reason |
|---|---|---|
| Language | Python 3.11 or later | Mature AI, document and web libraries |
| Web service | FastAPI, Uvicorn | Typed requests, asynchronous operation |
| Validation | JSON Schema and typed models | Same rules for configuration, tools and artifacts |
| Model access | Official OpenAI and Anthropic libraries; compatible access for xAI | Current features, less custom protocol code |
| Tool protocol | Model Context Protocol, official library | Open standard, replaceable servers |
| Knowledge search | SQLite FTS5 | Built in, local, explainable |
| Files | MarkItDown, pypdf, Pillow, openpyxl, python-docx, python-pptx, docxtpl, XlsxWriter | One reviewed reader or writer per format |
| OCR (optional) | OCRmyPDF, Tesseract, Ghostscript | Local processing. License obligations need review before production |
| Packaging | Docker, Caddy | Simple repeatable preview |
| Tests | pytest; GitHub Actions | Repeatable checks |

### 3.2 Key engineering patterns

**Bounded agent loop.** The model can ask for tools several times, but the final permitted step disables tools so that it must answer. Token, time and step limits end a run with a stable code.

**Context engineering.** The order of layers is fixed. Trusted policy comes first; untrusted content is escaped, labelled and placed last. Only one skill body is loaded, which saves tokens and lowers the chance of conflicting instructions.

**Retrieval.** The query is run as a full-text match. Access, publication state, validity, application and organization conditions are part of the same database query. BM25 then orders the permitted passages. The runtime adds flags for outdated, planned, conflicting or organization-specific information.

**Skill selection.** Points for trigger phrases and description words give an explainable result. The trace includes the scores.

**Model orchestration.** "Orchestration" today means one selected model in a controlled loop. The user or configuration chooses the model. There is no automatic routing by difficulty, cost or quality, and no fallback to another provider.

**Cost reservation.** The platform calculates the highest possible cost before it calls a provider and holds that amount. This prevents several parallel requests from passing the limit together.

**Tool execution.** The connector returns one of several distinct outcomes. A lost response to a change is recorded as unknown because repeating it could create a duplicate.

**File processing.** A deterministic router uses the detected type, not the file name. It chooses extraction, spreadsheet interpretation, image preparation or OCR, and records why.

**Machine learning.** All learned behavior is inside external models. MJETHRO-AI contains no trained ranking, scoring or forecasting model. See [CAP-18](02-DESIGN-AND-SPECIFICATIONS.md#cap-18-recommendations-and-predictive-models).

### 3.3 CrisHub-developed and external components

| Developed by CrisHub | External |
|---|---|
| Turn runtime, context composition, skill format and selection | Language models from providers |
| Tool gateway, approval, grounding, capability registry | Model Context Protocol and its library |
| Knowledge lifecycle, access model, application packs | SQLite and its FTS5 and BM25 functions |
| Provider interface, cost reservation and settlement | Provider libraries |
| File security gate, router, normalized document format, generation contract | File reading and writing libraries, OCR tools |
| Micro-action catalog, workflow draft validator and simulator, plan contract | Python, FastAPI, Uvicorn, Docker, Caddy |
| Release control and evaluation tools | pytest and GitHub Actions |

Some catalog entries and skills were informed by reviewed open-source references. The source repository keeps a record of origin and license. A full license and notice review is still needed before a public or commercial distribution.

## 4. Integration architecture

### 4.1 Contract-first approach

An integration has five parts: an API contract, a capability contract, an object contract, an error contract and a versioning rule. Each capability belongs to a class so that risk is clear.

| Kind of capability | Example | Control |
|---|---|---|
| Read | List my leads | User permission |
| Calculate or interpret | Summarize history | Evidence and labels |
| Prepare | Draft a message, pre-fill a form | User review |
| Change | Create a follow-up | Exact approval and application rules |
| High impact | Financial or irreversible action | Stronger approval; not available |
| Interface | Open a record | Host decides |

The effective permission is the **intersection** of the user's rights, the application's rules, the organization's settings, the agent's profile and the enabled capability.

```mermaid
flowchart LR
    R["Requested action"] --> U{"User may?"}
    U -->|yes| O{"Organization allows?"}
    O -->|yes| G{"Agent may?"}
    G -->|yes| C{"Capability enabled?"}
    C -->|yes| A{"Application rules pass?"}
    A -->|yes| X["Allowed, with approval for changes"]
    U -->|no| D["Refused"]
    O -->|no| D
    G -->|no| D
    C -->|no| D
    A -->|no| D
```

*Target model. Organization-level AI entitlements are planned; the other checks exist, with the real application side in development.*

### 4.2 CASMIQ

**Candidate, in development.** CASMIQ sends a signed turn request on behalf of its user. The request carries a short-lived delegated token, the page context and the message. MJETHRO-AI verifies it, reads permitted data through CASMIQ endpoints with the same delegated authority, and returns text, presentation cards and proposed form values. CASMIQ displays them and remains responsible for saving.

```mermaid
flowchart LR
    subgraph C["CASMIQ"]
        UI["Assistant panel"]
        SRV["Server: signs request"]
        API["Authorized read endpoints"]
        FORM["Own forms and rules"]
    end
    subgraph M["MJETHRO-AI"]
        EP["Signed turn endpoint"]
        RT["Agent runtime"]
        CON["CASMIQ connector"]
    end
    UI --> SRV --> EP --> RT --> CON
    CON -->|"delegated, read-only"| API
    RT -->|"answer, cards, form values"| SRV --> UI
    UI -->|"user completes"| FORM
```

Limits of the candidate: it has been tested only with a simulated CASMIQ, it is not merged, it makes no changes, and it does not stream answers.

### 4.3 JANE

JANE is an agent profile, knowledge and evaluation set, not a separate platform. Reviewed real estate knowledge is prepared outside the runtime and imported with a fixed version; imported items begin as drafts. The JANE profile is loaded only after its content, profile and evaluation are approved. Until then the preview runs the general companion agent under JANE's name, which is why preview behavior must not be presented as JANE's final behavior.

### 4.4 Workflow Studio and Report Studio

**Proposed.** Neither integration exists.

| Product | It would own | MJETHRO-AI would contribute |
|---|---|---|
| **Workflow Studio** | Process definitions, reliable execution, human tasks, schedules | Drafting a process from a description, preparing step input, explaining state |
| **Report Studio** | Official datasets, metrics, report definitions, rendering | Finding a report, explaining results, proposing a definition |

A technical evaluation concluded that a workflow product could be a later execution component through a defined contract, and should not be adopted unchanged. The boundary must avoid two workflow engines or two calculations of the same metric.

### 4.5 Other products and external systems

A new application needs a registered identity, delegated user authorization, a capability catalog, a connector, a knowledge pack and acceptance tests. Email, messaging, calendar, document storage and web research need separate risk assessments. None is connected.

### 4.6 Integration readiness

An integration is ready for a pilot only when:

1. identity and organization are verified on every request;
2. each capability is documented, tested and enabled for the environment;
3. denied and cross-organization cases are tested against the real application;
4. errors and unknown outcomes are shown correctly;
5. changes have approval, version checks and duplicate protection;
6. audit events can be joined across both systems;
7. the application works normally while MJETHRO-AI is stopped;
8. owners accept the evaluation, privacy and support evidence.

No integration meets this definition today.

## 5. Security and reliability

### 5.1 Trust boundaries

```mermaid
flowchart TB
    subgraph UNTRUSTED["Untrusted input"]
        MSG["User text"]
        FILE["Files"]
        TXT["Record and knowledge text"]
        OUT["Model output"]
    end
    subgraph TRUSTED["Enforced by the server"]
        ID["Identity and capabilities"]
        POL["Registry, gateway, grounding"]
        APR["Approval"]
    end
    subgraph AUTH["Application authority"]
        BR["Business rules and record permission"]
    end
    MSG --> POL
    FILE --> POL
    TXT --> POL
    OUT -->|"requests a tool"| POL
    ID --> POL --> APR --> BR
    POL -->|"reads"| BR
```

### 5.2 Controls

| Area | Current control | Remaining work |
|---|---|---|
| **Authentication** | Token or tester account in the preview. Candidate: signed, short-lived delegation from CASMIQ | Production identity and key rotation |
| **Authorization** | Server-side roles, category limits, registry, repeated checks at approval | Organization entitlements and real application validation |
| **Data boundaries** | Owner, organization, application and scope conditions before retrieval | Application separation of personal items |
| **Tenant isolation** | Conditions in the service, tested | Database-level isolation, external security test |
| **Input validation** | Strict schemas, size limits, unknown fields refused | Continued testing with hostile input |
| **Prompt injection** | Untrusted content is labelled and escaped; authority is outside the model | Broader adversarial evaluation with live models |
| **Tool control** | Allowlist, risk class, limits, grounding, capped results | Per-organization settings, emergency switch |
| **Human approval** | Exact, single-use, short-lived, same user | Durable storage and user interface |
| **File safety** | Type, size, macro and archive checks; separate process | Malware scanning; stronger sandbox |
| **Privacy** | Minimum context, user-approved memory, deletion | Retention schedule, provider terms, impact assessment, encryption at rest |
| **Audit** | Decision and hashed arguments | Durable, tamper-evident storage and correlation |
| **Cost** | Reservation, user and daily limits, message rate | Organization budgets and alerts |

### 5.3 Error handling

Errors have stable codes and safe messages. A denied record and a missing record are treated so that the user learns nothing about records outside their access. Provider and connector errors are separated from business refusals. The detailed behavior is in [04, section 7.4](04-PROCESS-AND-DESIGN-FLOWS.md#74-failure-and-recovery).

### 5.4 Monitoring and performance

There is a health check, a trace with step times, usage accounting and a read-only operations page. There are no service-level objectives, central logs, alerts or load tests. In a local check on 2026-12-25, runs with a simulated model took about 3.5 seconds, mostly in starting tool processes. This is an observation on one development machine, not a benchmark. It points to a clear improvement: start only needed connections or keep them warm. The candidate already avoids unnecessary connections.

### 5.5 Scalability and recovery

The present design supports one instance. Knowledge, accounts and conversations survive a restart where their databases are configured. Approvals, traces and audit do not. Restart and reboot of the preview were checked on 2026-12-24. Before a pilot the platform needs shared durable state, a tested restore, defined recovery objectives and load evidence.

## 6. Architecture decisions

| ID | Decision and rationale | Alternatives | Trade-offs and consequences | Status |
|---|---|---|---|---|
| AD-01 | **Applications own data and authority.** Prevents a second CRM and conflicting rules | Copy data into the AI layer; direct database access | Depends on good application APIs; keeps permissions consistent | Accepted |
| AD-02 | **Modular single service.** One team and a changing domain | Microservices; code inside CASMIQ | Easy to test and deploy; scaling units come later | Accepted |
| AD-03 | **Own the turn loop.** Controls must be explicit | General agent framework | More code to maintain; every control point is testable | Accepted |
| AD-04 | **Official provider libraries behind one interface.** | One provider; a unifying third-party library | Adapter work per provider; avoids lock-in and hidden behavior | Accepted |
| AD-05 | **No automatic provider fallback.** Data must not reach an unexpected company | Silent fallback | Lower availability; predictable privacy, cost and quality | Accepted; revisit with approved policies |
| AD-06 | **MCP for tools, with a platform-owned manifest.** | Direct functions only; trust server descriptions | Standard connection and separate processes; extra start-up time | Accepted |
| AD-07 | **Lexical retrieval first.** | Vector database from the start | Simple and explainable; misses paraphrases | Accepted; review by evaluation |
| AD-08 | **Knowledge lifecycle with immutable versions.** | Edit in place | More review steps; answers can be traced to a version | Accepted |
| AD-09 | **Access filter before ranking.** | Filter results afterwards | More complex query; prevents hidden influence | Accepted |
| AD-10 | **Exact approval for each change.** | Trust chat confirmation; session approval | More clicks; no ambiguity about what was approved | Accepted |
| AD-11 | **Unknown outcome is a separate state.** | Retry automatically | User must check; prevents duplicates | Accepted |
| AD-12 | **Two artifacts for actions:** application catalog and platform registry | One shared list | Two reviews; knowledge never becomes permission | Accepted |
| AD-13 | **Rule-based routing first.** | Model-based routing | Limited language coverage; no cost, reproducible | Accepted; review by evaluation |
| AD-14 | **Shared foundation with decentralized knowledge ownership.** | One central team; separate AI in each product | Needs publication standards and owners | Proposed |
| AD-15 | **PostgreSQL as durable store.** | Continue SQLite; specialized stores | Operating effort; shared state and row-level isolation | Proposed |
| AD-16 | **Workflow execution component.** | Build a small executor; use Workflow Studio; adopt an engine | Affects product boundaries | Unresolved |

### Unresolved matters

- Synchronous or background processing for long tasks.
- Which component owns workflow state.
- Whether to add vector search inside the relational database or a separate service.
- Rules for keeping provider data and regional processing.
- Policy for changing the model of an approved agent.

## 7. Open questions

1. Who approves the shared-foundation technology, and against which evidence?
2. What availability and recovery targets will a pilot need?
3. Which application will prove reuse after CASMIQ?
4. How will an agent, contract and knowledge version be released together and rolled back?
