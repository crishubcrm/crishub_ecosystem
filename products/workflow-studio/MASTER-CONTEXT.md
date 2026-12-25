# Workflow Studio: Master context

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Document version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current; condensed from the seven documents, which remain authoritative |
| Implementation status | Development preview. Not in production. Not connected to CASMIQ |
| Source revision | Workflow Studio platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Evidence | [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) |
| Open questions | [05, section 6](05-IMPLEMENTATION-PLAN.md#6-open-questions) |

This page gives a person or an AI assistant enough context to work on Workflow Studio. If it differs from a numbered document, the numbered document is right.

## 1. Background

CrisHub builds business software. Its flagship is **CASMIQ**, a real estate sales CRM in staging. Every customer works differently: who receives an inquiry, who approves a discount, when somebody is reminded. Writing each variation into the application makes the application expensive and rigid. **Workflow Studio** is CrisHub's answer: a separate technology in which the process is described, published and executed next to the application.

A first public description treated it as a planned idea. A review of the source on 2026-12-25 found more: a separate platform with a visual designer, a checked definition format, unchangeable versions, durable execution, approvals and a small set of real actions, all in development. It also found that several screens still simulate their data and that no application is connected.

## 2. Identity

> **Business software that adapts to the way you work.**

Workflow Studio lets authorized people design, publish and run business processes that combine software actions, deterministic rules, human decisions and, later, checked AI assistance, with a complete record of what happened.

It is **not** a CRM, an AI agent platform, a report designer, or a renamed collection of CASMIQ's built-in automation.

## 3. Philosophy

1. A process is knowledge of the organization and must be readable.
2. Rules decide, people approve, AI assists.
3. What was reviewed is what runs.
4. The application keeps authority over its data.
5. Failure, waiting and absence are part of the design.
6. Never show simulated or planned functions as real.

## 4. Five categories to keep apart

| | Category | State |
|---|---|---|
| A | Fixed workflows in an application | Working in CASMIQ, staging |
| B | Configurable mechanisms in an application (automation rules, request approvals) | Working in CASMIQ, staging |
| C | Reusable application components (events, audit, plugin interface) | Working in CASMIQ |
| D | Workflow Studio platform | Development preview |
| E | Independent product for several applications | Proposed |

A, B and C are not proof of D.

## 5. Users and problems

Process owners, operations managers, business and application administrators, designers, developers, integrators, business users, approvers and auditors. They face rigid processes, dependence on developers, repetition, inconsistent procedures, delayed approvals, disconnected systems, low visibility, manual coordination, unclear responsibility, lost exceptions, software that is hard to adapt and automation that is hard to introduce. Micro, small and medium enterprises are an important intended group because they seldom have process or integration staff. Benefits are intended; none has been measured. See [01](01-PURPOSE-AND-VISION.md#2-problems-addressed).

## 6. Innovations and status

| ID | Area | Core mechanism | Status |
|---|---|---|---|
| I-01 | Visual Workflow Designer | Several views, one definition | Prototype |
| I-02 | Workflow Definition Architecture | Engine-independent, checkable data | Implemented |
| I-03 | Workflow Execution Engine | One interpreter on a replaceable durable engine | Implemented |
| I-04 | Event-driven Automation | Signed events, processed once, bound to an organization | Planned |
| I-05 | Rules and Condition Processing | Deterministic paths with a default | Prototype |
| I-06 | Action Execution Framework | Declared effects, exact versions, three locations | Implemented for three actions |
| I-07 | Human-in-the-loop Processing | One valid decision, deadline, timeout path | Implemented in the service; assignment planned |
| I-08 | AI-assisted Workflow Execution | AI in one checked step type, with fallback | Planned |
| I-09 | Workflow Versioning | Running work keeps its version | Implemented; comparison and rollback planned |
| I-10 | Execution Monitoring and Recovery | Recorded facts serve recovery and explanation | Implemented in the service; repair and alerts planned |
| I-11 | Application Integration and Extensibility | Domain terms only in connectors | Planned |

Visual automation, events, rules and approvals are established ideas. The claim is a careful combination, not a first invention. The full set of 36 capabilities (C-01 to C-36) is in [02, section 2](02-DESIGN-AND-SPECIFICATIONS.md#2-capability-catalog).

## 7. How it works

```mermaid
flowchart LR
    A["Design"] --> B["Validate"] --> C["Publish<br/>exact version"] --> D["Start"]
    D --> E["Rule"]
    E --> F["Action"]
    E --> G["Person"]
    E -.-> H["AI, checked"]
    F --> I["Record"]
    G --> I
    H -.-> I
    I --> E
    I --> J["Monitor and improve"] --> A
```

*Dotted: planned. Starts are manual or through the interface today.*

- **Definition:** JSON graph with trigger, input schema, steps and paths. Step kinds: trigger, action, human task, approval, condition, delay, checkpoint, end.
- **Definition states:** draft, validated, published, retired; can be archived.
- **Run states:** queued, running, waiting, completed, failed, cancelled.
- **Path choice:** first true expression, then the outcome of the step, then the default. No match is an error.
- **Reliability:** a transition is recorded once; actions are repeated with the same key; a crash does not lose waiting work.

## 8. Architecture and technology

A browser Studio; one modular platform service (TypeScript, NestJS); MySQL 8; a worker with one general interpreter on the open-source durable engine Temporal; an own action and connector framework; an optional agent in the customer's network with outbound connection only. JSON Schema and OpenAPI describe contracts. Of the twelve responsibilities in the original plan, most are modules, and only the designer, service, workers, engine and agent are separate programs. See [03](03-ARCHITECTURE-AND-TECHNOLOGY.md#2-system-architecture).

## 9. Boundaries and integrations

| Product | Owns | Connection to Workflow Studio |
|---|---|---|
| **Workflow Studio** | Orchestration, execution state, process rules, accountability | |
| **CASMIQ** | CRM records, permissions, business rules, its own automation and approvals | Proposed first connector; the draft contract must be revised |
| **MJETHRO-AI** | Intelligence services | Proposed AI steps and design drafts |
| **JANE** | Conversation in CASMIQ (preview only) | Investigation: explain state, never decide |
| **Report Studio** | Report definitions and presentation | Proposed consumer of execution data |
| **Workflow Desktop** | Local execution on Windows, in development | Sister product; one owner per run |

AI output never bypasses authorization, rules, validation or human approval. No product reads another's database.

## 10. Important decisions

| ID | Decision | Status |
|---|---|---|
| D-01 | Independent platform | Accepted in practice |
| D-02 | Declarative graph | Accepted |
| D-03, D-04 | Durable engine behind an adapter; one interpreter | Accepted |
| D-05 | Unchangeable versions with action lock | Accepted |
| D-06, D-07 | Registered actions; three execution locations | Accepted |
| D-08 | Human decision as an engine step | Accepted |
| D-09 | AI in one step type | Accepted, not built |
| D-10 | Modular service | Accepted |
| D-11 | Connector follows CASMIQ's real contract | Proposed |
| D-12 | Authority chosen by step | Proposed |

## 11. Current status

**Verified on 2026-12-25:** platform service tests 120 of 120 passed; worker 8 of 8; agent 3 of 3; end-to-end run with forced crashes passed; five Studio browser scripts passed. A conditional approval and a version change during running work were demonstrated through the service.

**Main limitations:**

- nothing starts by itself: event, schedule and form triggers are only definitions (G-01);
- assignment and escalation are stored but not enforced (G-02);
- monitor, inbox, approval and report screens show simulated data (G-03);
- many catalog actions cannot run (G-04);
- yes and no paths pass validation and fail at run time (G-05);
- CASMIQ contract and identity are unresolved (G-06, G-07);
- no AI connection; the "AI" view uses keywords (G-10);
- the production foundation is incomplete (G-11).

No production use, customers, pilots, load tests or measured benefits exist.

## 12. Priorities

1. **WP-01** Complete the core loop with real screens and corrected rules.
2. **WP-02, WP-03** Triggers, assignment and escalation.
3. **Decide Q-01 to Q-06**: engine ownership, line to CASMIQ rules, place of tasks, identity, limits, connector.
4. **WP-07** One low-risk CASMIQ scenario in a test environment.
5. **WP-12** in parallel; **WP-05, WP-06** before a pilot.
6. **WP-08** AI classification, only after the above.

Direction: complete process, controlled pilot, AI step, second application, independent product. No dates are approved. See [07](07-ROADMAP.md).

## 13. Terms

| Term | Meaning |
|---|---|
| Workflow | A named process owned by an organization |
| Definition | Its description as data |
| Version | A published, unchangeable copy |
| Run, instance | One execution of one version |
| Step, node | One unit of a process |
| Path, edge | Permitted transition between steps |
| Trigger | Rule that starts a run |
| Action | Registered operation with a contract |
| Connector | Package that contributes actions and events for one system |
| Connection | A configured, authorized account for a connector |
| Task, approval | Work or a decision for a person |
| Idempotency key | Identifier that lets a system recognize a repeated request |
| Action lock | Exact action versions saved at publishing |

## 14. For AI assistants

- Read [AGENTS.md](AGENTS.md) before editing.
- Take status only from [06](06-READINESS-AND-VALIDATION.md). Do not infer it from a screenshot or a menu.
- Say "planned" for event starts, schedules, AI steps and every CASMIQ connection.
- Do not call the keyword assistant AI.
- Use the identifiers I, C, D, WP, G, Q and N as defined here. MJETHRO-AI has its own CAP and WP numbers; name the product when you refer to them.
- Do not invent dates, customers or measurements.

## 15. References

[01 Purpose](01-PURPOSE-AND-VISION.md) · [02 Design](02-DESIGN-AND-SPECIFICATIONS.md) · [03 Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md) · [04 Flows](04-PROCESS-AND-DESIGN-FLOWS.md) · [05 Plan](05-IMPLEMENTATION-PLAN.md) · [06 Readiness](06-READINESS-AND-VALIDATION.md) · [07 Roadmap](07-ROADMAP.md) · [MJETHRO-AI](../mjethro-ai/MASTER-CONTEXT.md) · [CASMIQ](../casmiq/README.md) · [Report Studio](../report-studio/README.md) · [Platform source, private](https://github.com/crismag/crishub-workflow-platform)
