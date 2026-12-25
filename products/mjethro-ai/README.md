# MJETHRO-AI

**Multi-agent Junction for Expert Task Handling, Reasoning and Orchestration.** *Many minds. One intelligent system.*

MJETHRO-AI is CrisHub's reusable AI platform. It lets business applications offer AI agents that understand the application, work with the records a user is allowed to see, propose actions, and carry them out only through controlled, approved tools. The connected application keeps ownership of its data, rules and permissions.

| | |
|---|---|
| Product | MJETHRO-AI (also MJETHRO Intelligence; formerly MIA) |
| Category | Reusable AI agent and orchestration platform |
| Product status | **Development preview.** Not in production. Not live in CASMIQ |
| Documentation version | 1.0 |
| Revision date | 2026-12-25 |
| Evidence baseline | Source `main` at `dbbb206`; unmerged candidate at `33cf5b9` |

## What is true today

- The platform runs. It has a conversational agent runtime, governed knowledge retrieval, a deny-by-default tool gateway, identifier checks, human approval for changes, file reading, usage limits and release controls. These are covered by automated tests.
- It works against **synthetic** business data. The connection to CASMIQ is in development and has been tested only against a simulated CASMIQ.
- **JANE**, the real estate assistant, exists in preview branches. A controlled preview carries JANE's name, but it runs the platform's general agent. JANE's own agent profile is an unapproved draft.
- No agent has been approved for production, and the software refuses to start an unapproved agent in a production environment.
- Answer quality with live models has not been systematically measured.

Details and evidence: [06 Readiness and validation](06-READINESS-AND-VALIDATION.md).

## Documentation index

| Document | Read it for |
|---|---|
| [Master context](MASTER-CONTEXT.md) | The whole product in one condensed page. Start here if you are new, or if you are an AI assistant |
| [01 Purpose and vision](01-PURPOSE-AND-VISION.md) | What it is, the problems it addresses, the innovations, who it is for, long-term direction |
| [02 Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md) | Capability specifications, quality requirements, interaction design, use cases |
| [03 Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md) | Structure, technology, integration, security, architecture decisions |
| [04 Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md) | How requests, tools, approvals, failures and data move through the system |
| [05 Implementation plan](05-IMPLEMENTATION-PLAN.md) | Work packages, dependencies, requirement traceability |
| [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) | What works, the evidence, demonstrations, tests, metrics, gaps |
| [07 Roadmap](07-ROADMAP.md) | Direction, releases and gates, separated by level of commitment |
| [Instructions for contributors and AI assistants](AGENTS.md) | Rules for changing this directory |
| [Diagrams](assets/diagrams/README.md), [screenshots](assets/screenshots/README.md), [illustrations](assets/illustrations/README.md) | Visual assets and their provenance |
| [Releases](releases/README.md) | Release references |

### Suggested paths

| You are | Read |
|---|---|
| Evaluating the product | [Master context](MASTER-CONTEXT.md) → [01](01-PURPOSE-AND-VISION.md) → [06](06-READINESS-AND-VALIDATION.md) |
| Integrating an application | [03, integration](03-ARCHITECTURE-AND-TECHNOLOGY.md#4-integration-architecture) → [04](04-PROCESS-AND-DESIGN-FLOWS.md) → [02](02-DESIGN-AND-SPECIFICATIONS.md) |
| Reviewing security | [03, security](03-ARCHITECTURE-AND-TECHNOLOGY.md#5-security-and-reliability) → [04, authorization](04-PROCESS-AND-DESIGN-FLOWS.md#36-tool-authorization-and-validation) → [06](06-READINESS-AND-VALIDATION.md) |
| Planning work | [05](05-IMPLEMENTATION-PLAN.md) → [07](07-ROADMAP.md) |

## Names used here

| Name | Meaning |
|---|---|
| **MJETHRO-AI** | The reusable AI technology product: runtime, orchestration, knowledge, tools, controls |
| **JANE** | A user-facing real estate sales agent that MJETHRO-AI is designed to power inside CASMIQ |
| **CASMIQ** | CrisHub's business platform, starting with real estate. The first application MJETHRO-AI is designed to integrate with |
| **Other agents and applications** | Possible future users of the same platform |

## Status labels

Every capability uses one of six labels: **Implemented**, **Prototype**, **In development**, **Planned**, **Conceptual**, **Requires verification**. They are defined in [06](06-READINESS-AND-VALIDATION.md#2-readiness-matrix). "Implemented" describes tested code in the development preview. It never means production use.

## Sources

The source repository is [crishubcrm/mjethro-ai](https://github.com/crishubcrm/mjethro-ai). It is private: links to it open only for people with access. This documentation describes it in terms suitable for the public, under the [ecosystem documentation policy](../../DOCUMENTATION-POLICY.md).

Before version 1.0 this directory held `DESIGN.md`, `ARCHITECTURE.md` and `ROADMAP.md`. Their content is now part of documents 02, 03 and 07.
