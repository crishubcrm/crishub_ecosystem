# CASMIQ

**Intelligent business operations, starting with real estate.**

CASMIQ is a business operations application for sales organizations, first for property sales. Every customer inquiry has one accountable owner, every step leaves a governed record, and assistance acts only through the permissions and rules that bind a person.

> **Status on 31 December 2026:** working staging MVP with sample data. Pre-revenue. No completed pilot. No tagged release. JANE is not a commercial CASMIQ feature. A controlled JANE preview exists separately.

![My Day, the start page of a sales agent, with fictional data](assets/screenshots/agent-my-day.webp)

## Find it in two clicks

| I want to | Open |
|---|---|
| Understand the product | [Master context](MASTER-CONTEXT.md) |
| Follow a workflow | [User guide](USER-GUIDE.md) |
| Look up a feature | [Feature reference](FEATURE-REFERENCE.md) |
| Review architecture | [03 Architecture](03-ARCHITECTURE-AND-TECHNOLOGY.md) |
| See environments | [Deployment overview](DEPLOYMENT.md) |
| Onboard as a developer | [Developer guide](DEVELOPER-GUIDE.md) |
| Check evidence and tests | [06 Readiness](06-READINESS-AND-VALIDATION.md) |
| See untagged history | [Release history](releases/HISTORY.md) |
| Review for a grant | [Evaluator pack](../../startup-submission/evaluator-pack/README.md) |

## Documentation

| Document | Answers | Read it if you want to |
|---|---|---|
| [MASTER-CONTEXT](MASTER-CONTEXT.md) | What is the whole picture? | Start quickly, or brief a person or an AI assistant |
| [01 Purpose and vision](01-PURPOSE-AND-VISION.md) | Why does CASMIQ exist, and for whom? | Understand identity, problems, users, innovation and differentiation |
| [02 Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md) | What does it do, exactly? | Look up one of 41 capabilities, rules or use cases |
| [Feature reference](FEATURE-REFERENCE.md) | What is the short feature map? | Scan status without opening every specification |
| [User guide](USER-GUIDE.md) | How do the main workflows run? | Walk the product as an agent, manager or administrator |
| [03 Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md) | How is it built, and why this way? | Review structure, data, AI, security and decisions |
| [Deployment overview](DEPLOYMENT.md) | Where does it run, at a public-safe level? | See public addresses and environment labels |
| [Developer guide](DEVELOPER-GUIDE.md) | How does an authorized engineer start? | See stack, contracts, tests and rules |
| [04 Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md) | How do people, data and systems move? | See diagrams of business, user, data, AI and report flows |
| [05 Implementation plan](05-IMPLEMENTATION-PLAN.md) | How is the remaining work done? | See work packages, integrations, phases and traceability |
| [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) | What works, and how do we know? | See status, screenshots, demonstrations, tests and metrics |
| [07 Roadmap](07-ROADMAP.md) | What comes next, and how certain is it? | Distinguish approved, current, proposed, research and conceptual items |
| [AGENTS](AGENTS.md) | How may this directory be changed? | Contribute as a person or an AI assistant |
| [Releases](releases/README.md) | What has been published? | Find release records and untagged history |
| [Assets](assets/README.md) | Where do images come from? | Check origin and use of screenshots |

### Reading paths

- **Business reader or investor:** 01, then 06 sections 1 and 4, then 07.
- **Grant reviewer:** [evaluator pack](../../startup-submission/evaluator-pack/README.md), then the [quick-start](../../startup-submission/evaluator-pack/REVIEWER-QUICK-START.md).
- **Product designer:** 01, 02, 04, user guide.
- **Engineer:** MASTER-CONTEXT, developer guide, 03, 02, 05.
- **Reviewer of claims:** 06, then the status in 02.
- **AI assistant:** AGENTS, MASTER-CONTEXT, then the primary document for the task.

## Product at a glance

| Area | Examples | State on 31 December 2026 |
|---|---|---|
| Inquiries and ownership | Capture, routing, claims, handovers, attention | Implemented |
| Property sales | Properties, viewings, transport, holds, deals | Implemented |
| Internal operations | Requests, approvals, documents, rules | Implemented |
| Insight | Dashboards, drill-down, in-app Report Studio | Implemented |
| Public demonstration | Sample companies, read-only demo, sandbox | Implemented. Live at staging |
| Social media lead sources | Facebook and Instagram lead forms, messaging | Requires live verification |
| JANE | Conversation beside the work | Live broker on `main`, off by default. Separate controlled preview |
| Workflow Studio integration | Long-running processes | Planned |
| Intelligent matching | Query filters, AI analysis and a presentable recommendation | Conceptual |

The complete matrix is in [document 06](06-READINESS-AND-VALIDATION.md#3-capability-readiness-matrix).

## Related CrisHub technologies

| Technology | Role |
|---|---|
| [MJETHRO-AI](../mjethro-ai/README.md) | Reusable AI engine behind JANE. Independent development preview |
| JANE | The agent that people communicate with inside CASMIQ. Uses MJETHRO-AI. Not customer-facing |
| [Workflow Studio](../workflow-studio/README.md) | Configurable business processes. Not connected to CASMIQ |
| [Report Studio](../report-studio/README.md) | Separate reporting product remains a later extraction. The in-app Report Studio module is built |

The commercial narrative is maintained in the [startup submission](../../startup-submission/README.md), not here.

## Source revision

| | |
|---|---|
| Documentation date | 31 December 2026 |
| Source | Private CASMIQ repository, `main` `ff5b3f40` (29 December 2026) |
| Earlier edition | 25 December 2026, main `57b1a82`, with two then-unmerged lines |
| Current fact | `57b1a82`, `e2a2491` and `742c2df` are ancestors of `ff5b3f40`. The three-line split is historical |

The live revision of staging and of `app.casmiq.uk` was not confirmed as identical to `ff5b3f40`.

## Directory

```text
products/casmiq/
├── README.md
├── AGENTS.md
├── MASTER-CONTEXT.md
├── USER-GUIDE.md
├── FEATURE-REFERENCE.md
├── DEVELOPER-GUIDE.md
├── DEPLOYMENT.md
├── 01-PURPOSE-AND-VISION.md
├── 02-DESIGN-AND-SPECIFICATIONS.md
├── 03-ARCHITECTURE-AND-TECHNOLOGY.md
├── 04-PROCESS-AND-DESIGN-FLOWS.md
├── 05-IMPLEMENTATION-PLAN.md
├── 06-READINESS-AND-VALIDATION.md
├── 07-ROADMAP.md
├── assets/
└── releases/
```

Internal working material belongs in the [non-public companion repository](https://github.com/crishubcrm/crishub_ecosystem_private) (authorized access required).
