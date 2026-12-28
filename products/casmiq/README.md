# CASMIQ

**Intelligent business operations, starting with real estate.**

CASMIQ is a business operations application for sales organizations, first for property sales. Every customer inquiry has one accountable owner, every step leaves a governed record, and assistance acts only through the permissions and rules that bind a person.

> **Status on December 25, 2026:** functional prototype and MVP, in staging with synthetic data. Pre-revenue. No production customer. No AI model is connected to a deployed CASMIQ.

![My Day, the start page of a sales agent, with fictional data](assets/screenshots/agent-my-day.webp)

## Documentation

| Document | Answers | Read it if you want to |
|---|---|---|
| [MASTER-CONTEXT](MASTER-CONTEXT.md) | What is the whole picture? | Start quickly, or brief a person or an AI assistant |
| [01 Purpose and vision](01-PURPOSE-AND-VISION.md) | Why does CASMIQ exist, and for whom? | Understand identity, problems, users, innovation and differentiation |
| [02 Design and specifications](02-DESIGN-AND-SPECIFICATIONS.md) | What does it do, exactly? | Look up one of 41 capabilities, rules or use cases |
| [03 Architecture and technology](03-ARCHITECTURE-AND-TECHNOLOGY.md) | How is it built, and why this way? | Review structure, data, AI, security and decisions |
| [04 Process and design flows](04-PROCESS-AND-DESIGN-FLOWS.md) | How do people, data and systems move? | See diagrams of business, user, data, AI and report flows |
| [05 Implementation plan](05-IMPLEMENTATION-PLAN.md) | How is the remaining work done? | See work packages, integrations, phases and traceability |
| [06 Readiness and validation](06-READINESS-AND-VALIDATION.md) | What works, and how do we know? | See status, screenshots, demonstrations, tests and metrics |
| [07 Roadmap](07-ROADMAP.md) | What comes next, and how certain is it? | Distinguish approved, current, proposed, research and conceptual items |
| [AGENTS](AGENTS.md) | How may this directory be changed? | Contribute as a person or an AI assistant |
| [Releases](releases/README.md) | What has been published? | Find release records |
| [Assets](assets/README.md) | Where do images come from? | Check origin and use of screenshots |

### Reading paths

- **Business reader or investor:** 01, then 06 sections 1 and 4, then 07.
- **Product designer:** 01, 02, 04.
- **Engineer:** MASTER-CONTEXT, 03, 02, 05.
- **Reviewer of claims:** 06, then the status in 02.
- **AI assistant:** AGENTS, MASTER-CONTEXT, then the primary document for the task.

## Product at a glance

| Area | Examples | State |
|---|---|---|
| Inquiries and ownership | Capture, routing, claims, handovers, attention | Implemented |
| Property sales | Properties, viewings, transport, holds, deals | Implemented |
| Internal operations | Requests, approvals, documents, rules | Implemented |
| Insight | Dashboards, drill-down, in-app Report Studio | Implemented |
| Social media lead sources | Facebook and Instagram lead forms, messaging | Requires live verification |
| JANE | Conversation beside the work | Prototype with scripted replies. Live connection in development |
| Workflow Studio integration | Long-running processes | Planned |
| Intelligent matching | Query filters, AI analysis and a presentable recommendation | Conceptual |

The complete matrix is in [document 06](06-READINESS-AND-VALIDATION.md#3-capability-readiness-matrix).

## Related CrisHub technologies

| Technology | Role |
|---|---|
| [MJETHRO-AI](../mjethro-ai/README.md) | Reusable AI engine behind JANE. Integration in development |
| JANE | The agent that people communicate with inside CASMIQ. Uses MJETHRO-AI |
| [Workflow Studio](../workflow-studio/README.md) | Configurable business processes. Separate platform in development preview. Integration planned |
| [Report Studio](../report-studio/README.md) | Configurable reporting and AI-assisted analytics. A first in-app implementation exists in CASMIQ |

The commercial narrative is maintained in the [startup submission](../../startup-submission/README.md), not here.

## Source revisions

The application source is in a private repository. This documentation describes three lines, because no single revision contains the complete product.

| Name in the documents | Revision | Content |
|---|---|---|
| **Main line** | `57b1a82` (December 25, 2026) | Core application, catalog, JANE interface with scripted replies |
| **Self-service line** | `e2a2491` | CASMIQ name, public access, sign-up, solo-owner policies, project attribution, page guides. Not merged |
| **Candidate line** | `742c2df` | Main plus live assistant connection, delegated identity and usability changes. Not merged, under review |

Test results for the main line were taken at `594e775` and, after a correction of the demonstration-data generator, at `57b1a82`. The revision that runs in staging was not verified for this edition.

## Directory

```text
products/casmiq/
├── README.md
├── AGENTS.md
├── MASTER-CONTEXT.md
├── 01-PURPOSE-AND-VISION.md
├── 02-DESIGN-AND-SPECIFICATIONS.md
├── 03-ARCHITECTURE-AND-TECHNOLOGY.md
├── 04-PROCESS-AND-DESIGN-FLOWS.md
├── 05-IMPLEMENTATION-PLAN.md
├── 06-READINESS-AND-VALIDATION.md
├── 07-ROADMAP.md
├── assets/
│   ├── diagrams/
│   ├── screenshots/
│   └── illustrations/
└── releases/
```

The earlier files `DESIGN.md`, `ARCHITECTURE.md` and `ROADMAP.md` were short proposals. Their content was carried into documents 02, 03, 05 and 07 and the files were removed, so that there is one authoritative place for each subject.

Internal working material belongs in the [non-public companion repository](https://github.com/crishubcrm/crishub_ecosystem_private) (authorized access required).
