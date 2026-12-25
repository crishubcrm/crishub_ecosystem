# 03. Architecture and technology

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | Sections marked **Current** describe source `main`; **Proposed** is not built |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Related | [02 Design](02-DESIGN-AND-SPECIFICATIONS.md), [04 Flows](04-PROCESS-AND-DESIGN-FLOWS.md), [05 Plan](05-IMPLEMENTATION-PLAN.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

**Contents:** [1 Executive architecture](#1-executive-architecture) · [2 System architecture](#2-system-architecture) · [3 Technology](#3-technology) · [4 Definition](#4-workflow-definition-architecture) · [5 Execution](#5-execution-architecture) · [6 Integration](#6-integration-architecture) · [7 AI](#7-ai-assisted-execution-architecture) · [8 Security](#8-security-and-governance) · [9 Scalability](#9-scalability-and-performance) · [10 Decisions](#10-architecture-decisions)

This document replaces the earlier `ARCHITECTURE.md`, which described a proposed logical structure before the platform source had been examined.

## 1. Executive architecture

A person describes a process. Workflow Studio checks and publishes it. When the process starts, the engine follows it: it applies rules, asks applications to act, waits for people and, in the future, asks an AI service to interpret information. Everything that happens is recorded.

```mermaid
flowchart TB
    subgraph People
        BU(["Process owners<br/>and designers"])
        AP(["Approvers<br/>and staff"])
    end
    subgraph WS["Workflow Studio"]
        D["Workflow Designer"]
        DEF[("Published<br/>workflow definitions")]
        E["Workflow Engine"]
        R{"Rules and<br/>conditions"}
        H["Human tasks<br/>and approvals"]
        M["Execution history<br/>and monitoring"]
    end
    subgraph Apps["Business applications"]
        EV["Business events"]
        AC["Application actions"]
    end
    AI["MJETHRO-AI<br/>intelligence services"]
    SH["Shared services<br/>identity, files, notifications"]
    BU --> D --> DEF --> E
    EV -.-> E
    E --> R
    R --> H
    AP --> H --> E
    R --> AC
    R -.-> AI
    AI -.-> R
    E --> M
    M --> BU
    WS --- SH
```

*Target view for all readers. Solid lines exist in the platform in at least a first form. Dotted lines (business events and AI) are proposed. Application actions exist for three connectors; CASMIQ is not connected.*

Three separations carry the design:

| Separation | Reason |
|---|---|
| **Description and execution** | A process can be drawn, checked and reviewed without being able to do anything |
| **Execution and business data** | The application stays the authority for its records; the engine only remembers what it needs |
| **Decision and intelligence** | An AI answer is information. Rules and people turn it into a decision |

## 2. System architecture

### 2.1 Current structure

```mermaid
flowchart TB
    subgraph Browser
        ST["Studio<br/>steps, canvas, forms"]
    end
    subgraph Platform["Platform service, one deployable unit"]
        AU["Identity and<br/>permissions"]
        DM["Definitions,<br/>validation, publishing"]
        RG["Action registry<br/>and connections"]
        RN["Runs, tasks,<br/>cancellation"]
        AG["Agent gateway"]
        AT["Audit"]
    end
    subgraph Workers
        IN["Interpreter"]
        DI["Action dispatcher"]
        RL["Start relay"]
    end
    TE["Durable execution<br/>engine"]
    DB[("Platform database<br/>definitions, runs, audit")]
    FI[("File storage")]
    EX["External service<br/>Google Drive"]
    CA["Customer-hosted agent"]
    ST -->|"HTTPS"| Platform
    Platform --> DB
    RN -->|"start, signal, cancel"| TE
    TE <--> IN
    IN --> DI
    DI --> EX
    DI --> FI
    IN -->|"record transitions"| DB
    RL --> DB
    RL --> TE
    CA -->|"outbound only"| AG
    AG --> DB
```

*Current structure at source `0ad0f49`. In the Studio, only workflows, connections and account functions use the service; runs, tasks, approvals, reports and process pages still use browser sample data (G-03).*

### 2.2 Components

The earlier plan listed twelve candidate components. The source shows which of them need to be separate programs and which are better as modules. The rule applied is: **separate a component only when it must scale, fail or be secured separately.**

| Component | Responsibility | Form | Status |
|---|---|---|---|
| Workflow Designer | Editing, inspecting, publishing | Browser application | Prototype |
| Definition Manager | Drafts, revisions, versions, archive | Module of the platform service | Implemented |
| Validator | Structural and semantic checks | Library used by the service; same rules at editing and publishing | Implemented |
| Workflow Engine | Interpret a version, choose the next step | Separate worker process with one general interpreter | Implemented |
| Event Management | Receive, check, store and match events | Module of the service with a durable inbox; a separate receiver only if load requires it | Planned |
| Rules and Condition Engine | Evaluate expressions | Library inside the interpreter; no separate service is justified at this scale | Implemented |
| Action Execution Framework | Verify, invoke and check actions | Module inside the worker; actions may run in three locations | Implemented |
| Execution State Manager | Current state and history | Shared: the engine holds the working state, the platform database holds the business record | Implemented |
| Scheduler | Timers within runs; scheduled starts | Timers come from the engine; scheduled starts should use the same engine and not a second scheduler | Timers implemented, starts planned |
| Human Approval Manager | Tasks, decisions, deadlines | Module of the service; waiting is done by the engine | Implemented; assignment planned |
| AI Integration Adapter | Structured requests to MJETHRO-AI | One action type behind the action framework | Planned |
| Monitoring and Audit | History, metrics, alerts, audit | Record is a module; metrics and alerts use operations tools | Record implemented, metrics planned |

### 2.3 Layers

| Layer | Contains | Must not |
|---|---|---|
| User experience | Studio, inbox, monitor, process pages | Decide permissions or hold secrets |
| Definition | Format, drafts, versions, templates | Contain executable program code |
| Validation | Schema, graph and contract checks | Change the definition |
| Execution and orchestration | Interpreter, timers, waiting, retry | Know application-specific terms |
| Integration | Connectors, events, agents, AI adapter | Bypass the target application's permissions |
| Data and state | Platform database, engine store, files | Be shared directly with another product |
| Security and governance | Identity, roles, isolation, approvals, audit | Depend on the browser |
| Operations | Health, metrics, backup, alerts | Record personal data or secrets in logs |

### 2.4 Deployment

One shared installation serves several organizations with strict data separation. A dedicated installation for one customer is an accepted option of the same design. Work can be executed in three places:

```mermaid
flowchart LR
    W["Published workflow"] --> C["Platform worker<br/>built-in actions"]
    W -.-> R["Approved remote service<br/>signed calls"]
    W --> A["Customer-hosted agent<br/>data stays local"]
    C --> X["Cloud services"]
    A --> L[("Customer database")]
```

*Platform and customer-hosted execution are current. Remote execution is designed and switched off.*

A development and demonstration environment exists. It is not a production service and has no service level. Its addresses and configuration are intentionally not published here.

## 3. Technology

| Area | Current choice | Origin | Notes and alternatives |
|---|---|---|---|
| Studio interface | Browser application in JavaScript without a build step; FlowCanvas design system | CrisHub-developed | A framework migration was considered and postponed: it adds cost before it adds function |
| Canvas | Own node and edge rendering | CrisHub-developed | Established graph libraries remain an option if large graphs or collaborative editing require them |
| Platform service | TypeScript on Node.js with the NestJS framework | Third-party framework, CrisHub code | Modular single service rather than many small services |
| Contracts | OpenAPI and JSON Schema | Open standards, CrisHub schemas | Checked automatically |
| Database | MySQL 8 | Third-party | Relational integrity plus JSON documents |
| Durable execution | Temporal, open source (MIT) | Third-party engine, CrisHub interpreter and adapter | See D-03 |
| Expressions | JSONata | Third-party library | Data transformation language without system access |
| Action framework, connectors | Own manifest format and dispatcher | CrisHub-developed | Existing automation platforms were reviewed; license terms and coupling spoke against embedding them |
| Customer-hosted agent | Node.js program with outbound connection | CrisHub-developed | |
| Background processing and queue | Provided by the execution engine; a small relay in the worker for accepted starts | Both | No additional queue product |
| Scheduling | Engine timers | Third-party engine | Scheduled starts planned on the same basis |
| Business events | Envelope based on the CloudEvents standard | Open standard, CrisHub profile | Contract only |
| Tests | Service tests against a real database, end-to-end tests with real engine, browser tests with Playwright | Third-party tools, CrisHub tests | |
| Monitoring | Health checks and structured records | CrisHub-developed | Metrics and alerts to be selected (WP-06) |
| Desktop product | Electron interface, worker in Rust, local SQLite journal | Third-party foundations, CrisHub code | Separate repository, in development |
| CASMIQ (for integration) | PHP with Laravel, React, relational database | Third-party foundations, CrisHub code | Own event delivery, rules and plugin interface |

**What CrisHub developed:** the Studio, the definition format and its validation, publishing with action locks, the interpreter, the action registry and dispatcher, the task and approval model, the connection manager, the agent and its protocol. **What CrisHub did not develop:** the durable execution engine, the database, the web frameworks and the expression language.

## 4. Workflow definition architecture

| Aspect | Design | Status |
|---|---|---|
| Representation | Declarative directed graph in JSON; see [02, section 4](02-DESIGN-AND-SPECIFICATIONS.md#4-workflow-definition) | Implemented |
| Nodes and connections | Steps with stable keys; edges carry an outcome, an expression or a default | Implemented |
| Schema validation | Published JSON Schema at the service boundary; semantic rules in code | Implemented |
| Expressions | Text in one language; evaluated on a copy of run data | Implemented |
| Parameter binding | Each input is a fixed value or an expression, also nested | Implemented; no visual picker |
| Definition versioning | Two independent numbers: the format version and the workflow version | Implemented |
| Portability | Engine-neutral content; connections are names, not secrets | Format ready; export and import planned |
| Backward compatibility | Unknown extension fields are allowed only under a prefix. A new format version needs a reader for the old one or a tested converter | Rule accepted; not yet exercised because one format version exists |

**Trade-off accepted.** A graph format is less expressive than program code. Some processes will not fit. The answer is a new step type or a new action with a contract, not a "run script" step.

**Known mismatch.** The validator accepts connections labeled "yes" and "no" after a condition step. The interpreter evaluates conditions through expressions and reports the outcome as "default", so such a workflow publishes but stops at run time. This was reproduced on 2026-12-25 (G-05) and shows why validator and interpreter need shared test cases.

## 5. Execution architecture

### 5.1 Execution models

| Model | Support | Why it is or is not needed |
|---|---|---|
| Asynchronous | **Supported.** A start returns a run identifier at once | Processes take longer than a web request |
| Synchronous | Not supported | A caller that needs an immediate answer should call the application's own function |
| Stateful, long-running | **Supported** | Waiting for people is the core case |
| Sequential | **Supported** | |
| Conditional | **Supported** with expressions and outcomes | |
| Event-driven start | Planned | Main entry for application integration |
| Scheduled start | Planned | Reminders and regular work |
| Parallel | Planned (C-14) | Real need: several confirmations, onboarding tasks |
| Distributed | **Supported in part**: several workers, customer-hosted agent | Needed for data that must stay local; not a goal in itself |
| Repetition over lists | Planned with limits | One run per item is the first answer |
| Waiting for an external event | Planned | Follow-up processes must notice that a customer replied |

### 5.2 How a run is executed

1. The service checks permission, version and input, and stores the run as queued.
2. It asks the engine to start. If the engine does not answer, a relay repeats the attempt later. The identifier of the run is also the identifier in the engine, so a repeated start cannot create a second execution.
3. The interpreter reads the published definition and the action lock that belong to the run.
4. For each step it records the beginning, performs or waits, records the result and selects the next step.
5. Waiting uses no process: the engine stores the state and wakes a worker when a decision arrives or the time is reached.
6. At the end the final state and output are recorded.

One general interpreter is used for all workflows. A new workflow therefore needs no program and no deployment.

### 5.3 State

| State | Kept by | Purpose |
|---|---|---|
| Working state: position, timers, pending decisions | Execution engine | Exact continuation after a crash |
| Business record: run, transitions, tasks, files, errors | Platform database | Queries, audit, reports, long-term access |
| Business data: customers, requests, documents | The application | Authority |
| Draft and sample state | Service for workflows; browser for demonstration mode | Editing |

The database record is written with a fixed sequence number per transition. If the same write is repeated after a crash, the database recognizes it. The record is the reference for people; the engine is the reference for continuation. If they ever differ, a repair procedure must be defined before production (WP-05).

### 5.4 Reliability mechanisms

The main danger is not that a step fails, but that nobody knows whether it happened.

| Topic | Mechanism | Status |
|---|---|---|
| Idempotency | Every action call has a key made from run and step, or chosen by the designer. The action uses it to recognize a repetition | Implemented |
| Duplicate starts | Optional key per workflow; the second start returns the first run | Implemented |
| Duplicate events | Durable inbox with the event identifier; one run per event and workflow | Planned |
| Retry | Temporary errors only; growing pauses; fixed maximum | Implemented |
| Timeout | Per action attempt; per human step | Implemented |
| Checkpoints | Every transition is a recovery point | Implemented |
| Failure isolation | A failing run does not stop others; actions run outside the interpreter logic | Implemented; limits per organization missing |
| Runaway protection | Step budget per run, output size limit | Implemented |
| Unprocessable work | Visible list with reason and owner, repeat after repair | Planned (WP-05) |
| Compensation | An explicit business action, such as "cancel the reservation request", with its own permission and approval | Conceptual |
| Partial execution | Completed effects stay and are shown; the run ends as failed or continues on the failure path | Implemented |
| Uncertain result | If an external system may or may not have acted, ask it before repeating. Never assume | Built for file upload by lookup; general rule planned |
| Cancellation | At a safe point; running external calls may complete | Implemented |
| Recovery | New worker continues from stored state | Implemented and tested with forced termination |

"Exactly once" cannot be promised across independent systems. The honest promise is: **each transition is recorded once, each action is attempted at least once, and actions that support a key take effect once.**

### 5.5 Versioning and running work

| Situation | Rule | Status |
|---|---|---|
| Draft is edited | Published versions and runs are unaffected | Implemented |
| New version is published | New starts use it; running work keeps its version | Implemented and demonstrated |
| Identical content is published again | Refused | Implemented |
| An action gets a new version | Published workflows keep the locked one until they are published again | Implemented |
| An action is found dangerous | Revoking stops it everywhere, also in running work | Implemented |
| A version must no longer start | Mark it as retired; existing runs finish | Check exists; user function planned |
| Rollback | Make an earlier version current for new starts | Planned |
| Running work must change | Default: finish on the old version. Alternatives: cancel and restart with approval; migrate at a safe step with an explicit mapping | Planned; migration only after a real need is shown |
| A template changes | Copies are unaffected; owners may be told that a newer template exists | Planned |

## 6. Integration architecture

### 6.1 Principles

1. **Applications are connected, not absorbed.** No shared database and no copied business rules.
2. **Contracts before code.** Each event and action has a name, a version, a schema and an owner.
3. **Identifiers rather than records.** An event says that lead 123 changed; the workflow reads the current state with permission.
4. **The target decides.** The application checks its own permission at the moment of the call.
5. **Domain terms stay at the edge.** "Lead", "property" and "reservation" appear in connectors and templates. The engine knows "step", "task" and "action".
6. **Everything can be switched off.** An application must continue to work without Workflow Studio.

```mermaid
flowchart TB
    subgraph CASMIQ
        O["Business change"] --> OB[("Event store")]
        API["Authorized<br/>operations"]
        P["Permission and<br/>business rules"] --- API
    end
    subgraph AD["CASMIQ connector"]
        T1["Event translation"]
        T2["Action mapping"]
    end
    subgraph WF["Workflow Studio core"]
        IB[("Event inbox")] --> MT["Trigger matching"] --> EN["Engine"]
    end
    OB -.->|"signed message"| T1 -.-> IB
    EN -.-> T2 -.->|"authorized call"| API
    API -.->|"result, then read back"| T2
```

*Proposed. Parts exist on both sides: CASMIQ records and can deliver signed events, and Workflow Studio has an action framework. The connector and the inbox do not exist.*

### 6.2 CASMIQ

#### What CASMIQ already has

| Mechanism | Description | Use for the integration |
|---|---|---|
| Business events | Changes are recorded together with the business transaction and delivered afterwards; events have versioned schemas | Source of triggers |
| Outbound messages | Signed delivery to registered receivers, with repetition and a list of undeliverable messages; off by default | Transport to the event inbox |
| Application interface | Versioned operations with permission checks; machine access is optional and off by default | Target of actions |
| Capability catalog | Inventory of operations with a risk class | Basis for deciding which actions may be registered |
| Automation rules | Event, conditions and a short list of permitted actions, with draft, approval and publication | Remains the right tool for immediate, simple reactions |
| Operational requests and approvals | Request types, approval chains, escalation, protection against self-approval | Remains the authority for CRM approvals |
| Plugin interface | Declared permissions, events and jobs for add-ons | Possible way to embed tasks and status in CASMIQ |
| Audit | Record of security-relevant and business changes | Receives the workflow's identity as origin |

#### Division of work

| Need | Use |
|---|---|
| React at once with one or two internal steps | CASMIQ automation rule |
| Protect a CRM record from an unapproved change | CASMIQ approval |
| Coordinate several people, wait for days, use another system, or combine products | Workflow Studio |
| Enforce that a rule always holds | CASMIQ business logic, never a workflow |

If both react to the same event, one of them must be the declared owner of the follow-up. Otherwise a person receives two reminders or a loop appears. The decision is open (Q-02).

#### Contract differences found

The two sides were designed separately. The review found these differences, which the connector must resolve:

| Topic | CASMIQ today | Platform's draft contract | Consequence |
|---|---|---|---|
| Event envelope | Own compact format | CloudEvents profile with added fields | Translate in the connector |
| Event name | Name contains the version | Version is a separate field | Mapping table |
| Content | Mostly identifiers | Draft expects contact details in the event | Follow CASMIQ: send identifiers, read details with permission. It is also the better choice for privacy |
| Signature | Own header format | Different header names | Verify in the connector |
| Lead creation | Lead already exists in CASMIQ | Draft example creates a contact again | Replace the example process |
| Identity | Machine access acts as a service identity | Draft assumes separate application credentials | Decide under which identity a workflow acts (Q-04) |
| Installation | One installation and database per customer company | One platform with several organizations | Each CASMIQ installation is its own connection, bound to one organization |

#### Proposed first actions and events

| Direction | Candidate | Reason |
|---|---|---|
| Event | Lead created, lead status changed, activity recorded, task completed | Enough for scenario A |
| Read | Lead summary, last activity, responsible person | Decide whether to continue or stop |
| Action | Create an internal task, add an internal note, send an in-app notice | Low risk, visible, correctable |
| Later, with approval | Change responsible person or status | Affects people's work and reports |
| Not planned | Messages to customers without a person, deletion, financial changes, permission changes | Risk is too high for automation |

### 6.3 MJETHRO-AI

**Proposed.** Workflow Studio sends a bounded question and expects a structured answer. MJETHRO-AI selects model, prompt and knowledge, enforces its own limits and returns result, evidence and usage. It does not decide the next step and holds no process state. The details are in [section 7](#7-ai-assisted-execution-architecture).

MJETHRO-AI can also **draft** workflows. It has a prototype that turns a described procedure into a checked and simulated draft but deliberately executes nothing. Workflow Studio could be the place where such a draft becomes a definition, is reviewed and runs. MJETHRO-AI's own documentation keeps the question open which component should execute workflows ([MJETHRO-AI, 03](../mjethro-ai/03-ARCHITECTURE-AND-TECHNOLOGY.md#44-workflow-studio-and-report-studio)). This documentation recommends one rule for both products: **one owner per run** (Q-01).

### 6.4 JANE

**Investigation.** JANE is a conversational agent intended for CASMIQ users. It is not deployed there. Useful questions for JANE would be "which approvals are waiting for me?" or "why did this request stop?". JANE would read the state through an authorized interface, as the signed-in user, and link to the task. It would not approve, reject, repair or start consequential work on its own. A user request such as "start the onboarding process" becomes a proposal that the user confirms.

### 6.5 Report Studio

**Proposed.** Workflow Studio is the authority for execution facts. Report Studio presents them. The connection should be a described data set (runs, steps, tasks, durations, outcomes, by version and period) with the viewer's permission applied at the source. Report Studio must not read the engine's store or recalculate measures under the same name (Q-14). CASMIQ already contains a built-in report designer with a data set interface; the same idea can be used here.

### 6.6 Workflow Desktop and other applications

Workflow Desktop is a separate product in development. It can run workflows locally with its own journal, or act as a managed worker that performs single steps for the platform. The rule is again one owner per run.

Another application joins by the same path as CASMIQ:

1. register the application, its installations and its owner;
2. publish event schemas and choose low-risk actions;
3. deliver a connector manifest;
4. pass contract tests for refusal, duplicates, outage and wrong organization;
5. provide a small template that shows value;
6. enable it for one organization at a time.

### 6.7 Context, authentication and errors

| Topic | Rule | Status |
|---|---|---|
| Context | Organization, workflow, version, run, step and correlation identifier travel with every call | Implemented inside the platform; proposed for applications |
| Application to platform | Signed messages from a registered source | Planned |
| Platform to application | Limited credential per connection; person-bound authority where a person's rights matter | First form implemented; person-bound planned |
| Data boundary | Only fields named in the contract; no secrets in run data | Design rule |
| Refused operation | Permanent error with the application's reason; no repetition | Implemented in the framework |
| Application unavailable | Temporary error, repetition, then failure path | Implemented in the framework |
| Changed contract | Old major version stays available until workflows have moved | Rule accepted |
| Plugins | New actions through manifests; code from others needs review, signature and isolation | Built-in only today |

## 7. AI-assisted execution architecture

**Status: proposed.** The accepted decision is that AI agents may exist only *inside* one step type (D-09). No such step can run today.

```mermaid
flowchart TB
    subgraph Deterministic["Deterministic, Workflow Studio"]
        A["Select permitted fields"] --> B["Request with task,<br/>result schema and limits"]
        V{"Structure and<br/>evidence valid?"}
        R{"Business rules"}
        H["Person reviews"]
        F["Fixed fallback path"]
        X["Authorized action"]
    end
    subgraph Probabilistic["Probabilistic, MJETHRO-AI"]
        I["Interpret, extract,<br/>classify or draft"]
    end
    B --> I --> V
    V -->|"yes"| R
    V -->|"no"| F
    I -->|"error, limit or timeout"| F
    R -->|"clear and low risk"| X
    R -->|"uncertain or consequential"| H
    F --> H
    H -->|"approved"| X
```

*Proposed boundary between deterministic and probabilistic processing.*

| Topic | Design |
|---|---|
| **Responsibility of the step** | Ask one defined question and return data in one defined structure. It cannot call business actions |
| **Context preparation** | The definition names the fields that may be sent. Unlisted fields are not sent. Personal data is reduced or replaced where possible |
| **Invocation** | Through the action framework: key, time limit, one recorded attempt. A repeated attempt can give a different answer, so the accepted answer is stored and reused after a restart |
| **Structured output** | Schema with permitted values, including "unknown". Free text is allowed only in fields meant for people |
| **Validation** | Structure, permitted values, evidence present in the source, identifiers exist and belong to the organization |
| **Uncertainty** | A model's own confidence is a hint and not a probability. Thresholds need an evaluation set. Without one, the rule is "a person decides" |
| **Human review** | Shows source, proposal and difference. The person can correct the proposal, and the correction is recorded |
| **Fallback** | A path without AI is mandatory: a manual task or a fixed rule |
| **Errors** | Invalid answer, refusal, timeout, limit and outage are separate outcomes |
| **Audit** | Purpose, fields sent, service and configuration version, answer, checks, reviewer, cost. Full text only where the retention rule allows it |
| **Cost control** | Limit per call, run and organization; no unlimited repetition; small task before large task; report cost per completed process |
| **Hostile content** | Text from customers is data, never instruction. An answer cannot add steps, permissions or recipients |

Which capability first? Recommended order: classification with a small list of categories, then extraction with evidence, then drafting of internal text. Recommendations and process design assistance follow. Decisions without review are not planned.

## 8. Security and governance

| Subject | Rule | Status |
|---|---|---|
| Ownership | Each workflow belongs to an organization and names a process owner | Owner is a text field; responsibility process planned |
| Design permission | Create and change drafts | Implemented by role |
| Publishing permission | Separate permission; later a second person for sensitive processes | Permission implemented; review planned |
| Execution permission | Start, read and cancel are separate permissions | Implemented by role |
| Action authorization | Installed connector, locked version, connection with limited scope, and permission in the target | First three implemented |
| Decision authority | Only the assigned person or substitute; not the requester | Planned (WP-03) |
| Organization isolation | Organization comes from the session or registered source; each query is limited to it | Implemented and tested |
| Data access | Minimum fields, connection scope, local policy at the customer-hosted agent | Implemented in first form |
| Input validation | Schemas for definitions, starts, actions and results | Implemented |
| Credentials | Encrypted, never in definitions, browser, history or logs; replaceable | Implemented in first form; operations review open |
| External connections | Consent flow, limited scopes, revocation; remote calls switched off until address control and signing are complete | Implemented for one provider |
| Unauthorized automation | Publishing right, risk class of actions, limits, pause for an organization, visible owner | Partly; pause and risk rules planned |
| Audit | Actor, action, object, time | Implemented; retention and export planned |
| Sensitive data in the engine | Content held by the engine must be encrypted before sensitive business data is processed | Required before production (WP-12) |

### Automatic work and personal authority

When a process runs at night, nobody is signed in. Four possibilities exist:

| Approach | Advantage | Risk |
|---|---|---|
| As the author of the workflow | Simple | Rights of one person used for everyone; breaks when the person leaves |
| As the person who triggered it | Natural for requests | Person may have too many rights, or none for later steps |
| As a service identity with narrow permission | Stable, reviewable | Can become a hidden master key |
| **By step** | Precise | More design work |

The proposal is the last one: automatic low-risk steps use a **narrow service identity per connection**; a decision or change made by a person uses **that person's current rights at that moment**; a workflow never has more authority than its publisher and its connection were both allowed to give. The application records "done by the workflow, version 3, on the decision of this person". CASMIQ has a proposal for person-bound access, but it is not built. This remains open (Q-04).

## 9. Scalability and performance

**No load test has been performed.** The table names what the design allows and what must be measured.

| Topic | Design | To be measured or decided |
|---|---|---|
| Concurrent runs | Waiting runs use storage, not processes; workers can be added | Active runs per worker |
| Event capacity | Store first, process afterwards | Peak rate, delay to start |
| Queues | Engine task queues; separation by risk or organization possible | One organization must not slow the others |
| Long-running work | Durable timers | Thousands of timers due at the same moment |
| Execution latency | Several database writes per step | Median and high percentile |
| Schedules | Spread starts that are due at the same time | Accuracy against load |
| Storage growth | Rows per transition; larger results as files with a size limit | Archive and deletion rules (Q-08) |
| Monitoring overhead | Measures from existing records | Cost of live updates |
| File storage | Local storage in the present build | Shared object storage is required for several workers (WP-12) |

Improvement should follow measurement. The present design is suited to first pilots; additional components without a measured need would only add operating work.

## 10. Architecture decisions

Status: **Accepted** means recorded as accepted in the platform's decision records. **Proposed** and **Open** are recommendations of this documentation or questions for the product owner.

### D-01 Independent platform or part of CASMIQ

| Field | Specification |
|---|---|
| Context | CASMIQ already has rules, approvals and events. A general process product could be built inside it |
| Selected or proposed approach | Independent platform that connects by contract; a user can meet tasks inside the application |
| Alternatives | Extend CASMIQ's rule engine; copy a workflow module into each application |
| Rationale | Reuse beyond real estate, separate failure and release, no change of meaning for existing CRM functions |
| Trade-offs | A second system to operate; identity and events must be connected first |
| Consequences | Integration work becomes the critical path to visible value |
| Status | Accepted in practice: the platform is a separate product. The way it appears inside CASMIQ is open |
| Open question | Embedded view, separate application or both? (Q-03) |

### D-02 Declarative graph as definition format

| Field | Specification |
|---|---|
| Context | One representation has to serve list, canvas, validation, AI proposal and engine |
| Selected or proposed approach | Versioned JSON graph with JSON Schema |
| Alternatives | Code, diagram file, rule table, BPMN; compared in [02, section 4.1](02-DESIGN-AND-SPECIFICATIONS.md#41-representation) |
| Rationale | Checkable, portable, readable by several tools |
| Trade-offs | Less expressive than code; own format to maintain |
| Consequences | New behavior enters as step types or actions with contracts |
| Status | Accepted |
| Open question | Is export to BPMN needed by any target customer? |

### D-03 Durable execution engine

| Field | Specification |
|---|---|
| Context | Long waiting, timers, repetition and crash recovery are difficult to build correctly |
| Selected or proposed approach | Use Temporal behind an own adapter, with one general interpreter; keep the business record in the own database |
| Alternatives | Own engine on the database; job queue only; other workflow products and durable execution libraries |
| Rationale | Proven recovery behavior, permissive license, works with the chosen database |
| Trade-offs | A further system to operate and understand; two places hold state |
| Consequences | Definitions stay engine-independent; replacing the engine means replacing the adapter and interpreter |
| Status | Accepted; supported by a restart test |
| Open question | Operating effort for small dedicated installations |

### D-04 One general interpreter

| Field | Specification |
|---|---|
| Context | Each workflow could be translated into its own program |
| Selected or proposed approach | A single program reads any definition |
| Alternatives | Generate code per workflow |
| Rationale | No deployment for a new workflow; one place to test |
| Trade-offs | Interpreter changes must remain compatible with running work |
| Consequences | Compatibility tests for running work are mandatory before each engine change |
| Status | Accepted |
| Open question | How long must old interpreter behavior be supported? |

### D-05 Immutable versions with action lock

| Field | Specification |
|---|---|
| Context | Actions change independently from workflows |
| Selected or proposed approach | Freeze definition and exact action versions with fingerprints at publishing |
| Alternatives | Always use the newest action; copy the action code into the workflow |
| Rationale | What was reviewed is what runs; a dangerous action can still be revoked centrally |
| Trade-offs | Improvements reach a workflow only after it is published again |
| Consequences | Tools must show which workflows use an outdated action |
| Status | Accepted and implemented |
| Open question | Automatic republishing for harmless updates? |

### D-06 Registered actions with declared effects

| Field | Specification |
|---|---|
| Context | Automation needs power, and power needs a boundary |
| Selected or proposed approach | Manifest per connector; no free program step |
| Alternatives | Free HTTP or script step; embed an existing automation platform |
| Rationale | Reviewable, testable, limited rights; license independence |
| Trade-offs | Fewer connections at the beginning |
| Consequences | A developer kit and a review process are needed for growth |
| Status | Accepted |
| Open question | Rules for partner-built connectors |

### D-07 Three execution locations

| Field | Specification |
|---|---|
| Context | Some data must not leave a customer's network |
| Selected or proposed approach | Platform worker, approved remote service, customer-hosted agent with outbound connection |
| Alternatives | Only cloud; full local installation for everybody |
| Rationale | Smallest possible opening in the customer's network; same definition everywhere |
| Trade-offs | More states to observe; software on customer machines must be updated |
| Consequences | The agent's local policy has the last word |
| Status | Accepted; platform and agent implemented, remote switched off |
| Open question | Support model for customer-hosted agents |

### D-08 Human decision as an engine step

| Field | Specification |
|---|---|
| Context | Approvals could be handled by the application or by messages |
| Selected or proposed approach | Approval and task are step types; the decision is claimed once, then the engine continues |
| Alternatives | Email approval; polling an application's approval list |
| Rationale | Waiting, deadline and evidence in one place |
| Trade-offs | Two approval concepts exist next to each other: application approvals and workflow approvals |
| Consequences | Use the application's approval when it protects an application record |
| Status | Accepted; assignment rules planned |
| Open question | Where are organization structure and approval limits kept? (Q-05) |

### D-09 AI only within one step type

| Field | Specification |
|---|---|
| Context | AI agents can plan and act in loops, which conflicts with predictable processes |
| Selected or proposed approach | An AI step returns checked data; the process stays deterministic |
| Alternatives | AI agent controls the process; no AI at all |
| Rationale | Clear authority, replaceable provider, testable fallback |
| Trade-offs | Less flexible than a free agent |
| Consequences | MJETHRO-AI is proposed as provider; its execution of workflows stays off for these runs |
| Status | Accepted in principle; not built |
| Open question | First AI capability and evaluation set (Q-10) |

### D-10 Modular service in place of many small services

| Field | Specification |
|---|---|
| Context | Twelve responsibilities could become twelve services |
| Selected or proposed approach | One service with clear modules, separate workers, separate engine |
| Alternatives | One service per component; everything in one process |
| Rationale | Small team, simple operation, transactions across modules |
| Trade-offs | Modules can grow together if boundaries are not respected |
| Consequences | Split only for scaling, failure or security reasons |
| Status | Accepted |
| Open question | None at present |

### D-11 Connector translates between CASMIQ and the platform

| Field | Specification |
|---|---|
| Context | Both sides have different event and identity contracts |
| Selected or proposed approach | Keep CASMIQ's published contract; translate at the platform's edge; send identifiers and read details with permission |
| Alternatives | Change CASMIQ's format; accept two formats in the core |
| Rationale | CASMIQ has the older, tested contract; less personal data in transit |
| Trade-offs | One more read call per event |
| Consequences | The platform's draft contract for CASMIQ must be revised |
| Status | Proposed |
| Open question | Who owns the connector and its tests? (Q-06) |

### D-12 Authority of automated steps

| Field | Specification |
|---|---|
| Context | Work without a signed-in user still needs a responsible identity |
| Selected or proposed approach | Authority by step, as described in [section 8](#8-security-and-governance) |
| Alternatives | Author's rights; starter's rights; one powerful service identity |
| Rationale | Least privilege and an understandable record |
| Trade-offs | Needs person-bound access in the application |
| Consequences | Changes that need a person's rights must wait for a person until this exists |
| Status | Proposed |
| Open question | Q-04 |
