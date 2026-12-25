# 01. Purpose and vision

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current |
| Implementation status | A working platform exists in development; the vision is wider than the implementation. See [06](06-READINESS-AND-VALIDATION.md) |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Related | [Master context](MASTER-CONTEXT.md), [02 Design](02-DESIGN-AND-SPECIFICATIONS.md), [07 Roadmap](07-ROADMAP.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

**Contents:** [1 Identity](#1-product-identity) · [2 Problems](#2-problems-addressed) · [3 Innovation](#3-innovation-strategy) · [4 Alternatives](#4-comparison-with-alternatives) · [5 Users](#5-users) · [6 Value](#6-business-and-community-value) · [7 Vision](#7-long-term-vision) · [8 Boundaries](#8-responsibility-boundaries)

## 1. Product identity

> **Business software that adapts to the way you work.**

### 1.1 Definition

Workflow Studio is CrisHub's technology for designing, publishing and running business processes. An authorized person describes a process once: what starts it, which rules apply, what the software does, where a person decides and what happens when something goes wrong. The platform checks that description, freezes a version of it, executes it reliably over minutes or months, and keeps a record that others can inspect.

It has two halves that belong together:

- **The Studio**, where a process is designed, tested, published and observed.
- **The execution platform**, which carries published processes out and keeps their state, independently of any browser.

### 1.2 Philosophy

Every organization has a way of working that made it successful. Software usually asks the organization to give up part of it. The aim of Workflow Studio is the reverse: keep the application stable and let the **process around it** be configured by the people responsible for it, inside limits that protect data, money and customers.

Three convictions follow:

1. **A process is knowledge.** If it exists only in someone's memory or in program code, the organization cannot see, discuss or improve it.
2. **Automation needs an owner.** Someone must be able to say why a thing happened. Speed without accountability moves the problem.
3. **People, rules and AI are different.** Rules are for what must always hold. People are for judgment. AI is for reading, sorting and drafting. Mixing them hides responsibility.

### 1.3 Five things that must not be confused

Much of the discussion about "workflow" goes wrong because one word covers several things. This documentation keeps five categories apart.

| | Category | What it is | State at this revision |
|---|---|---|---|
| **A** | Fixed application workflows | Processes written into an application's code, such as the lead life cycle in CASMIQ | Working in CASMIQ (staging) |
| **B** | Configurable mechanisms in an application | Settings that change behavior inside limits: CASMIQ's automation rules, request approval chains, routing and reminder settings | Working in CASMIQ (staging); automation rules are off by default |
| **C** | Reusable application components | Event delivery, versioned event contracts, audit, plugin interface, approval registry | Working in CASMIQ; built for CASMIQ's needs |
| **D** | The Workflow Studio platform | Separate product with its own designer, definitions, engine and actions | Working in development; not in production |
| **E** | The future independent architecture | Workflow Studio serving several applications, with AI steps, templates and partners | Proposed |

A and B are **not** evidence that D is finished, and D does not run CASMIQ's processes. The connection between them is planned.

### 1.4 Objectives

| Objective | How it will be recognized |
|---|---|
| Let process owners change supported processes themselves | A routine change needs no programmer and no software release |
| Make processes visible | Anyone with permission can see the current version and its history |
| Execute reliably | An interruption does not lose or duplicate work |
| Keep people in charge of consequential decisions | Each such decision has a named person, a time and a reason |
| Use intelligence responsibly | AI contributions are checked, traceable and replaceable by a fixed path |
| Reuse the technology | A second application connects without changes to the engine |

### 1.5 Scope

| In scope | Out of scope |
|---|---|
| Definitions, versions, execution, tasks, approvals, history | Being the system of record for customers, sales or money |
| Triggers from people, forms, schedules and application events | Replacing an application's own validation and permission rules |
| Actions in applications through approved contracts | Direct access to another product's database |
| AI steps through MJETHRO-AI | Building AI models or an AI agent platform |
| Execution records for reporting | Being a general report designer |
| Simple process pages for business users | Being a general website or application builder |

### 1.6 Target applications

First, CASMIQ and its real estate sales processes, because the business context is known. The model itself has no real estate terms, so the same technology is intended for customer service, human resources, administration, procurement, professional services, retail and other small-business processes. These are target areas, not existing customers.

### 1.7 Relationship to CrisHub products

```mermaid
flowchart TB
    CH["CrisHub"] --> CA["CASMIQ<br/>business application<br/>owns records and business rules"]
    CH --> WS["Workflow Studio<br/>owns process definitions and execution"]
    CH --> MJ["MJETHRO-AI<br/>owns intelligence services"]
    CH --> RS["Report Studio<br/>owns report definitions and presentation"]
    JA["JANE<br/>conversational agent"] --> MJ
    WS -.->|"events and authorized actions<br/>proposed"| CA
    WS -.->|"structured AI requests<br/>proposed"| MJ
    RS -.->|"reads execution records<br/>proposed"| WS
    JA -.->|"explains process state<br/>investigation"| WS
```

*Dotted lines are proposed. None of these connections exists today.*

| Product | Relationship | Not to be confused with |
|---|---|---|
| **CASMIQ** | First application to be connected. Supplies events, accepts authorized actions | CASMIQ's own automation, which works without Workflow Studio |
| **MJETHRO-AI** | Proposed provider of understanding, extraction, classification and drafting | A second workflow engine |
| **JANE** | Possible conversational access to process information inside CASMIQ | A decision maker or an executor |
| **Report Studio** | Possible consumer of execution records | The owner of execution state |
| **Workflow Desktop** | Sister product in development for local execution on Windows | The cloud platform; it does not run a second orchestrator for platform runs |

## 2. Problems addressed

The table states consequences in general terms. They are the reasons for the product, not measurements from customers.

| # | Problem | Consequence | How Workflow Studio addresses it |
|---|---|---|---|
| P-01 | **Rigid processes** | Staff work around the software, so the system no longer shows reality | The process is a definition that can change without changing the application (I-02) |
| P-02 | **Customization depends on developers** | Small changes wait; each organization's variant becomes a permanent cost | Configurable steps, rules and templates within approved limits (I-01, I-05) |
| P-03 | **Manual repetition** | Time lost on copying, sending and checking | Registered actions with typed input and output (I-06) |
| P-04 | **Inconsistent procedures** | Quality depends on who is on duty | One published version for everybody (I-09) |
| P-05 | **Delayed approvals** | Work stops invisibly in someone's inbox | Approval as a step with an owner, a due time and a timeout path (I-07) |
| P-06 | **Disconnected activities** | Each system is correct, the overall process is not | A run links activities across systems under one identifier (I-03, I-11) |
| P-07 | **Limited visibility** | Status meetings and calls replace information | A recorded history for every run (I-10) |
| P-08 | **Manual coordination** | A person must remember who is next | The engine advances the process and waits when needed (I-03) |
| P-09 | **Lack of accountability** | Nobody can say who decided, or under which rule | Version, actor, time and outcome are recorded (I-07, I-10) |
| P-10 | **Inefficient handling of exceptions** | The normal case is automated, the unusual one is lost | Failure and timeout paths belong to the definition (I-10) |
| P-11 | **Software that is hard to adapt** | Growth forces a system change | Stable applications, adaptable processes between them (I-11) |
| P-12 | **Automation that is hard to introduce** | Fear of losing control, or uncontrolled scripts | Gradual path: view, simulate, approve by hand, then automate (I-01, I-07) |

## 3. Innovation strategy

### 3.1 What is not claimed

Visual flow charts, "when this happens, do that" rules, event processing and approval steps are established ideas. Durable execution is provided by a proven third-party engine. Workflow Studio does not claim to have invented any of them.

What CrisHub contributes is a **combination of mechanisms** designed for small and medium organizations: a process that a business person can read, that is frozen exactly as reviewed, that can use AI without giving AI authority, and that acts in an application only with the application's consent. Whether this combination is better in practice must still be shown by users.

### 3.2 The eleven innovation areas

Identifiers I-01 to I-11 are used in all documents.

| ID | Innovation area | The mechanism that matters | Status |
|---|---|---|---|
| I-01 | **Visual Workflow Designer** | A step list, a canvas and an assistant view edit one definition instead of three separate files | Prototype |
| I-02 | **Workflow Definition Architecture** | Engine-independent, checkable description with stable keys; layout separated from logic | Implemented |
| I-03 | **Workflow Execution Engine** | One general interpreter runs every definition on a replaceable durable engine; the business record is kept in CrisHub's own database | Implemented |
| I-04 | **Event-driven Automation** | Signed, de-duplicated events whose organization comes from the source, never from the message | Planned |
| I-05 | **Rules and Condition Processing** | Deterministic path choice with a required default; AI output can feed a rule but not replace it | Prototype |
| I-06 | **Action Execution Framework** | Actions declare side effect, repeat behavior and permission; publishing locks each action by fingerprint; three execution locations including the customer's own network | Implemented for three actions |
| I-07 | **Human-in-the-loop Processing** | Approval is an ordinary step with exactly one valid decision, a due time and a timeout path | Implemented in the service; assignment planned |
| I-08 | **AI-assisted Workflow Execution** | AI allowed in one step type only, with a required structure, checks, a budget and a non-AI path | Planned |
| I-09 | **Workflow Versioning** | Runs stay on the exact version and action set that started them | Implemented; comparison and rollback planned |
| I-10 | **Execution Monitoring and Recovery** | History is written by the engine as facts, so recovery and explanation use the same record | Implemented in the service; repair and alerts planned |
| I-11 | **Application Integration and Extensibility** | Business terms live in connectors and packages; the application remains the final authority | Planned; contracts drafted |

### 3.3 The innovation areas in detail

**I-01 Visual Workflow Designer.** The usual choice is between an easy tool with little power and a powerful tool for specialists. Here a team lead can work in a list while a technical colleague opens the same process as a graph. The opportunity is not the canvas; it is that both people discuss the *same object*. [Specification](02-DESIGN-AND-SPECIFICATIONS.md#31-visual-workflow-designer-i-01) · [Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md#22-components) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#2-workflow-design-lifecycle) · [Plan](05-IMPLEMENTATION-PLAN.md#3-work-packages)

**I-02 Workflow Definition Architecture.** A process stored as neutral data can outlive the engine that runs it and the screen that draws it. It can be checked by a program, proposed by an AI, compared between versions and moved between installations. [Specification](02-DESIGN-AND-SPECIFICATIONS.md#4-workflow-definition) · [Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md#4-workflow-definition-architecture)

**I-03 Workflow Execution Engine.** Business processes wait: for people, for dates, for other companies. Durable execution makes waiting safe. CrisHub's own part is the interpreter and the business record; the engine below it is replaceable by design. [Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md#5-execution-architecture) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#3-workflow-execution-lifecycle)

**I-04 Event-driven Automation.** The strongest moment to act is when something happens, not when somebody opens a report. The hard part is trust: a repeated, late or forged event must not create false work. [Specification](02-DESIGN-AND-SPECIFICATIONS.md#33-workflow-triggers-i-04) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#4-event-processing)

**I-05 Rules and Condition Processing.** Rules make policy explicit. "Above this amount, the director decides" becomes something that can be read, tested and dated. [Specification](02-DESIGN-AND-SPECIFICATIONS.md#34-rules-and-conditions-i-05) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#5-rules-and-decisions)

**I-06 Action Execution Framework.** An automation is as safe as its most powerful step. Declared side effects and locked versions let a reviewer see what a process *can do* before it does it. Work on data that must not leave a customer's network can run there. [Specification](02-DESIGN-AND-SPECIFICATIONS.md#35-workflow-actions-i-06) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#6-action-execution)

**I-07 Human-in-the-loop Processing.** Most automation products treat people as an interruption. Here a decision is a first-class step with the same rigor as a technical action. [Specification](02-DESIGN-AND-SPECIFICATIONS.md#37-human-in-the-loop-processing-i-07) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#7-human-approval)

**I-08 AI-assisted Workflow Execution.** AI is good at the untidy beginning of a process: a message, a scan, a mixture of languages. It is weak as the final authority. The design uses the first quality and prevents the second risk. [Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md#7-ai-assisted-execution-architecture) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#8-ai-assisted-processing)

**I-09 Workflow Versioning.** Changing a process while hundreds of cases are open is the everyday situation, not the exception. Exact versions make change safe and explain old decisions under old rules. [Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md#55-versioning-and-running-work) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#12-version-transitions)

**I-10 Execution Monitoring and Recovery.** The value of automation is lost if a failure is noticed by the customer first. [Specification](02-DESIGN-AND-SPECIFICATIONS.md#39-workflow-management-monitoring-and-administration-i-10) · [Flow](04-PROCESS-AND-DESIGN-FLOWS.md#11-failure-and-recovery)

**I-11 Application Integration and Extensibility.** The engine knows steps, not property listings. This is what makes the technology reusable, and it must be protected in every integration decision. [Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-integration-architecture)

## 4. Comparison with alternatives

This compares **categories** by their typical design, not named competitors. Individual products differ, and no market study has been done.

| Alternative | Typical strength | Typical limit for the target users | What Workflow Studio does differently |
|---|---|---|---|
| **Workflows fixed in an application** | Safe, fast, fits the data exactly | Change needs a developer and a release | Leaves essential rules in the application, moves the changing coordination out of it |
| **Business process management suites** | Deep modeling, governance, large scale | Specialist notation and projects; cost and effort | Smaller vocabulary, several views, templates; fewer features |
| **Low-code platforms** | Whole applications with little code | A second application landscape to maintain; still needs technical skills | Concentrates on the process and uses the existing application |
| **No-code tools** | Quick start | Governance, testing and versioning are often limited as use grows | Validation, exact versions and approval from the start |
| **Integration automation** | Many ready connections | Strong for short technical flows; people and long waiting are secondary | Human decisions and long waiting are core; far fewer connections today |
| **Rules engines** | Complex, fast decisions | Decide, but do not carry a process | Simple rules inside a process; a specialized engine could be called later |
| **AI-driven automation** | Handles language and variation | Behavior can vary; authority and proof are difficult | AI contributes inside a fixed process with checks and human approval |

**Where Workflow Studio is weaker today:** it is not in production, it has three real actions, automatic triggers do not run, and there is no user evidence. An organization that needs a proven product now should use one.

## 5. Users

| User | Goal | Main contact with the product | Status of support |
|---|---|---|---|
| Process owner | A process that matches policy and can be improved | Step list, versions, outcome reports | Editing available, reporting simulated |
| Operations manager | Work moves; exceptions are visible | Monitor, escalation | Records exist, screen and escalation planned |
| Business administrator | Set up routine processes, people and connections | Templates, connections, roles | Partly available |
| Application administrator | Safe connection of an application | Connectors, credentials, agents | Available for a first set |
| Workflow designer | Model complex cases | Canvas, conditions, validation | Prototype |
| Developer | New actions and connectors | Manifests, contracts, tests | Internal only; no public developer kit |
| System integrator | Connect customer systems | Events, API, customer-hosted agent | API and agent available; events planned |
| Business user | Start a process and do assigned work | Forms, task inbox | Prototype screens |
| Approver | Decide quickly with enough context | Approval request, phone | Service available, screen prototype |
| Auditor | Reconstruct what happened | History, audit trail | Service available, export missing |

## 6. Business and community value

### 6.1 Intended benefits and evidence

| Intended benefit | Mechanism | How to measure | Measured result |
|---|---|---|---|
| Fewer manual steps | Actions replace copying and sending | Steps per case before and after | None yet |
| Faster decisions | Due time, clear request, escalation | Median time from request to decision | None yet |
| Fewer forgotten cases | Waiting with a deadline | Cases without activity beyond the limit | None yet |
| Easier change | Configuration in place of code | Time from idea to published version | None yet |
| Better accountability | Recorded decisions | Share of decisions with person and reason | None yet |
| Lower dependency on individuals | The process is written down and executed | Work continues during absence | None yet |

**No customer, pilot or operational improvement is claimed.** The measures are defined in [06, section 8](06-READINESS-AND-VALIDATION.md#8-success-metrics).

### 6.2 Small and medium enterprises

Micro, small and medium enterprises often run on personal memory, messaging groups and spreadsheets. They seldom have a process department or an integration team. Four design choices are aimed at them:

- start with one process and one template, not with a transformation project;
- readable steps in place of specialist notation;
- a process that continues when the one person who knows it is away;
- records that help with internal control without extra paperwork.

Potential community value lies in more dependable service, clearer responsibilities for employees and access to process discipline that larger organizations already have. It also carries responsibilities: automation should remove repetition, not hide decisions about people. Monitoring must not become silent surveillance, and staff should be able to see which rules affect them.

## 7. Long-term vision

```mermaid
flowchart LR
    A["Fixed and configurable<br/>processes in CASMIQ"] --> B["Workflow Studio platform<br/>in development"]
    B --> C["Platform connected<br/>to CASMIQ"]
    C --> D["AI-assisted steps<br/>and guided design"]
    D --> E["Several applications<br/>share one technology"]
    E --> F["Independent product<br/>with partners"]
```

*The first two stages describe the present. The others are direction, not commitments.*

1. **Reusable design technology.** Designer, definition format and validation that other products can embed.
2. **Reusable execution.** A dependable engine service that is not tied to one application.
3. **Application-integrated process platform.** Users meet their tasks inside the application they already use.
4. **Intelligent orchestration.** AI helps to describe, explain and improve processes; rules and people stay in control.
5. **Independent product.** Workflow Studio can be offered on its own or inside another product. The commercial form is undecided (Q-12).

The stages and their classification are in [07](07-ROADMAP.md).

## 8. Responsibility boundaries

Clear ownership prevents two engines for one process and two answers to one question.

| Subject | Owner | Others may |
|---|---|---|
| Process definition and version | Workflow Studio | Propose drafts |
| Execution state, waiting, timers | Workflow Studio | Read with permission |
| Deterministic process rules and accountability | Workflow Studio | Supply data |
| Business records, record permissions, business rules of the record | The application, for example CASMIQ | Request operations |
| Understanding, extraction, drafting, knowledge | MJETHRO-AI | Request and check results |
| Conversation with users in CASMIQ | JANE, powered by MJETHRO-AI | Provide facts to explain |
| Reports, visual presentation | Report Studio | Provide authoritative records |
| Decision on a consequential step | A named person | Prepare, recommend, remind |

**AI output never bypasses authorization, rules, validation or human approval.** An AI result is input to a step. It has no more authority than a value typed into a form.
