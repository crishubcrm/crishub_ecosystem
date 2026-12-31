# Workflow Studio

**Business software that adapts to the way you work.**

Workflow Studio is CrisHub's technology for designing, publishing and running business processes. Authorized people describe what starts a process, which rules apply, what software does, where a person decides and what happens when something goes wrong. The platform executes exactly the published version and keeps a record of every step.

| | |
|---|---|
| Product | Workflow Studio |
| Category | Configurable workflow automation and business process orchestration |
| Product status | **Development preview.** Not in production. Not connected to CASMIQ |
| Documentation version | 1.0 |
| Revision date | 2026-12-25 |
| Document status | Current |
| Source revision | Platform `main` `0ad0f49`; CASMIQ `main` `57b1a82`; MJETHRO-AI `main` `dbbb206` |
| Later CASMIQ note | On 31 December 2026 CASMIQ `main` was `ff5b3f40`. Workflow Studio is still not connected to CASMIQ. This Workflow Studio set was not re-verified against the later CASMIQ revision |

![Workflow Studio visual designer with sample data](assets/screenshots/studio-visual-designer.png)

*Actual development screenshot with built-in sample data.*

## What is true today

- A separate Workflow Studio platform exists. It stores, checks, publishes and executes workflow definitions. This is covered by automated tests that were run for this documentation.
- Runs can wait for a human decision, follow deadlines, repeat failed actions and continue after a crash.
- Three real actions work: a table report, a file upload to Google Drive (tested with a stand-in, not with the live service) and a query of sample customer records in a customer's network.
- Processes start by hand or through the service interface. **Event, schedule and form starts are planned.**
- In the Studio, editing and connections use the real service. **Monitor, inbox, approvals and reports still show simulated data.**
- The CASMIQ integration, AI steps through MJETHRO-AI, and connections to JANE and Report Studio are **proposed**.
- CASMIQ has its own built-in automation and approvals. They are separate and are not part of Workflow Studio.

Details and evidence: [06 Readiness and validation](06-READINESS-AND-VALIDATION.md).

## Documentation index

| Document | Read it for |
|---|---|
| [Master context](MASTER-CONTEXT.md) | The whole product in one page. Start here if you are new, or if you are an AI assistant |
| [01 Purpose and vision](01-PURPOSE-AND-VISION.md) | Identity, problems, eleven innovation areas, comparison, users, value, boundaries |
| [02 Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md) | 36 capability specifications, definition format, quality requirements, interaction design, domain model, ten use cases |
| [03 Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md) | Structure, technology, execution, integration, AI boundary, security, twelve decisions |
| [04 Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md) | Design, execution, events, rules, approvals, AI, failure, versions and four CASMIQ scenarios |
| [05 Implementation plan](05-IMPLEMENTATION-PLAN.md) | What can be reused, twelve work packages, dependencies, open questions, traceability |
| [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) | Status of every capability, demonstrations, tests, metrics, gaps |
| [07 Roadmap](07-ROADMAP.md) | Direction by level of certainty, release gates, research, industries |
| [Instructions for contributors and AI assistants](AGENTS.md) | Rules for changing this directory |
| [Diagrams](assets/diagrams/README.md), [screenshots](assets/screenshots/README.md), [illustrations](assets/illustrations/README.md) | Visual assets and their origin |
| [Releases](releases/README.md) | Release and document history |

### Suggested paths

| You are | Read |
|---|---|
| Evaluating the product or a submission | [Master context](MASTER-CONTEXT.md), [01](01-PURPOSE-AND-VISION.md), [06](06-READINESS-AND-VALIDATION.md) |
| A process owner | [01, problems](01-PURPOSE-AND-VISION.md#2-problems-addressed), [02, use cases](02-DESIGN-AND-SPECIFICATIONS.md#8-practical-use-cases), [04, scenarios](04-PROCESS-AND-DESIGN-FLOWS.md#9-end-to-end-casmiq-scenarios) |
| Integrating an application | [03, integration](03-ARCHITECTURE-AND-TECHNOLOGY.md#6-integration-architecture), [04, events](04-PROCESS-AND-DESIGN-FLOWS.md#4-event-processing), [02, C-34](02-DESIGN-AND-SPECIFICATIONS.md#c-34-business-application-integration) |
| Developing the platform | [03](03-ARCHITECTURE-AND-TECHNOLOGY.md), [02](02-DESIGN-AND-SPECIFICATIONS.md), [05](05-IMPLEMENTATION-PLAN.md) |
| Reviewing security | [03, security](03-ARCHITECTURE-AND-TECHNOLOGY.md#8-security-and-governance), [06, test catalog](06-READINESS-AND-VALIDATION.md#6-test-catalog) |
| Planning work | [05](05-IMPLEMENTATION-PLAN.md), [07](07-ROADMAP.md) |

## Identifiers

| Prefix | Meaning | Defined in |
|---|---|---|
| I-01 to I-11 | Innovation areas | [01](01-PURPOSE-AND-VISION.md#32-the-eleven-innovation-areas) |
| P-01 to P-12 | Problems | [01](01-PURPOSE-AND-VISION.md#2-problems-addressed) |
| C-01 to C-36 | Capabilities | [02](02-DESIGN-AND-SPECIFICATIONS.md#2-capability-catalog) |
| N-01 to N-15 | Quality requirements | [02](02-DESIGN-AND-SPECIFICATIONS.md#5-non-functional-requirements) |
| S-01 to S-10 | Use cases | [02](02-DESIGN-AND-SPECIFICATIONS.md#8-practical-use-cases) |
| D-01 to D-12 | Architecture decisions | [03](03-ARCHITECTURE-AND-TECHNOLOGY.md#10-architecture-decisions) |
| WP-01 to WP-12 | Work packages | [05](05-IMPLEMENTATION-PLAN.md#3-work-packages) |
| Q-01 to Q-16 | Open questions | [05](05-IMPLEMENTATION-PLAN.md#6-open-questions) |
| DEMO, F, R, SEC, A | Demonstrations and tests | [06](06-READINESS-AND-VALIDATION.md#3-demonstrations) |
| G-01 to G-15 | Gaps | [06](06-READINESS-AND-VALIDATION.md#9-gaps-and-differences) |

They are valid for Workflow Studio only. Other CrisHub products use their own numbers.

## Status labels

**Implemented**, **Prototype**, **In development**, **Planned**, **Conceptual**, **Requires verification**. They are defined in [06](06-READINESS-AND-VALIDATION.md#2-readiness-matrix). "Implemented" describes tested code in the development preview. It never means production use.

## Sources

The platform source is [crismag/crishub-workflow-platform](https://github.com/crismag/crishub-workflow-platform). Additional product notes are kept in [crishub_ecosystem_private](https://github.com/crishubcrm/crishub_ecosystem_private). Both are private: links open only for people with access. This documentation describes them in terms suitable for the public, under the [ecosystem documentation policy](../../DOCUMENTATION-POLICY.md).

Before version 1.0 this directory held `DESIGN.md`, `ARCHITECTURE.md` and `ROADMAP.md`. Their content is now part of documents 02, 03 and 07.
